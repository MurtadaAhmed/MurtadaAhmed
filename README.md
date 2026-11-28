# Hi, I'm Murtada

Technical Project Manager at Telus Digital. I work on AI tools from start to finish: business case, building the automation, security review, and handover. I write the code myself rather than just coordinating it, and I sit with the security team before each launch to check integrations, make sure sensitive data is handled properly, and close any gaps before things go live.

My background is Python backend development. Over the past couple of years I've been getting more into infrastructure and security. I set up a home server on Ubuntu with Apache, a mail server, DNS records and firewall rules, and found I really enjoyed that side of things. Now I'm leaning into it more deliberately.

---

## What I'm working on

**Internet Society Fellowship in Systems Security (Candidate)**

Completed the pre-fellowship training and submitted my project plan. The idea is to build an AI assistant that is intentionally vulnerable, run it through the OWASP Top 10 for LLM Applications to show each attack in action, then harden it and write up what works and why. Stack is Python and FastAPI running in Docker Compose, a local Ollama model so nothing leaves the machine, PostgreSQL for documents, pytest tests for each attack case, and GitHub Actions for CI and security scans.

**Google Professional Machine Learning Engineer** - currently studying, exam in January 2027

**Google Agentic AI Architecture** - currently studying, exam in March 2027

---

## Projects

**[Image Relevance Engine](https://github.com/MurtadaAhmed/flyrank-capstone-image-relevance)**

Built this during my internship at FlyRank AI. It matches images to blog posts using Google Gemini embeddings and cosine similarity. The whole stack runs in Docker Compose with isolated networks, secrets only via environment variables, nothing hardcoded. I logged every API call and model decision so you can trace any issue end-to-end. Added a confidence threshold that rejects weak matches, and turned each failure case into a pytest regression test. Finished at 75% Top-1 Precision on a labelled set. GitHub Actions runs a secrets and dependency scan on every push.

**KPI Intelligence Dashboard** *(Telus Digital)*

Dashboard for 10 team leads and 170 agents across 16 client accounts. Built with Fuel iX and Google Apps Script talking to the ServiceNow API. API access is scoped per integration, credentials never touch source code, and every AI decision gets logged. I ran it through UAT, trained the users, and handed it over. Saving about 83 hours a month. Team leads rated it 5 out of 5.

**Change-Ticket Documentation Automation** *(Telus Digital)*

Automated documentation across 149 accounts using Apps Script and the ServiceNow API. Rate-aware calls, credentials outside source, full change log in Google Sheets with email confirmations to account managers on every update.

**[AI Sheet Copilot](https://github.com/MurtadaAhmed/Google-Sheet-Custom-AI-Copilot)**

AI copilot built into Google Sheets. Controlled API access with an allowlist of action types so it can only do what it is supposed to do.

**Self-Hosted Ubuntu Server**

Personal project. Running Apache and an Axigen mail server on Ubuntu. Set up TLS, MX, SPF, DKIM and DMARC records, and firewall rules with iptables/ufw. Good way to actually see how HTTP and SMTP traffic moves rather than just reading about it.

---

## 📜 Certifications

**Google**
- IT Automation with Python Professional Certificate
- IT Support Professional Certificate
- Project Management Professional Certificate
- Professional Machine Learning Engineer *(in progress, expected January 2027)*
- Agentic AI Architecture Professional Certificate *(in progress, expected March 2027)*

**IBM**
- AI Engineering Professional Certificate
- AI Developer Professional Certificate
- Full Stack Software Developer Professional Certificate
- Data Science Professional Certificate
- RAG and Agentic AI Professional Certificate *(in progress)*

**Workato**
- Automation Pro I (Foundations Level 1)
- Automation Pro II (Foundations Level 2)

**Leadership & Process**
- Beyond Leadership Development Program, Axialent
- Situational Leadership Excellence (SLX), Ken Blanchard
- Lean Six Sigma Yellow Belt, Telus Digital

**Other**
- SoftUni Python Software Engineer Program

---

## 💻 Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi) ![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white) ![DjangoREST](https://img.shields.io/badge/DJANGO-REST-ff1709?style=for-the-badge&logo=django&logoColor=white&color=ff1709&labelColor=gray) ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white) ![Apache](https://img.shields.io/badge/apache-%23D42029.svg?style=for-the-badge&logo=apache&logoColor=white) ![Azure](https://img.shields.io/badge/azure-%230072C6.svg?style=for-the-badge&logo=microsoftazure&logoColor=white) ![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![React](https://img.shields.io/badge/-ReactJs-61DAFB?logo=react&logoColor=white&style=for-the-badge) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

---

## 📊 GitHub Stats

![](https://github-readme-stats.vercel.app/api?username=MurtadaAhmed&theme=dark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://github-readme-streak-stats.herokuapp.com/?user=MurtadaAhmed&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=MurtadaAhmed&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)
