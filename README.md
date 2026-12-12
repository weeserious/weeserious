## Hi, I'm Elvis

Backend and DevOps engineer from Nairobi. I work as a software developer at
Ujuzi Craft / OneTouch. Most of what I build has to do with payments,
accounting and payroll.

These are my own projects. They're running at
[elkardev.co.ke](https://portfolio.elkardev.co.ke) if you want to try them.

**[Platform](https://github.com/weeserious/platform)** ([live](https://platform.elkardev.co.ke))<br>
A small Kubernetes (k3s) setup on a VPS that hosts all the projects here.
Pushing to main runs the tests, builds the image and Argo CD deploys it.
Prometheus, Grafana and Loki for monitoring and logs.

**[Mkoba](https://github.com/weeserious/mkoba)** ([live](https://mkoba.elkardev.co.ke))<br>
A wallet API in Go with Postgres and Kafka. Accounts, deposits and transfers,
with traces in Jaeger so you can see each transfer go through the system.

**[Kinga](https://github.com/weeserious/kinga)** ([live](https://soc.elkardev.co.ke))<br>
Security monitoring for the server above. It reads the SSH, firewall and web
logs, runs detection rules mapped to MITRE ATT&CK, and groups what it finds
into incidents. The dashboard shows the real attacks hitting the server.

**[CoreLink](https://github.com/weeserious/t24)** ([live](https://t24.elkardev.co.ke))<br>
A payment hub in Java / Spring Boot that sits between a bank's channels and
its core banking system. Handles ISO 8583 and ISO 20022 messages.

**[Lookout](https://github.com/weeserious/lookout)** ([live](https://lookout.elkardev.co.ke))<br>
A status page in Go. Checks my sites every 30 seconds and sends me a
Telegram message when one goes down.

**[Savannah Clinic](https://github.com/weeserious/savannah-clinic)** ([live](https://clinic.elkardev.co.ke))<br>
A Django app running on AWS, set up with Terraform and deployed with GitHub
Actions.

**Tools I use most:** Go, Java, Python, PostgreSQL, Kafka, Docker, Kubernetes,
Terraform, AWS, GitHub Actions, MITRE ATT&CK.

**Contact:** karanjaelvis429@gmail.com
