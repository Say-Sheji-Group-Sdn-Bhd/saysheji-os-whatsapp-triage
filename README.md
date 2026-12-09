# WhatsApp 积压整理 · WhatsApp Backlog Triage
**几百个 WhatsApp 对话里，只挑出今天真正要你回的那几个，每个都附好一段可以改的回复草稿。**
**Out of hundreds of WhatsApp chats, it picks the few that truly need you today, each with a reply draft ready to edit.**

> Saysheji OS · saysheji-os-whatsapp-triage

## 中文

### 它帮你做什么
- 早上打开一页看板，就知道今天哪几个对话球在你这边，不用一个个翻。
- 每个要回的对话都有一段草稿，事实只从聊天记录来，你要补的价钱、日期留成 `[价钱]` 这样的空格。
- 一对一的对话按一下就打开 WhatsApp，草稿已经放在输入框；群组给你复制按钮。
- 想要草稿听起来像你，可以让它从你自己发过的讯息整理一份语气档，每一行由你拍板。
- 每块看板按日期存起来，不会覆盖，之后可以回头看那天到底要处理什么。

### 适合谁 / 不适合谁
适合：WhatsApp 是主要工作管道、未读堆到几百个、每天都在漏回客户的老板。
不适合：想要它自动帮你发讯息的人（它永远不发）；想找回多年前删掉或换手机丢掉的对话的人（来源里没有的，谁都救不回）；想要即时监看 WhatsApp 的人（它读的是你拍下的快照）。

### 装之前要有
- Claude Code。
- Python 3.10 或更新版本（Mac 或 Windows 都可以）。
- 二选一：一台登入了 WhatsApp 桌面 app 的 Mac（大约两分钟搞定，Android 或 iPhone 都适用）；或者你的手机、一条线，加上第一次大约半小时到一小时。
- 导出工具 `whatsapp-chat-exporter` 0.13.0 不用自己装，设置步骤会带你装。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令：

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/saysheji-os-whatsapp-triage
```

### 装好之后怎么开始
第一次，在新的 Claude Code 对话里说：**"set up whatsapp export"**。它会先问你用什么电脑，再一步一步带你导出，每一步都要你贴出终端机的结果来验证。

之后每天说：**"triage my whatsapp"**。想看更久以前，就说 "go back a week" 或 "show me the last month"。

### 它不会做的事
- 永远不发讯息，不帮你按发送，也不把对话标成已回。最后一步一定是你。
- 资料不离开你的电脑：不上传、不接 API、不连第三方服务。
- 不会自己把读取范围放大。默认只读最近 3 天，每次做完看板都会告诉你读了哪几天、漏掉多少，要更多由你开口。
- 不编电话号码，不编数字、日期或承诺。
- 永远不会叫你把 Android 的加密钥匙贴进对话。

技术细节看 `saysheji-os-whatsapp-triage/setup/00-overview.md` · Technical detail: `saysheji-os-whatsapp-triage/setup/00-overview.md`

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

## English

### What it does for you
- One page in the morning tells you which chats have the ball in your court, so you stop scrolling through all of them.
- Every chat that needs you gets a draft reply. Facts come only from the conversation, and anything you must fill in, like a price or a date, stays as a blank such as `[price]`.
- One to one chats open WhatsApp with the draft already in the box; groups get a copy button.
- If you want drafts to sound like you, it can build a tone profile from messages you sent, and you rule on every line.
- Every board is saved by date and never overwritten, so you can look back at what a day really asked of you.

### Who it is for
For: owners who run the business on WhatsApp, sit on hundreds of unread chats, and keep missing customers.
Not for: anyone who wants messages sent automatically (it never sends); anyone hoping to recover chats cleared years ago or lost in a phone switch (nothing can bring back what the source no longer holds); anyone who wants live monitoring (it reads a snapshot you take).

### Before you install
- Claude Code.
- Python 3.10 or newer (Mac or Windows).
- One of these: a Mac with the WhatsApp desktop app signed in (about two minutes, works whether your phone is Android or iPhone), or your phone, a cable, and roughly half an hour to an hour the first time.
- The export tool `whatsapp-chat-exporter` 0.13.0 is installed for you during setup.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt and paste it into Claude Code.

Or run it yourself:

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/saysheji-os-whatsapp-triage
```

### Start using it
The first time, in a new Claude Code session, say: **"set up whatsapp export"**. It asks about your computer first, then walks you through the export, checking every step against what your terminal prints.

After that, each day, say: **"triage my whatsapp"**. To look further back, say "go back a week" or "show me the last month".

### What it never does
- It never sends a message, never presses send for you, and never marks anything as replied. The last action is always yours.
- Your data never leaves your computer: no upload, no API, no third party service.
- It never widens what it reads on its own. The default is the last 3 days, and after every board it tells you what that covered and what it left out; more is your call.
- It never makes up a phone number, a price, a date or a promise.
- It never asks you to paste your Android encryption key into the chat.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
