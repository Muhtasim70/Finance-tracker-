# Bank → Budget Sheet agent

Every night it pulls new and changed transactions from your bank(s) through Plaid (read-only), categorizes them, and updates a Google Sheet with a live budget-vs-actual view.

```
GitHub Actions (nightly, 3:17 a.m. ET)
   └─ Plaid /transactions/sync  ── read-only, incremental (cursor)
        └─ categorize: your Rules tab → Plaid's category → Claude (optional, low-confidence only)
             └─ Google Sheet: Transactions · Budget · Monthly · Rules · Accounts
```

**Read-only by construction:** the only Plaid product requested is Transactions, which has no endpoint that can move money. Your bank login happens inside Plaid's window. This code never sees your password; it only holds an access token.

---

## Setup (~30 min, once)

### 1. Plaid (free)
1. Sign up at **dashboard.plaid.com**. New US and Canadian teams get the free **Trial plan**: real bank data, up to 10 bank connections, Transactions included.
2. Under **Developers → Keys**, copy your `client_id`, your **Sandbox** secret and your **Production** secret.
3. Fill in the **Application** and **Company** profiles in the dashboard. Some Canadian banks connect through OAuth and won't appear until these are complete.

### 2. Google Sheet + service account
1. Go to console.cloud.google.com, create a project, then **APIs & Services → Enable APIs → Google Sheets API**.
2. **IAM → Service Accounts → Create**. Open it, go to **Keys → Add key → JSON**, and save the file as `service_account.json` in this folder.
3. Create a **blank** Google Sheet. Click **Share** and add the service account's email (`…@….iam.gserviceaccount.com`) as **Editor**.
4. Copy the Sheet ID from its URL: `docs.google.com/spreadsheets/d/`**`THIS_PART`**`/edit`.

### 3. Test with fake data first
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill in PLAID_CLIENT_ID, the SANDBOX secret, SHEET_ID
python -m budget_agent.link # browser opens → choose any bank → user_good / pass_good
python -m budget_agent.sync # the sheet fills with sandbox transactions
```

### 4. Go live
```bash
rm tokens.json
# in .env: PLAID_ENV=production, the PRODUCTION secret, and the ID of a NEW blank sheet
# (share the new sheet with the service account too). This keeps sandbox rows out.
python -m budget_agent.link # do this on a desktop browser; repeat for each bank/card
python -m budget_agent.sync # pulls up to 2 years of history
```
The link step prints a JSON line. Copy it for the next step.

### 5. Run it every night (GitHub Actions)
1. Create a **private** GitHub repo and push this folder. `.gitignore` already keeps `.env`, `tokens.json` and `service_account.json` out of it.
2. Go to **Settings → Secrets and variables → Actions** and add these secrets:

| Secret | Value |
|---|---|
| `PLAID_CLIENT_ID` | from Plaid |
| `PLAID_SECRET` | **production** secret |
| `PLAID_ACCESS_TOKENS` | the JSON line printed by the link step (or the contents of `tokens.json`) |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | the full contents of `service_account.json` |
| `SHEET_ID` | your sheet ID |
| `ANTHROPIC_API_KEY` | *optional*: turns on Claude categorization |

3. Go to **Actions → Nightly bank sync → Run workflow** once to confirm it works. After that it runs on its own every night.

Prefer your own machine? `crontab -e` → `17 3 * * * cd /path/to/bank-budget-agent && .venv/bin/python -m budget_agent.sync`

---

## Using the sheet

| Tab | What it's for |
|---|---|
| **Transactions** | One row per transaction, newest first. **Category** = your override if set, otherwise the auto category. Positive = spent, negative = money in. Pending charges show up right away and update when they post. |
| **Budget** | Monthly budget, this month, remaining, % used (amber over 80%, red over 100%), last month, and the 3-month average. Rent & utilities ($2,500), Health & Dental ($532) and Student Loan ($562) are pre-filled. Fill in the rest of the targets. |
| **Monthly** | Spending by category per month (a pivot that updates automatically). |
| **Rules** | `Pattern → Category`, checked top to bottom, matched against the merchant and the description. Plain words work, and regex is supported. |
| **Accounts** | Balances per account, the last sync time, and status. |

**Fixing a category:** pick it in the yellow **My Category** column. The agent never overwrites that column. It also learns from it: the next night it adds a rule for that merchant, so future charges land in the right category automatically.

**Rent paid by e-transfer** shows as `Transfer` (excluded from spending) until you add a rule, e.g. pattern `LANDLORD NAME` → `Rent & Utilities`. New rules apply to past transactions too.

**Adding a category:** insert a row in the Budget tab above *Uncategorized* and copy the formulas down from the row above. It appears in the dropdown after the next run.

---

## Good to know
- **Bank password changed?** That night's run fails and GitHub emails you. Run `python -m budget_agent.link --update "RBC"` (use the bank name shown in the Accounts tab). The access token stays the same, so you don't need to change any secret.
- **What Claude sees (only if you add the API key):** the merchant, description, amount and Plaid's guess for transactions that rules and Plaid couldn't place confidently. It sees no account numbers or balances. Each transaction is sent at most once, and runs are capped at 200 per night.
- **Costs:** the Plaid Trial is free (10 connections). GitHub Actions is free for this (about 1 minute a night). Claude Haiku costs cents a month.
- **Credit card payments** are categorized as `Transfer` on both sides, so spending is never double-counted.
- Tests: `pip install pytest && python -m pytest` (runs the full pipeline offline against a fake bank and a fake sheet).
