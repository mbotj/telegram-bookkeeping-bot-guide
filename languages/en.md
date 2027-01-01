# Telegram Bookkeeping bot · User guide · Group Bookkeeping Bot

[简体中文](../README.md) · **English** · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Record group income and expenses by name. View ledgers and manage permissions and bot settings in a dedicated dashboard.

[Product page](https://krgbot.com/intl/en/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_en) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [All bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.en.md)

## Features

- Record income, expenses, names and notes. Calculate amounts before recording if needed.
- View all entries, the last 1 to 7 days or records for a specific name.
- Undo the last entry or clear a selected group ledger. Preview and confirm web actions first.
- Assign operators and control ledger access and permissions by group.
- Edit the bot name and commands. The bot and website share one ledger.

## User guide

### 1. Daily operations

Add the bot to your bookkeeping group with permission to send messages. The owner starts it with 开始记账; other operators need authorization. Record +100#货款 or -50#运费; +1000 张三 records a named entry. +89\*6.3#货款 calculates and records, while 2+5\*3 only calculates. Check the returned amount, note and total.

### 2. Messages and settings

Use 查账 for all entries, 查账3 for the last three days and 查账/张三 for matching names or notes; supported day counts are 1–7. Commands can be changed in bot settings; use the saved commands. /start and /help appear in Telegram’s menu when valid; Chinese commands are sent directly without an extra slash. Filling a web command prepares it without executing.

### 3. Review and permissions

In Group ledgers, select or enter a verified group ID, enter income or expense, amount, note and optional multiplier, preview the original command and confirm. Web results stay in the workspace and do not send extra group messages. 撤回 removes the last entry; 清账 clears the selected group. Group operators cannot clear ledgers or manage access. Issue individual keys only to authorized staff; revoked keys stop working. Queued runtime changes are not completed changes.

## FAQ

### Do web commands send messages to the group?

Results appear only in the dashboard. No extra messages are sent to the group.

### Why is the group ledger missing?

Add the bot to the group. The owner or an authorized operator must start recording entries. Then reload the group list.

### Can group operators manage every group?

They can only access assigned groups. They cannot clear ledgers, change global settings or manage permissions.

### Is data shared with the all-in-one bot?

No. Each bookkeeping bot has its own ledger and permissions.
