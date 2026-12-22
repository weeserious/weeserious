## Hi, I'm Elvis

Backend and DevOps engineer from Nairobi. I work as a software developer at
Ujuzi Craft / OneTouch. Most of what I build has to do with payments,
accounting and payroll.

These are my own projects, in Python and Go. The newer ones are running at
[elkardev.co.ke](https://portfolio.elkardev.co.ke) if you want to try them.

### Newer projects

**[Clinic Booking](https://github.com/weeserious/clinic-booking)** ([booking site](https://clinic-booking.elkardev.co.ke) · [API reference](https://clinic-booking.elkardev.co.ke/docs))<br>
A REST API in Python (FastAPI) for booking doctor appointments in 30-minute
slots, with cancel and reschedule, plus a booking site for patients. Postgres
stops double booking, and a merged pull request runs the tests and deploys with
no downtime.

**[Savannah Clinic](https://github.com/weeserious/savannah-clinic)** ([live](https://clinic.elkardev.co.ke))<br>
A Django app for registering patients at a community clinic and recording their
visits. Runs on AWS, set up with Terraform and deployed with GitHub Actions.

**[Kinga](https://github.com/weeserious/kinga)** ([live](https://soc.elkardev.co.ke))<br>
Security monitoring in Go for my Kubernetes server. It reads the SSH, firewall
and web logs, runs detection rules mapped to MITRE ATT&CK, and groups what it
finds into incidents. The dashboard shows the real attacks hitting the server.

**[Mkoba](https://github.com/weeserious/mkoba)** ([live](https://mkoba.elkardev.co.ke))<br>
A wallet API in Go with Postgres and Kafka. Accounts, deposits and transfers,
with traces in Jaeger so you can see each transfer go through the system.

### Older projects

**[DeepCare](https://github.com/weeserious/deepcare)** (2024)<br>
A Django app for student mental wellbeing. Emotion detection from webcam images
with DeepFace, wellbeing goals, and separate accounts for students and
counsellors.

**[Schoolcare](https://github.com/weeserious/Schoolcare)** (2024)<br>
A smaller version of DeepCare with a chatbot built with Keras.

**[WeCare](https://github.com/weeserious/WeCare)** (2022)<br>
A Django app that connects donors with places that need help, such as
children's homes. Receivers post requests and donors pledge donations.

**Tools I use most:** Go, Java, Python, PostgreSQL, Kafka, Docker, Kubernetes,
Terraform, AWS, GitHub Actions, MITRE ATT&CK.

**Contact:** karanjaelvis429@gmail.com
