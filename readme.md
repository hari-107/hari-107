<div align="center">

<img src="./assets/duck-banner.svg" width="100%" alt="Hi, I'm Hari! I build backends, try to break them, and fix them before anyone notices. A cartoon rubber duck floating in a pond looks at a bug through a magnifying glass and says: Found a bug!" />

<img src="https://readme-typing-svg.demolab.com/?font=Fredoka&weight=600&size=22&duration=3000&pause=1200&color=E63946&center=true&vCenter=true&width=640&lines=Currently+explaining+a+bug+to+my+rubber+duck...;I+find+bugs.+Sometimes+they%27re+even+in+my+own+code.;Powered+by+curiosity+and+Ctrl%2BZ" alt="Currently explaining a bug to my rubber duck..." />

**[Stuff I made](#-stuff-i-made)** · **[Bug hunting](#-bug-hunting-in-other-peoples-code)** · **[Achievements](#-achievements-unlocked)** · **[Jokes](#-joke-break)** · **[Secret message](#-secret-message)**

</div>

## 🎮 Player profile

```text
PLAYER .......... Hariprasath S K (Hari)
CLASS ........... Computer Science & Cybersecurity student
MAIN QUEST ...... build backends that survive a crash
SIDE QUEST ...... find bugs in other people's code
SIDEKICK ........ a rubber duck that hears about every bug
NOW PLAYING ..... PhrasePilot v1.0, shipped December 23, 2026
WAITING ON ...... a review for my REA pull request
LEVELING UP ..... cloud security, DevOps, CI/CD
WEAKNESS ........ "just one more quick fix"

STATS (self-reported, not peer reviewed)
curiosity ....... ██████████ 10/10
debugging ....... █████████░  9/10
reading docs .... ██████░░░░  6/10
naming things ... ███░░░░░░░  3/10
sleep schedule .. ██░░░░░░░░  2/10
```

## 🔨 Stuff I made

<table>
<tr>
<td width="50%" valign="top">

### 📬 [Email Job Scheduler](https://github.com/hari-107/email-scheduler)

**I crash this server on purpose.**

It schedules emails with BullMQ and Redis and keeps a record of pending work in PostgreSQL. My [restart test](https://github.com/hari-107/email-scheduler/blob/main/backend/scripts/restart-test.mjs) kills the server with `SIGKILL` while emails are still waiting to go out, brings it back, and checks that every email still goes out exactly once.

<sub>TypeScript · BullMQ · Redis · PostgreSQL · Next.js</sub>

</td>
<td width="50%" valign="top">

### 🛡️ [LLM Prompt Injection Firewall](https://github.com/hari-107/llm-prompt-injection-firewall)

**You: "Ignore all previous instructions." My firewall: "No."**

A bouncer for a local AI chatbot. It checks every prompt before the model sees it and every reply before you do. Sneaky prompts get stopped at the door, and replies that leak secrets or personal data get masked.

<sub>Python · Django · React · Ollama</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👻 [Cursed Inbox](https://github.com/hari-107/Cursed-Inbox)

**Your unanswered emails, but haunted.**

Ignore a message and it starts to rot. It goes sepia, blood drips, cracks spread and the text turns into creepy glyphs. After 21 in-world days (about 8 minutes in the demo) it rises from the dead. Replying is the only way out.

[![Play the demo](https://img.shields.io/badge/play-the%20demo-8250DF?style=flat-square)](https://cursed-inbox.vercel.app)

<sub>JavaScript · Gmail API</sub>

</td>
<td width="50%" valign="top">

### 🕵️ [GhostSignal](https://github.com/hari-107/ghost-signal)

**Is this text a scam? Ask your laptop before the cloud.**

Paste a sketchy text, email or screenshot and GhostSignal tells you if it looks like a scam and which pressure tricks it's pulling. Gemini Nano, a small AI model inside Chrome, takes the first look on your own device. The cloud only ever sees a copy with personal details swapped for placeholders like `[NAME_1]`.

<sub>TypeScript · Firebase · Gemini Nano</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⌨️ [PhrasePilot](https://github.com/hari-107/PhrasePilot)

**Autocomplete that keeps your secrets.**

It suggests words and phrases as you type in Chrome, Brave and Edge. It works offline, learns the phrases you repeat, and keeps them on your device. It stays quiet in password, payment and search boxes.

Try it: type `Can you please ch` and press <kbd>Tab</kbd>.

[![Latest PhrasePilot release](https://img.shields.io/github/v/release/hari-107/PhrasePilot?style=flat-square&label=release&color=1F6FEB)](https://github.com/hari-107/PhrasePilot/releases/latest)

<sub>TypeScript · browser extension</sub>

</td>
<td width="50%" valign="top">

### 🍿 [moviebot](https://github.com/hari-107/movii)

**Stop refreshing BookMyShow.**

A Telegram bot that messages you when ticket bookings open for a movie in your city. It can also wait until the movie opens at your favourite theatre, within your budget.

<sub>Python · Telegram Bot API · SQLite</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📜 [Centralized Log Monitoring](https://github.com/hari-107/centarlized_log_monitoring)

**Reads server logs so nobody else has to.**

Filebeat collects the logs, Elasticsearch stores them, and a Django dashboard flags SSH brute force, SQL injection, XSS and web shells.

<sub>Python · Django · Elasticsearch · Docker · forked from abisheak4757/centarlized_log_monitoring</sub>

</td>
<td width="50%" valign="top">

### 🕸️ [WebSec Scanner](https://github.com/hari-107/web-scanner)

**Pokes websites for weak spots, politely.**

It runs 11 checks, from DNS lookups to SQL injection and XSS tests, and hands you a PDF report. It won't start until you tick a box saying you're allowed to scan the site.

<sub>Python · Django</sub>

</td>
</tr>
</table>

**Also in the toy box:**

- 🔐 **[Crypto Lab](https://github.com/hari-107/crypto-lab):** my very first project. It has a magic button that guesses how a message was scrambled.
- 🧩 **[Crypto Puzzle](https://github.com/hari-107/crpto_puzzle_main):** a timed cryptography quiz with a scoreboard.
- 🚚 **[VIKMO Dealer Desk](https://github.com/hari-107/vikmo):** inventory, orders and demand forecasts for an automotive distributor.

## 🐛 Bug hunting in other people's code

Bugs I reported and features I added in open source projects. The status badges update by themselves.

| Project | What was wrong | My part | Status |
| --- | --- | --- | --- |
| **OmniRoute** | Said your credits would reset when a local retry timer ran out. They wouldn't. | Found it, [reported it](https://github.com/cheaper-inference/OmniRoute/issues/23838) and suggested regression tests | [![fix #23847](https://img.shields.io/github/pulls/detail/state/cheaper-inference/OmniRoute/23847?style=flat-square&label=fix%20%2323847)](https://github.com/cheaper-inference/OmniRoute/pull/23847) by gaurav0107 |
| **django-import-export** | `manage.py import` rejected bad rows, then exited with status 0 like nothing happened | [Reported it](https://github.com/django-import-export/django-import-export/issues/2244) | [![fix #2247](https://img.shields.io/github/pulls/detail/state/django-import-export/django-import-export/2247?style=flat-square&label=fix%20%232247)](https://github.com/django-import-export/django-import-export/pull/2247) by Abdeldjalil Chougui |
| **AlterSend** | Adding a text snippet quietly ate its indentation and trailing newlines | [Reported it](https://github.com/denislupookov/altersend/issues/104) | [![fix #105](https://img.shields.io/github/pulls/detail/state/denislupookov/altersend/105?style=flat-square&label=fix%20%23105)](https://github.com/denislupookov/altersend/pull/105) by OnurrUgur |
| **AlterSend** | There was no way to copy all your texts at once | Built the **Copy all texts** button for desktop, mobile and web | [![PR #106](https://img.shields.io/github/pulls/detail/state/denislupookov/altersend/106?style=flat-square&label=PR%20%23106)](https://github.com/denislupookov/altersend/pull/106) |
| **REA** | A `<base href>` reached back in time and changed scripts written before it | [Reported it](https://github.com/morluto/rea/issues/17782) | [![fix #17789](https://img.shields.io/github/pulls/detail/state/morluto/rea/17789?style=flat-square&label=fix%20%2317789)](https://github.com/morluto/rea/pull/17789) by sx4im |
| **REA** | Erlang BEAM files kept their local functions to themselves | Wrote a PR that reads them from `LocT` chunks | [![PR #18624](https://img.shields.io/github/pulls/detail/state/morluto/rea/18624?style=flat-square&label=PR%20%2318624)](https://github.com/morluto/rea/pull/18624) |
| **Saleor** | Checkout could create an order with an empty private metadata key | [Reported it](https://github.com/saleor/saleor/issues/20089) with test cases | [![fix #20090](https://img.shields.io/github/pulls/detail/state/saleor/saleor/20090?style=flat-square&label=fix%20%2320090)](https://github.com/saleor/saleor/pull/20090) by jayant733 |

## 🏆 Achievements unlocked

| | Achievement | Unlocked by |
| :-: | --- | --- |
| 🐞 | **Bug whisperer** | Reporting bugs that got fixed in OmniRoute, django-import-export, AlterSend and REA |
| 🚢 | **Ship it!** | Releasing [PhrasePilot v1.0](https://github.com/hari-107/PhrasePilot/releases/tag/v1.0) |
| 🔀 | **Merged!** | Getting **Copy all texts** merged into AlterSend |
| 🚩 | **Flag collector** | Writing up two [DEF CON CTF 2026 challenges](https://github.com/hari-107/defcon-writeups): Absolute Cinema and Revelations |
| 📋 | **Log detective** | Completing the LetsDefend SOC Analyst Learning Path |
| 🦊 | **Fox in training** | Writing penetration-testing reports for the [ShadowFox internship](https://github.com/hari-107/shadowfox-internship) |
| 🔒 | **???** | Still loading... |

## 🧰 Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,java,php,html,css&perline=7&theme=light" alt="Python, TypeScript, JavaScript, Java, PHP, HTML and CSS" />

<img src="https://skillicons.dev/icons?i=django,react,nextjs,nodejs,tailwind,vite,firebase&perline=7&theme=light" alt="Django, React, Next.js, Node.js, Tailwind CSS, Vite and Firebase" />

<img src="https://skillicons.dev/icons?i=postgres,mysql,redis,elasticsearch,docker,linux,bash,git,github&perline=9&theme=light" alt="PostgreSQL, MySQL, Redis, Elasticsearch, Docker, Linux, Bash, Git and GitHub" />

</div>

**Security toys** (only on systems I'm allowed to poke): <kbd>Wireshark</kbd> <kbd>Nmap</kbd> <kbd>Burp Suite</kbd> <kbd>Hydra</kbd>

## 😂 Joke break

Click a joke to see the punchline.

<details>
<summary><b>Why is this profile so bright?</b></summary>
<br/>
Because light attracts bugs, and I collect them.
</details>

<details>
<summary><b>Why did the SQL query walk up to two tables?</b></summary>
<br/>
It wanted to ask, "Can I JOIN you?"
</details>

<details>
<summary><b>Knock knock.</b></summary>
<br/>
Race condition.<br/>
Who's there?
</details>

<details>
<summary><b>What does my rubber duck do all day?</b></summary>
<br/>
It listens to every bug I have, never interrupts, and never tells anyone it was a missing semicolon.
</details>

## 🥚 Secret message

The duck left you a note:

```text
UXVhY2shIFlvdSBmb3VuZCB0aGUgZmxhZzogaGFyaXt5MHVfZjB1bmRfdGgzX2R1Y2t9LiBNb3JlIHB1enpsZXM6IGdpdGh1Yi5jb20vaGFyaS0xMDcvZGVmY29uLXdyaXRldXBz
```

<details>
<summary>Need a hint?</summary>
<br/>
It's Base64. Paste it into any Base64 decoder, or run <code>echo 'the note' | base64 -d</code> in a terminal.
</details>

## 📊 Numbers go up

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=hari-107&show_icons=true&rank_icon=github&bg_color=FFF8E7&title_color=D7263D&icon_color=1F6FEB&text_color=2B2D42&ring_color=D7263D&border_color=FFD93D&border_radius=16&custom_title=Hari%27s%20Scoreboard" alt="Hari's GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hari-107&layout=compact&langs_count=8&bg_color=FFF8E7&title_color=D7263D&text_color=2B2D42&border_color=FFD93D&border_radius=16&custom_title=Languages%20I%20argue%20with" alt="Languages I argue with" />
</div>

<div align="center">
  <img width="70%" src="https://streak-stats.demolab.com/?user=hari-107&background=FFF8E7&border=FFD93D&stroke=FFD93D&ring=D7263D&fire=FF9F1C&currStreakNum=2B2D42&sideNums=2B2D42&currStreakLabel=D7263D&sideLabels=1F6FEB&dates=5C5F77&border_radius=16" alt="GitHub contribution streak" />
</div>

<div align="center">
<br/>

[![Follow the duck](https://img.shields.io/github/followers/hari-107?label=follow%20the%20duck&style=for-the-badge&logo=github&color=FFD93D&labelColor=2B2D42)](https://github.com/hari-107)
![Page views](https://komarev.com/ghpvc/?username=hari-107&label=page%20views%20%28some%20are%20me%29&color=D7263D&style=for-the-badge)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFD93D,50:FF6B6B,100:4D96FF&height=140&section=footer&text=Thanks%20for%20scrolling%20this%20far!&fontSize=30&fontColor=2B2D42&fontAlignY=72" width="100%" alt="Thanks for scrolling this far!" />

</div>
