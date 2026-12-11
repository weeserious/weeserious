<img src="assets/banner.svg" alt="Elvis Karanja, Backend & DevOps Engineer" width="100%">

I'm a backend and DevOps engineer in Nairobi. I mostly work on systems that
handle money: payments, ledgers, KRA eTIMS, M-Pesa and payroll. I like to see
a system through from the database design to the deployment and monitoring.

I work as a software developer at Ujuzi Craft / OneTouch. The projects below
are my own, and you can try them at
[elkardev.co.ke](https://portfolio.elkardev.co.ke).

## Projects

### [Platform](https://github.com/weeserious/platform) · [live](https://platform.elkardev.co.ke)

The Kubernetes (k3s) server that runs all my demos. It sits on a VPS behind
Cloudflare. When I push to main, the tests run, the new image goes to GitHub's
registry and Argo CD deploys it. Each app gets HTTPS, metrics, logs, an uptime
check and a nightly reset of its demo data. The repo also has Terraform for an
AWS version of the same setup.

`k3s` `Helm` `Argo CD` `Traefik` `cert-manager` `Prometheus` `Grafana` `Loki` `Cloudflare` `Terraform`

<img src="assets/platform.webp" alt="Platform architecture" width="100%">

### [Mkoba](https://github.com/weeserious/mkoba) · [live](https://mkoba.elkardev.co.ke)

A wallet in Go. Balances are kept in a double-entry ledger in Postgres, and
sending the same request twice never moves money twice. Each transfer is sent
on to Kafka, and a separate service builds the account history from it. You
can follow one transfer through all three services in Jaeger. In tests,
3,000 transfers at once, with services killed halfway, gave no errors and the
books still balanced.

`Go` `PostgreSQL` `Kafka / Redpanda` `OpenTelemetry` `Jaeger` `Prometheus`

<img src="assets/mkoba-trace.webp" alt="One transfer traced across API, relay and consumer" width="100%">

### [CoreLink](https://github.com/weeserious/t24) · [live](https://t24.elkardev.co.ke)

A payment hub that sits between a bank's channels and its core banking
system. It handles ISO 8583 card messages over TCP (over 13,000 a second in
load tests) and ISO 20022 transfers, with its own double-entry ledger.

`Java 17` `Spring Boot` `PostgreSQL` `JMS / Artemis` `Flyway`

### [Lookout](https://github.com/weeserious/lookout) · [live](https://lookout.elkardev.co.ke)

A status page. It checks each service every 30 seconds, tracks uptime against
a target, and sends a Telegram alert when something goes down or comes back.

`Go` `SQLite` `Prometheus` `Telegram`

<img src="assets/lookout.webp" alt="Lookout status page" width="70%">

### [Savannah Clinic](https://github.com/weeserious/savannah-clinic) · [live](https://clinic.elkardev.co.ke)

A Django app on AWS, set up with Terraform. Each push runs the tests (over 95%
coverage), a security scan, and then deploys. It has nightly encrypted
backups that I've tested restoring, plus monitoring and alerts.

`Django` `Terraform` `AWS` `GitHub Actions` `Prometheus`

## How I work

- I test against real Postgres and real Kafka, not mocks.
- I load test, then stop services in the middle of the test to see what breaks.
- I let the database enforce the rules where it can.
- I don't keep cloud keys in CI.
- Alerts should only go off when someone needs to act.

## Contact

karanjaelvis429@gmail.com · [elkardev.co.ke](https://portfolio.elkardev.co.ke)
