# Setup guide

Allow about 30 to 45 minutes.

## 1. Create the data tables

In n8n, open **Data tables** and create three tables. Use the CSV import and keep these exact names. Every column is a **string**.

| Table name | File |
|---|---|
| `opportunity_processed` | `data-tables/opportunity_processed.csv` |
| `opportunity_inbox` | `data-tables/opportunity_inbox.csv` |
| `opportunity_chat` | `data-tables/opportunity_chat.csv` |

If your version does not import a CSV that has only a header, create the columns by hand from its first line.

## 2. Import the workflow

Create a workflow, open the **...** menu, choose **Import from file**, and select `workflow/opportunity-hunter.json`.

## 3. Create the Telegram bot

1. Open [@BotFather](https://t.me/BotFather), send `/newbot`, and copy the token.
2. Open your new bot and send `/start`.
3. Get your chat id, for example from [@get_id_bot](https://t.me/get_id_bot).

Use a bot of its own. A Telegram bot can serve only one n8n trigger at a time.

## 4. Add credentials

| Credential | Nodes |
|---|---|
| Anthropic | Claude (Screening), Claude (Writer), Claude (Chat), Search More Companies, Research Official Call, Read Announcement |
| Telegram | Telegram Reply, Answer on Telegram, Get Documents, Get Sent Announcement, Send Text, Send Form Answers, Send Alert, Tell Why |
| Gmail | Send with Attachments, Send without Attachments, Send Application |
| Google Sheets | Log to Google Sheet |

## 5. Fill in My Profile

| Field | What to write |
|---|---|
| `full_name`, `email`, `phone`, `location`, `linkedin` | Printed on the CV and letter |
| `nationality` | Used to check eligibility |
| `telegram_chat_id` | Your chat id |
| `job_countries` | Where you want to work, such as `Uganda, Kenya or Tanzania` |
| `excluded_job_places` | Places to skip, separated by commas. Leave empty for none |
| `english_level` | For example `B2`. The letter never claims more |
| `profile` | A short summary used for scoring |
| `master_cv` | Your full, true CV. This is the only source of facts for the writer |
| `more_facts` | Tools, visa and work permit facts |
| `references` | One per line. Ask them first, because they are printed on every CV. Leave empty for none |

Replace every `...` in these fields.

Then open **Telegram Reply** and put your chat id in both **chat IDs** and **user IDs**. Without this, anyone who finds the bot could use it.

## 6. Prepare the Google Sheet

1. Create a sheet and name its tab `Opportunities`.
2. Put the columns from `data-tables/google_sheet_headers.csv` in the first row.
3. Paste the sheet link into **Log to Google Sheet**.

## 7. Test

1. Run the workflow from **Every 6 Hours**.
2. Check the email, the PDFs and the Telegram message.
3. Publish the workflow, then forward any opportunity to the bot.
4. When you trust the letters, enable **Send Application**.

## Problems

| Problem | Likely cause |
|---|---|
| The bot does not answer | The workflow is not published, the chat id is wrong, or n8n is not reachable over HTTPS |
| "Claude did not answer" (in Arabic) | No Anthropic credit left |
| The run stops part way | Your plan's time limit. Lower **Limit Per Run** and **Top Matches** |
| Nothing new arrives | Everything was already processed. Check the `opportunity_processed` table |
| Sheet alert | Wrong link, wrong tab name, or different column names |
