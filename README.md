# Telegram 记账机器人 · 群收支、备注查询与对账指令

**简体中文** · [English](languages/en.md) · [العربية](languages/ar.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [हिन्दी](languages/hi.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Português](languages/pt.md) · [Русский](languages/ru.md) · [ไทย](languages/th.md) · [Türkçe](languages/tr.md) · [Tiếng Việt](languages/vi.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md)

在群内记录收入、支出和姓名账单，通过独立网页后台查询账本、管理权限与机器人设置。

[产品官网](https://krgbot.com/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=bookkeeping_zh-CN) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [机器人总目录](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.md)

**两笔收支怎么核对？** [在线查看按日期与姓名查询账本](https://krgbot.com/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_field_guide&utm_content=bookkeeping#query-ledger) · [下载速查手册，见第 6 页](https://github.com/mbotj/krgbot-telegram-bot-guides/releases/download/quickstart-zh-v1.0/KRG-BOT-Telegram-Quickstart-ZH.pdf)

## 群里记过一笔，查账时却找不到

1. 先在原群发送 `/help` 核对当前口令。群管理员可能改过默认指令。
2. 如果沿用默认口令，用 `查账3` 查最近三天，再用 `查账/张三` 查姓名或备注。核对原记录的时间、金额和收支方向。
3. 如果在网页操作，打开同一个群的账本核对结果。网页不会额外发送群消息，先确认记录是否存在，再决定是否补录。

## 如何用两条记录检查账本？

1. 在没有真实账目的测试群，由所有者发送「开始记账」。以下示例使用默认指令。
2. 分两条消息发送「+100#货款」和「-50#运费」，再发送「查账」。
3. 核对收入 100、支出 50、净额 50。若没有记录，先检查当前群、操作人权限和已保存的指令。

[查看首次配置和排查步骤](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/guides/telegram-bookkeeping-bot.md)

## 记账机器人群账对不上，怎样缩小范围？

把两边的查询区间和群统一，再按收入、支出分别核对。比如应收 100、支出 30，净额应为 70。若账单显示 130，先检查支出是否被记成收入，别直接补记差额。

[按日期和姓名查账](https://krgbot.com/bots/bookkeeping/guide#query-ledger) · [核对原单后更正](https://krgbot.com/bots/bookkeeping/guide#ledger-adjustment)

[复制记账机器人群账对账表](checklist.md)

## 功能介绍

- 收入、支出、姓名和备注记账，支持计算后记账。
- 查询全部账单、最近1至7天及指定姓名的记录。
- 撤回最后一笔或清空指定群账本，网页操作先预览确认。
- 按群授权操作人员，控制账本访问和管理权限。
- 修改机器人名称和指令，网页与机器人共用同一账本。

## 操作指南

### 1. 日常业务操作

将机器人加入记账群并授予发消息权限。拥有者发送“开始记账”，其他操作人须先授权。收入 +100#货款，支出 -50#运费，按姓名 +1000 张三。+89\*6.3#货款 会计算并记账，2+5\*3 仅计算。核对返回的金额、备注和总额。

### 2. 消息与设置

“查账”查看全部，“查账3”查看最近三天，“查账/张三”查询姓名或备注；天数支持 1–7。机器人设置可修改指令，请使用已保存指令。/start、/help 符合格式时显示在 Telegram 菜单；中文指令直接发送，不额外加斜杠。网页点击填入仅准备指令，不执行。

### 3. 核对与权限

在群账本选择群或输入已核实的群 ID，填写收支、金额、备注和可选倍数，预览原版指令再确认。网页结果只显示在后台，不额外向群内发送消息。“撤回”删除最后一笔，“清账”清空所选群；群操作人不能清账或管理授权。仅给授权人员签发独立密钥，撤销后不可继续使用。运行状态排队不代表完成。

## 常见问题

### 网页操作会向群内发消息吗？

网页中的指令结果只显示在后台，不会额外向群内发送消息。

### 为什么看不到群账本？

先将机器人加入记账群，由拥有者或获授权人员开始记账，再重新读取群列表。

### 群操作人可以管理所有群吗？

只能管理已授权群，不能清账、修改全局设置或管理授权。

### 和全能机器人的记账共用数据吗？

不共用，每台记账机器人有独立账本与权限。
