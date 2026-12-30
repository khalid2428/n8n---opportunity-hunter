# Customize

| Change | Where |
|---|---|
| Lowest score for a match (55) | **Keep Good Matches**, **Finished: Not a Match**, and `MIN_SCORE` in **Merge Tailored** |
| Announcements per run (14) | **Limit Per Run** |
| Files prepared per run (3) | **Top Matches** |
| How often it searches | **Every 6 Hours** and **Daily Company Search** |
| Models | **Claude (Screening)**, **Claude (Writer)**, **Claude (Chat)**. Three HTTP nodes also name a model in their body: Search More Companies, Research Official Call and Announcement Request |
| Letter style and length | The `VOICE` part of the prompt in **Tailor CV & Letter** |
| Bot language | The Arabic texts in **Decide Action**, **Build Telegram Messages**, **Assemble Emails**, **Form Answers**, **Sent: Cannot Apply** and the alert nodes |

## Add an RSS source

1. Copy an RSS node and change the URL.
2. Raise the number of inputs in **Merge Sources** and connect the new node to it.
3. Connect the `false` output of **Is Company Search?** to the new node.
4. Add its name to `FEEDS` in **Health: Feeds**.

## Change countries

- **ReliefWeb nodes:** change the country in the URL.
- **Company Jobs:** change `PLACE`, `AFRICA`, the Amazon country codes, the country lists for Microsoft and Workday, and the two-letter codes for Google and SmartRecruiters.
- **My Profile:** change `job_countries`.

## Add a company

If the company uses Greenhouse, add its board name to `GREENHOUSE` in **Company Jobs**. You can find the name in its job links: `boards.greenhouse.io/BOARD_NAME`.
