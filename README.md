# Opportunity Hunter

An n8n workflow that finds jobs, scholarships, fellowships and conferences, scores them against your CV, writes a tailored CV and cover letter with Claude, and emails the application when the call accepts it.

You run it from Telegram. Reply "apply", add a detail, send a missing document, or forward any opportunity you found yourself.

![The full workflow in the n8n editor](images/01-full-workflow.png)

[العربية](#بالعربية) | [Setup guide](docs/SETUP.md) | [Customize it](docs/CUSTOMIZE.md)

## What it does

| Step | What happens |
|---|---|
| **1. Search** | Reads 7 RSS feeds every 6 hours and company career sites once a day. Skips anything it has already processed. |
| **2. Read and score** | Opens the full announcement. Claude scores fit and eligibility from 0 to 100. Matches of 55 and above continue. |
| **3. Write** | Looks for the official call, links each requirement to evidence in your CV, then writes the CV and letter as PDFs. |
| **4. Deliver and apply** | Sends you the files by email and an alert on Telegram. Emails the application if every check passes. |
| **5. Telegram assistant** | Understands your replies, asks for required documents, and handles links, text, screenshots and PDFs you send. |

If the call uses a web form, the workflow does not fill it in. It sends you ready answers to copy.

## Safeguards

- Claude may use only the facts in your profile. It is told not to invent experience, dates or numbers.
- An application is emailed only if the address appears in the announcement itself (or in a message you sent), no required document is missing, and the letter is within the stated length.
- Each application is recorded before it is sent, so it is not sent twice.
- The bot answers only the Telegram chat id you set.
- You get a copy of every application.
- **Send Application** is disabled in this template. Turn it on after you have checked a few letters.

Claude can still make mistakes. Read what is sent in your name.

## Requirements

- n8n with Data Tables. The template was imported and opened in version 2.50.22.
- An Anthropic API key with credit
- A Telegram bot from [@BotFather](https://t.me/BotFather)
- Gmail and Google Sheets credentials in n8n

Your n8n must be reachable over HTTPS for the Telegram trigger to work. n8n Cloud already is.

## Quick start

1. Download [`workflow/opportunity-hunter.json`](workflow/opportunity-hunter.json) and import it into n8n.
2. Create three data tables from the CSV files in [`data-tables/`](data-tables).
3. Add your credentials.
4. Fill in **My Profile**.
5. Run it once by hand, check the result, then publish.

The [setup guide](docs/SETUP.md) covers each step.

## Inside the workflow

<details><summary>Screenshots of each section</summary>

**Search**
![Search](images/02-search.png)

**Read and score**
![Read and score](images/03-score.png)

**Write**
![Write](images/04-write.png)

**Deliver and apply**
![Deliver and apply](images/05-deliver.png)

**Telegram assistant**
![Telegram assistant](images/06-telegram.png)

</details>

## Files

```
workflow/opportunity-hunter.json   the workflow, without credentials or personal data
data-tables/                       CSV files for the data tables and the Google Sheet header
docs/SETUP.md                      installation, step by step
docs/CUSTOMIZE.md                  countries, sources, score limit, models, language
images/                            screenshots
```

## Limits

- Some sites block automated reading. The workflow does not try to get around them. It uses the feed excerpt and a web search instead.
- Company career sites sometimes refuse requests for a while. The workflow waits, tries once more, then leaves it for the next day.
- Bot messages and email alerts are in Arabic. Applications are written in English.
- PDFs support Latin characters only.
- Every run uses Anthropic credit. Set a spending limit in your Anthropic account.

## Author

Khalid Abdalmalik ([@khalid2428](https://github.com/khalid2428))

Released under the [MIT License](LICENSE).

---

<div dir="rtl">

## بالعربية

ووركفلو على n8n يبحث عن الوظائف والمنح والزمالات والمؤتمرات، ويقارنها بسيرتك الذاتية، ويكتب سيرة وخطاباً مخصصين لكل فرصة باستخدام Claude، ثم يرسل التقديم بالإيميل إذا كان الإعلان يقبل ذلك.

**تديره من تيليجرام:** رد بكلمة «قدّم»، أو أضف تفاصيل، أو أرسل مستنداً ناقصاً، أو حوّل إليه أي فرصة وجدتها (رابط أو نص أو صورة أو PDF).

**التثبيت باختصار:**

1. استورد ملف `workflow/opportunity-hunter.json` في n8n.
2. أنشئ ثلاثة جداول بيانات من ملفات CSV في مجلد `data-tables`.
3. أضف حسابات Anthropic وTelegram وGmail وGoogle Sheets.
4. املأ نود **My Profile** ببياناتك.
5. جرّبه يدوياً، وراجع أول الخطابات، ثم انشره.

نود **Send Application** معطّل في هذه النسخة. فعّله بعد أن تراجع عدداً من الخطابات.

</div>
