# Sagi Tawil · שגיא טויל

**VP R&D at Style · AI consultant · lecturer and workshop facilitator**

Less talk about AI, more processes, automations and tools that actually work.

I do two things in parallel: I lead R&D at Style, and I help organizations in Israel put AI to work, through talks and workshops, AI agents, automations and custom systems. The products below are my own. They are also my lab: code that proves itself there later goes into the systems I build for clients. In my spare time I volunteer as a medic with United Hatzalah.

[Website](https://x-technologies.co.il/en) · [Systems I built](https://x-technologies.co.il/en/systems) · [Talks and workshops](https://x-technologies.co.il/en/services/training) · [Blog](https://x-technologies.co.il/en/blog) · [LinkedIn](https://www.linkedin.com/in/sagi-tawil-707ba750/) · [Contact](https://x-technologies.co.il/en/contact)

Day to day: TypeScript, Next.js, Postgres (Neon), Vercel, Fly.io, Flutter and Claude Code.

## New: code-gemach · גמ״ח קוד

<a href="https://github.com/sagi770/code-gemach"><img src="assets/code-gemach.png" alt="code-gemach: Tokens left over? I opened a gemach for them. Next to it, a plan's quota with a part left over, and a free task from the list" width="100%"></a>

**Lend your spare AI capacity to open source.** Many people pay for Claude Code, Codex or Cursor and don't use everything their plan gives them. On the other side, open-source projects often have a list of fixes longer than their maintainers' time. code-gemach connects the two: a public list of tasks, in English and Hebrew, only from projects that agreed to get pull requests written with AI.

A *gemach* is a Jewish community fund that lends people what others have to spare, free of charge. Here, people give tokens and projects get code.

1. **Pick a task** from the list.
2. **Paste its sentence** into your tool, in a new, empty folder.
3. **Stay close.** The tool explains the task in your language, works on the fix, and asks you before anything is published in your name.

You don't need to know how to code. You do need to understand what changed: before the pull request goes out, you say it in your own words.

**[See the tasks](https://github.com/sagi770/code-gemach#how-to-help)** · **[Add your project](https://github.com/sagi770/code-gemach/issues/new?template=add-my-project.yml)** · [The story](https://x-technologies.co.il/en/blog/code-gemach-spare-ai-open-source)

*Public since December 24, 2026, under the MIT license. So far tried in Claude Code and in Codex in the terminal, not yet in Cursor. The first tasks come from three projects of mine: Tifzoret, tamlil-bot and form-to-phone. The shelf for Torah and Jewish projects is still empty, so if you maintain one, it goes to the top of the list.*

## Products

Things I built and run myself. "The story" links go to the full write-up on my site. Statuses are current as of December 2026.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://tamlil.x-technologies.co.il"><img src="assets/tamlil.jpg" alt="The Tamlil home page: upload a recording, get a transcript arranged by speaker" width="100%"></a>
<h3>Tamlil · תמליל</h3>
<p>Upload a recording and get a transcript arranged by speaker, in Hebrew and English, with a synced player. A complete product behind it: SMS login, prepaid points, card payments and automatic invoices.</p>
<p><strong>Live · open to everyone</strong><br>
<a href="https://tamlil.x-technologies.co.il/auth/register">Sign up</a> · <a href="https://x-technologies.co.il/en/blog/tamlil-hebrew-transcription-saas">The story</a></p>
</td>
<td width="50%" valign="top">
<a href="https://transit-portal.x-technologies.co.il"><img src="assets/bus-by-sms.jpg" alt="The Bus by SMS home page, with a sample text message and the reply listing arrival times" width="100%"></a>
<h3>Bus by SMS · אוטובוס בסמס</h3>
<p>Text a bus-stop number, or call, and get real-time arrival times. Don't know the number? Text an address and get the three nearest stops. No smartphone and no internet needed, so it works on a kosher phone. Behind it: a portal with sign-up, points, payments and invoices.</p>
<p><strong>Live · open to everyone</strong><br>
<a href="https://transit-portal.x-technologies.co.il">Service site</a> · <a href="https://x-technologies.co.il/en/blog/transit-portal-bus-by-sms">The story</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://apps.apple.com/app/id6840617362"><img src="assets/lecture-timer.jpg" alt="The Lecture Timer talk screen on a tablet: a giant clock, the current topic and a tag showing the talk is behind plan" width="100%"></a>
<h3>Lecture Timer · שעון מרצה</h3>
<p>A giant clock and a talk plan on one screen: the current topic, the time left for it, and whether you are ahead of plan or behind. The plan can be built straight from a PowerPoint file. No ads, no account, no internet.</p>
<p><strong>On the App Store · Android in testing</strong><br>
<a href="https://apps.apple.com/app/id6840617362">App Store</a> · <a href="https://x-technologies.co.il/en/systems/lecture-timer">Details</a> · <a href="https://x-technologies.co.il/en/blog/google-play-12-testers-closed-testing">Join the Android testers</a></p>
</td>
<td width="50%" valign="top">
<a href="https://tifzoret.x-technologies.co.il/"><img src="assets/tifzoret.jpg" alt="The Tifzoret word-search generator: settings on one side, a print-ready worksheet on the other" width="100%"></a>
<h3>Tifzoret · מחולל תפזורות</h3>
<p>A free Hebrew word-search worksheet generator: paste a word list, get a print-ready worksheet with a solution page. One HTML file, no server, no sign-up. Built in one afternoon from a single Claude Code prompt.</p>
<p><strong>Live · free · open source (MIT)</strong><br>
<a href="https://tifzoret.x-technologies.co.il/">Open the tool</a> · <a href="https://github.com/sagi770/tifzoret">Code</a> · <a href="https://x-technologies.co.il/en/blog/tifzoret-from-prompt-to-product">The story</a></p>
</td>
</tr>
</table>

## Open source

Tools you run yourself. Both come with instructions written for Claude Code, so it can do the setup with you. Both, and Tifzoret above, are on the [code-gemach](https://github.com/sagi770/code-gemach) list: you can help fix them with what is left in your AI plan.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/sagi770/tamlil-bot"><img src="assets/tamlil-bot.png" alt="tamlil-bot: a Telegram transcription bot, Hebrew, by speaker, open source under the MIT license" width="100%"></a>
<h3>tamlil-bot · בוט תמלול לטלגרם</h3>
<p>A Telegram bot that transcribes voice messages, audio and video by speaker, Hebrew first, with optional summaries. You run your own copy on Vercel's free Hobby plan, and Claude Code installs it after one sentence: "build me the app".</p>
<p><strong>Open source · MIT</strong><br>
<a href="https://github.com/sagi770/tamlil-bot">Code</a> · <a href="https://x-technologies.co.il/en/blog/tamlil-bot-open-source-telegram-transcription">The story</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/sagi770/form-to-phone"><img src="assets/form-to-phone.png" alt="form-to-phone: a form step on a phone next to the original paper form, filled in" width="100%"></a>
<h3>form-to-phone · טופס לטלפון</h3>
<p>Turns a paper form (Word or PDF) into a small web app that people fill in on a phone, and that hands back the original document with the answers written on it. No server and no database: nothing typed leaves the phone.</p>
<p><strong>Open source · MIT</strong><br>
<a href="https://github.com/sagi770/form-to-phone">Code</a> · <a href="https://x-technologies.co.il/en/blog/pdf-form-to-phone-open-source-guide">The guide</a> · <a href="https://x-technologies.co.il/en/blog/second-form-pdf-to-phone-app">The story</a></p>
</td>
</tr>
</table>

## Systems for organizations

I don't publish names without approval, so each system is described by the kind of organization it serves.

- **[CRM for a professional association](https://x-technologies.co.il/en/systems/association-crm)** (in development). One system for the office of a contractors' association: membership renewal from a link on the phone, payments and receipts, a single inbox for WhatsApp, SMS and email, events, and case tracking with the Registrar of Contractors.
- **[WhatsApp AI agent for a real-estate broker](https://x-technologies.co.il/en/systems/real-estate-whatsapp-agent)** (went live in August 2026). Answers the broker's clients from listings synced from Yad2 and hands viewing requests to a person. The protection is enforced in code and in the database, not in a prompt: the customer-facing bot runs on its own, without the Yad2 password, without file access and without a way to run commands, and it reads the data through four fixed, read-only queries.
- **A clickable demo before a quote.** Before an organization commits to a project, I build it a clickable demo within days, in Hebrew, with its own terms and workflows and with fictional records. [How that works](https://x-technologies.co.il/en/systems).

## Talks and workshops

I give AI talks and workshops for managers and organizations, small businesses, schools and developers: a 40 to 60 minute talk, a half-day workshop, or a series of sessions. For development teams there is a dedicated workshop, Claude Code for developers.

Recent ones, each with a write-up:

- [Yeshivat Ohalei Tmimim, Kfar Chabad](https://x-technologies.co.il/en/blog/ai-course-teachers-ohalei-tmimim): "AI behind the scenes", a 30-hour course for the teaching staff, funded by the Ministry of Labor
- [The Lahav leadership conference](https://x-technologies.co.il/en/blog/less-operations-more-leadership), held by the chamber of self-employed and business organizations in Israel: "Implementing AI in your organization: the chat answers, the agent works", a 40-minute talk
- [The Mekushar Bakol 15 conference, Ashkelon](https://x-technologies.co.il/en/blog/the-chat-answers-the-agent-works): "The chat answers. The agent works."
- [Yeshivat Ohalei Tmimim, Kfar Chabad](https://x-technologies.co.il/en/blog/ai-workshop-ohalei-tmimim): a four-session AI workshop for students
- [The Ayarat Pituach (עיירת פיתוח) community, Kiryat Malakhi](https://x-technologies.co.il/en/blog/ai-developer-toolkit-iyarat-pituach): "The AI developer's toolbox", a talk and a workshop

[Book a talk or a workshop](https://x-technologies.co.il/en/services/training)

## Get in touch

[x-technologies.co.il/en/contact](https://x-technologies.co.il/en/contact) · [LinkedIn](https://www.linkedin.com/in/sagi-tawil-707ba750/) · [office@x-technologies.co.il](mailto:office@x-technologies.co.il)

<div dir="rtl">

## בעברית

שגיא טויל. VP R&D ב־Style, מרצה ומנחה סדנאות AI למנהלים, לארגונים ולמפתחים, ויועץ AI לעסקים. פחות דיבורים על AI, יותר תהליכים, אוטומציות וכלים שעובדים בפועל.

**חדש: [גמ״ח קוד (code-gemach)](https://github.com/sagi770/code-gemach/blob/main/README.he.md).** נשארו לכם טוקנים במנוי של Claude Code או Codex? בוחרים משימה מהרשימה, מדביקים משפט אחד, והכלי עובד, מסביר בעברית, ולא מפרסם דבר בלי אישור שלכם. לא צריך לדעת לתכנת. צריך להבין מה השתנה. [הסיפור המלא](https://x-technologies.co.il/blog/code-gemach-spare-ai-open-source) · [להוספת פרויקט](https://github.com/sagi770/code-gemach/issues/new?template=add-my-project.yml)

המוצרים, הקוד הפתוח, המערכות לארגונים וההרצאות שמופיעים כאן מפורטים בעברית באתר:

[האתר](https://x-technologies.co.il) · [מערכות שבניתי](https://x-technologies.co.il/systems) · [הרצאות וסדנאות](https://x-technologies.co.il/services/training) · [בלוג](https://x-technologies.co.il/blog) · [יצירת קשר](https://x-technologies.co.il/contact)

</div>
