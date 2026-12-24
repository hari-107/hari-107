<div align="center">

![Hariprasath S K: backend development, cybersecurity, and open source.](./assets/field-notes.svg)

<img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=900&color=22D3EE&center=true&vCenter=true&width=640&lines=Follow+the+packet.+Fix+what+breaks.;Backend+%C2%B7+security+tools+%C2%B7+open+source;Every+project+starts+with+a+question" alt="Follow the packet. Fix what breaks." />

[Field notes](#-field-notes) · [Side quests](#-side-quests) · [Upstream log](#-upstream-log) · [CTF corner](#-ctf-corner) · [All repos](https://github.com/hari-107?tab=repositories)

</div>

## 💻 whoami

```console
$ whoami
Hariprasath S K · Computer Science & Cybersecurity student

$ cat ~/interests
application security · threat detection · ethical hacking
backend systems that survive a crash

$ cat ~/learning
cloud security · DevOps · CI/CD · log analysis

$ cat ~/now
PhrasePilot v1.0 shipped on Dec 23, 2026. Desktop support is next.
REA #18624 (Erlang BEAM local functions) is waiting on review.

$ cat ~/motto
Build it. Test it. Secure it. Keep learning.
```

## 🧭 Field notes

Each project here started as a question. These are the answers I built.

<table>
<tr>
<td width="50%" valign="top">

<sub><code>FIELD NOTE 01</code></sub>

### What happens if the queue goes down?

**[Email Job Scheduler](https://github.com/hari-107/email-scheduler)** schedules emails with BullMQ and Redis. PostgreSQL keeps a record of pending work, so after a restart the scheduler finds jobs that Redis lost and requeues them under stable job IDs.

A [restart test](https://github.com/hari-107/email-scheduler/blob/main/backend/scripts/restart-test.mjs) kills the API with `SIGKILL` mid-flight, starts it again, and checks that every email still sends exactly once.

<sub>TypeScript · BullMQ · Redis · PostgreSQL · Next.js</sub>

</td>
<td width="50%" valign="top">

<sub><code>FIELD NOTE 02</code></sub>

### What if the prompt is the payload?

**[LLM Prompt Injection Firewall](https://github.com/hari-107/llm-prompt-injection-firewall)** sits on both sides of a local Ollama model. It decodes and normalizes each prompt, then scores it against rules and classifier signals before the model sees it. Replies are checked for secrets, personal data and leaked instructions before you see them.

Every decision goes into an audit log with a request ID.

<sub>Python · Django · React · Ollama</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub><code>FIELD NOTE 03</code></sub>

### Can a scam check work without uploading your chats?

**[GhostSignal](https://github.com/hari-107/ghost-signal)** checks texts, emails and screenshots for scam tactics in Chrome. Gemini Nano gives the first opinion on your device. Unclear cases get a cloud second opinion, but the cloud only sees a copy with personal details replaced by placeholders like `[NAME_1]`.

The privacy scan runs in `ONLY_ON_DEVICE` mode, which throws an error instead of falling back to the cloud.

<sub>TypeScript · Firebase AI Logic · Gemini Nano · Firestore</sub>

</td>
<td width="50%" valign="top">

<sub><code>FIELD NOTE 04</code></sub>

### Where do attacks hide in the logs?

**[Centralized Log Monitoring](https://github.com/hari-107/centarlized_log_monitoring)** ships logs through Filebeat into Elasticsearch. A Django pipeline runs rule-based detection for SSH brute force, SQL injection, XSS, web shells, directory traversal and more. Matches become scored threat records on a dashboard and in email alerts.

<sub>Python · Django · Elasticsearch · Filebeat · Docker Compose · forked from abisheak4757/centarlized_log_monitoring</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<sub><code>FIELD NOTE 05</code></sub>

### What can a site tell you before you break anything?

**[WebSec Scanner](https://github.com/hari-107/web-scanner)** runs an 11-stage assessment: recon, TLS, fingerprinting, ports, directories and crawling, then non-destructive SQLi, XSS and misconfiguration tests. Findings come with CVSS, CWE, evidence and a PDF report.

It uses nmap, ffuf, whatweb and nikto when they're installed and falls back to built-in Python checks when they aren't. No scan starts until you confirm you're authorized to test the target.

<sub>Python · Django</sub>

</td>
<td width="50%" valign="top">

<sub><code>FIELD NOTE 06</code></sub>

### Can autocomplete learn how you write without sending it anywhere?

**[PhrasePilot](https://github.com/hari-107/PhrasePilot)** suggests words and phrases as you type in Chrome, Brave and Edge. It works offline, learns your repeated phrases on your device, and stays out of login, payment, email-address and search fields.

Type `Can you please ch` and press <kbd>Tab</kbd>.

[![Latest PhrasePilot release](https://img.shields.io/github/v/release/hari-107/PhrasePilot?style=flat-square&label=release&color=22d3ee)](https://github.com/hari-107/PhrasePilot/releases/latest)

<sub>TypeScript · browser extension</sub>

</td>
</tr>
</table>

<details>
<summary><b>Trace a prompt through the firewall (diagram)</b></summary>
<br/>

```mermaid
flowchart LR
    A([Your prompt]) --> B{Input check}
    B -- block --> X[Model is never called]
    B -- pass --> C[Local Ollama model]
    C --> D{Output check}
    D -- block --> Y[Reply withheld]
    D -- pass or masked --> E([Reply shown])
```

</details>

## 🎒 Side quests

| Project | What it is |
| --- | --- |
| 👻 **[Cursed Inbox](https://github.com/hari-107/Cursed-Inbox)** · [live demo](https://cursed-inbox.vercel.app) | An email client that gets haunted while you ignore it. Unanswered messages decay, and after 21 in-world days (about 8 real minutes) they rise from the dead. Replying is the only way out. |
| 🎬 **[moviebot](https://github.com/hari-107/movii)** | A Telegram bot that messages you when BookMyShow opens bookings for a movie in your city, with a price budget for each favourite theatre. |
| 🚚 **[VIKMO Dealer Desk](https://github.com/hari-107/vikmo)** | A Django and React workspace for an automotive distributor: inventory, dealers, orders and weekly SKU demand forecasts. |
| 🔐 **[Crypto Lab](https://github.com/hari-107/crypto-lab)** | My first project. Caesar, XOR, Base64, Vigenère and SHA-256, with a "magic" button that guesses which one you're looking at. |
| 🧩 **[Crypto Puzzle](https://github.com/hari-107/crpto_puzzle_main)** | A timed cryptography quiz with scores and an admin panel, in PHP and MySQL. |

## 🌱 Upstream log

Bugs I found or fixed in other people's projects. The status badges update live.

| Project | The problem | My part | Status |
| --- | --- | --- | --- |
| **OmniRoute** | A cached Kiro quota error showed the local retry timer as the credit reset time | Diagnosed and [reported it](https://github.com/cheaper-inference/OmniRoute/issues/23838), proposed regression tests | [![fix #23847](https://img.shields.io/github/pulls/detail/state/cheaper-inference/OmniRoute/23847?style=flat-square&label=fix%20%2323847)](https://github.com/cheaper-inference/OmniRoute/pull/23847) by gaurav0107 |
| **django-import-export** | `manage.py import` exited with status 0 after rejecting rows that failed validation | [Reported it](https://github.com/django-import-export/django-import-export/issues/2244) | [![fix #2247](https://img.shields.io/github/pulls/detail/state/django-import-export/django-import-export/2247?style=flat-square&label=fix%20%232247)](https://github.com/django-import-export/django-import-export/pull/2247) by Abdeldjalil Chougui |
| **AlterSend** | The receive screen had no way to copy every text at once | Built **Copy all texts** for desktop, mobile and web, keeping snippet order and whitespace | [![PR #106](https://img.shields.io/github/pulls/detail/state/denislupookov/altersend/106?style=flat-square&label=PR%20%23106)](https://github.com/denislupookov/altersend/pull/106) |
| **AlterSend** | Adding a text snippet stripped indentation and trailing newlines | [Reported it](https://github.com/denislupookov/altersend/issues/104) | [![report #104](https://img.shields.io/github/issues/detail/state/denislupookov/altersend/104?style=flat-square&label=report%20%23104)](https://github.com/denislupookov/altersend/issues/104) |
| **REA** | Erlang BEAM analysis didn't report local functions | Added reporting from BEAM `LocT` chunks | [![PR #18624](https://img.shields.io/github/pulls/detail/state/morluto/rea/18624?style=flat-square&label=PR%20%2318624)](https://github.com/morluto/rea/pull/18624) |
| **REA** | HTML analysis applied a later `<base href>` to an earlier script | [Reported it](https://github.com/morluto/rea/issues/17782) | [![fix #17789](https://img.shields.io/github/pulls/detail/state/morluto/rea/17789?style=flat-square&label=fix%20%2317789)](https://github.com/morluto/rea/pull/17789) by sx4im |
| **Saleor** | `orderCreateFromCheckout` created an order with an empty private metadata key | [Reported it](https://github.com/saleor/saleor/issues/20089) with regression cases | [![fix #20090](https://img.shields.io/github/pulls/detail/state/saleor/saleor/20090?style=flat-square&label=fix%20%2320090)](https://github.com/saleor/saleor/pull/20090) by jayant733 |

## 🧰 Workbench

<div align="center">

<img src="https://skillicons.dev/icons?i=python,ts,js,java,php,html,css&perline=7" alt="Python, TypeScript, JavaScript, Java, PHP, HTML and CSS" />

<img src="https://skillicons.dev/icons?i=django,react,nextjs,nodejs,tailwind,vite,firebase&perline=7" alt="Django, React, Next.js, Node.js, Tailwind CSS, Vite and Firebase" />

<img src="https://skillicons.dev/icons?i=postgres,mysql,redis,elasticsearch,docker,linux,bash,git,github&perline=9" alt="PostgreSQL, MySQL, Redis, Elasticsearch, Docker, Linux, Bash, Git and GitHub" />

</div>

**Security tools:** <kbd>Wireshark</kbd> <kbd>Nmap</kbd> <kbd>Burp Suite</kbd> <kbd>Hydra</kbd><br/>
**Wired into my scanner:** <kbd>ffuf</kbd> <kbd>gobuster</kbd> <kbd>whatweb</kbd> <kbd>nikto</kbd>

## 🏁 CTF corner

One string, one flag:

```text
aGFyaXtmMGxsMHdfdGgzX3A0Y2szdH0gfCBtb3JlIGZsYWdzOiBnaXRodWIuY29tL2hhcmktMTA3L2RlZmNvbi13cml0ZXVwcw==
```

<details>
<summary>Need a hint?</summary>
<br/>
Look at how it ends. Two <code>=</code> signs are padding, and only one common encoding pads like that.
</details>

- **[DEF CON CTF 2026 writeups](https://github.com/hari-107/defcon-writeups):** Absolute Cinema (OSINT) and Revelations (cryptography)
- **[ShadowFox internship](https://github.com/hari-107/shadowfox-internship):** penetration-testing reports and lab evidence, from beginner to advanced
- **LetsDefend SOC Analyst Learning Path:** completed

## 📈 Telemetry

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=hari-107&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&custom_title=Hariprasath%27s%20GitHub%20Stats" alt="Hariprasath's GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hari-107&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Most used languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=hari-107&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" width="70%" />
</div>

## 🤝 Let's build something

I'm happy to connect with people who enjoy building things, learning security and sharing what they find. I'm open to collaborating on security tools, backend systems and open-source projects.

<div align="center">
  <a href="https://github.com/hari-107"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github" alt="Follow on GitHub" /></a>
  <a href="https://github.com/hari-107?tab=repositories"><img src="https://img.shields.io/badge/Explore-Projects-2563eb?style=for-the-badge&logo=github" alt="Explore projects" /></a>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:2563eb,100:0f172a&height=110&section=footer" width="100%" alt="Blue wave footer" />
</div>
