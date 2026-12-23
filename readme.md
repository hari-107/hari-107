![Hariprasath S K: backend development, cybersecurity, and open source.](./assets/field-notes.svg)

> Follow the packet. Fix what breaks.

[Browse repos](https://github.com/hari-107?tab=repositories) · [See my contributions](#-open-source-contributions)

<details>
<summary>Field note 01 · What happens if the queue goes down?</summary>

In my [Email Job Scheduler](https://github.com/hari-107/email-scheduler), PostgreSQL keeps a record of pending work. On restart, the scheduler uses that record to find jobs that never made it into Redis and requeues them with stable job IDs.

</details>

---

## 👨‍💻 About Me

I'm a **Computer Science and Cybersecurity student** who learns best by building, testing, and breaking things in controlled labs. I'm interested in the intersection of security and software engineering—from investigating suspicious logs to building useful web applications.

- 🔐 Interested in **application security, threat detection, and ethical hacking**
- ☁️ Learning more about **cloud computing, cloud security, and DevOps**
- 🐧 Comfortable exploring **Linux, networking, and command-line tools**
- 🧪 Enjoy **CTFs, hands-on labs, and practical security experiments**
- 🤝 Open to collaborating on useful **cybersecurity, backend, and open-source projects**

> *Build it. Test it. Secure it. Keep learning.*

---

## ⚙️ Tech Stack

<div align="center">

### Languages & Web
<img src="https://skillicons.dev/icons?i=python,java,html,css,js&perline=5" alt="Python, Java, HTML, CSS and JavaScript" />

### Databases, Systems & Tools
<img src="https://skillicons.dev/icons?i=mysql,postgres,linux,bash,git,github,docker&perline=7" alt="MySQL, PostgreSQL, Linux, Bash, Git, GitHub and Docker" />

</div>

**Security tools I explore:** Wireshark · Nmap · Burp Suite · Hydra  
**Areas I'm developing:** Log analysis · Secure coding · Cloud fundamentals · CI/CD

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🛡️ LLM Prompt Injection Firewall</h3>
      Exploring defenses against prompt-injection attempts in LLM-powered applications.
      <br/><br/>
      <a href="https://github.com/hari-107/llm-prompt-injection-firewall"><img src="https://img.shields.io/badge/View%20Repository-2563eb?style=for-the-badge&logo=github&logoColor=white" alt="View LLM Prompt Injection Firewall repository" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🔎 Centralized Log Monitoring</h3>
      A log-monitoring project using Django, Filebeat, and Elasticsearch, with rule-based detection for suspicious activity.
      <br/><br/>
      <a href="https://github.com/hari-107/centralized_log_monitoring"><img src="https://img.shields.io/badge/View%20Repository-0f766e?style=for-the-badge&logo=github&logoColor=white" alt="View Centralized Log Monitoring repository" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📬 Email Job Scheduler</h3>
      Schedules emails with BullMQ and Redis. PostgreSQL tracks pending jobs so they can be recovered after a restart, and a Next.js dashboard shows their status.
      <br/><br/>
      <a href="https://github.com/hari-107/email-scheduler"><img src="https://img.shields.io/badge/View%20Repository-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="View Email Job Scheduler repository" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🧰 More Experiments</h3>
      Browse my repositories for smaller projects, learning experiments, and practical builds.
      <br/><br/>
      <a href="https://github.com/hari-107?tab=repositories"><img src="https://img.shields.io/badge/All%20Repositories-334155?style=for-the-badge&logo=github&logoColor=white" alt="Browse all repositories" /></a>
    </td>
  </tr>
</table>

---

## 🌱 Open Source Contributions

- **OmniRoute** — Diagnosed and reported a cached-quota bug that incorrectly presented a local retry timer as Kiro's credit reset time. Proposed regression tests; the upstream fix separates both timestamps while preserving quota enforcement. [My report #23838](https://github.com/cheaper-inference/OmniRoute/issues/23838) · [Merged fix #23847](https://github.com/cheaper-inference/OmniRoute/pull/23847) by gaurav0107
- **AlterSend** — Built a shared “Copy all texts” action for desktop, mobile, and web that preserves snippet order and whitespace. [Merged PR #106](https://github.com/denislupookov/altersend/pull/106) · [Separate whitespace bug report #104](https://github.com/denislupookov/altersend/issues/104)
- **django-import-export** — Diagnosed and reported a CLI bug that returned success after rejecting a row. The upstream fix now reports validation failures and rolls back the import when transactions are enabled. [My report #2244](https://github.com/django-import-export/django-import-export/issues/2244) · [Merged fix #2247](https://github.com/django-import-export/django-import-export/pull/2247) by Abdeldjalil Chougui
- **REA** — Added Erlang BEAM local-function reporting in [open PR #18624](https://github.com/morluto/rea/pull/18624). Separately, reported an HTML script-resolution bug in [#17782](https://github.com/morluto/rea/issues/17782), fixed by sx4im in [merged PR #17789](https://github.com/morluto/rea/pull/17789).
- **Saleor** — Reported a GraphQL checkout validation issue and documented regression cases. [My report #20089](https://github.com/saleor/saleor/issues/20089) · [Open fix #20090](https://github.com/saleor/saleor/pull/20090) by jayant733

---

## 🏅 Learning & Practice

- 🧩 Practising cybersecurity through CTFs and hands-on labs
- 🕵️ Completed the **LetsDefend SOC Analyst Learning Path**
- 📚 Continuously building skills in Linux, networking, security monitoring, and cloud concepts

---

## 📈 GitHub Analytics

<div align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=hari-107&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub statistics" />
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hari-107&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Most used languages" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=hari-107&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" width="70%" />
</div>

<div align="center">
  <a href="https://github.com/hari-107#contributions"><img src="./assets/contribution-signal.svg" alt="Contribution Signal: 27 GitHub contributions from November 20 to December 20, 2026" width="100%" /></a>
  <br/>
  <a href="https://github.com/hari-107#contributions">View live contributions on GitHub</a>
</div>

---

## 🤝 Let's Connect

I'm always happy to connect with people who enjoy building things, learning security, and sharing knowledge.

<div align="center">
  <a href="https://github.com/hari-107"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github" alt="Follow on GitHub" /></a>
  <a href="https://github.com/hari-107?tab=repositories"><img src="https://img.shields.io/badge/Explore-Projects-2563eb?style=for-the-badge&logo=github" alt="Explore projects" /></a>
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:2563eb,100:0f172a&height=110&section=footer" width="100%" alt="Animated blue wave footer" />
</div>
