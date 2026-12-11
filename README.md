<img src="assets/banner.svg" alt="Elvis Karanja, Backend & DevOps Engineer" width="100%">

I build backends that move money, and the platforms they run on. Most of my
work sits where software meets money and regulation: payments, ledgers,
KRA eTIMS, M-Pesa and payroll. I like owning a system end to end, from the
data model to the pipeline that ships it and the alerts that say it's healthy.

By day I'm a software developer at Ujuzi Craft / OneTouch. The projects below
are my own.

## Projects

### [Platform](https://github.com/weeserious/platform) &nbsp;·&nbsp; Kubernetes run with GitOps &nbsp;·&nbsp; [live](https://platform.elkardev.co.ke)

A k3s cluster on a single VPS behind Cloudflare that runs all my demos at
[elkardev.co.ke](https://portfolio.elkardev.co.ke). A push to main runs the
tests, pushes the image to GitHub's registry with the job's own short-lived
token, and commits the new tag; Argo CD rolls it out. Every app gets HTTPS,
metrics, logs, an uptime check and a nightly reset of its demo data. SSH is
key-only behind a firewall and fail2ban. The repo also has the Terraform for
an AWS version of the same setup.

`k3s` `Helm` `Argo CD` `Traefik` `cert-manager` `Prometheus` `Grafana` `Loki` `Cloudflare` `Terraform`

<img src="assets/platform.webp" alt="Platform architecture" width="100%">

### [Mkoba](https://github.com/weeserious/mkoba) &nbsp;·&nbsp; event-driven wallet in Go &nbsp;·&nbsp; [live](https://mkoba.elkardev.co.ke)

A double-entry ledger in Postgres with idempotency keys and locking that
can't deadlock. Every transfer goes to Kafka through a transactional outbox,
and a consumer builds the activity feed, skipping Kafka's repeat deliveries.
One OpenTelemetry trace follows a transfer through all three services.
3,000 concurrent transfers with the workers killed mid-run: 0 errors, books
balanced.

`Go` `PostgreSQL` `Kafka / Redpanda` `OpenTelemetry` `Jaeger` `Prometheus`

<img src="assets/mkoba-trace.webp" alt="One transfer traced across API, relay and consumer" width="100%">

### [CoreLink](https://github.com/weeserious/t24) &nbsp;·&nbsp; payment hub, ISO 8583 and ISO 20022 &nbsp;·&nbsp; [live](https://t24.elkardev.co.ke)

Sits between a bank's channels and its core banking system. A hand-written
ISO 8583 codec over raw TCP (13,000+ messages a second in load tests),
ISO 20022 pacs.008 transfers, a double-entry ledger, idempotency at every
entry point and a transactional outbox to the core.

`Java 17` `Spring Boot` `PostgreSQL` `JMS / Artemis` `Flyway` `ArchUnit`

### [Lookout](https://github.com/weeserious/lookout) &nbsp;·&nbsp; uptime, SLOs and error budgets &nbsp;·&nbsp; [live](https://lookout.elkardev.co.ke)

Checks every service every 30 seconds, measures it against an SLO, shows how
much error budget is left, and sends Telegram alerts when something goes down,
comes back, or burns its budget too fast.

`Go` `SQLite` `Prometheus` `Telegram`

<img src="assets/lookout.webp" alt="Lookout status page" width="70%">

### [Savannah Clinic](https://github.com/weeserious/savannah-clinic) &nbsp;·&nbsp; Django on AWS &nbsp;·&nbsp; [live](https://clinic.elkardev.co.ke)

Production setup built with Terraform. CI runs lint, 95%+ coverage, a smoke
test and a Trivy scan, then deploys through OIDC and SSM. Nightly encrypted
backups with a tested restore, and Prometheus, Alertmanager and Grafana alerting.

`Django` `Terraform` `AWS` `GitHub Actions` `Prometheus`

## How I work

- Test against the real thing: real Postgres, real Kafka, the race detector on.
- Prove it under load, then kill something mid-run and prove it again.
- Let the database enforce the rules: unique keys, check constraints, row locks.
- No long-lived cloud keys in CI. OIDC, short-lived roles, SSM instead of SSH.
- An alert should mean someone needs to act. Page on error budget burn, not on every blip.

## Contact

karanjaelvis429@gmail.com · [elkardev.co.ke](https://portfolio.elkardev.co.ke) · Nairobi, Kenya
