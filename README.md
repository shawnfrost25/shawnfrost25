<div align="center">

# Shawn Frost

**Backend engineering, distributed systems, security-minded infrastructure, and the occasional late-night debugging session.**

Go · Rust · Python · PostgreSQL · Redis · AWS · Terraform · Distributed systems

<br />

<blockquote>
“The feelings that hurt most, the emotions that sting most, are those that are absurd;
the longing for impossible things, precisely because they are impossible; nostalgia for
what never was; the desire for what could have been; regret over not being someone else;
dissatisfaction with the world's existence. All these half-tones of the soul's
consciousness create in us a painful landscape.”
<br /><br />
— <b>Fernando Pessoa</b>, <i>The Book of Disquiet</i>
</blockquote>

</div>

---

## About

I'm a backend and systems-focused developer who works primarily with **Go**, with experience
building distributed services in Rust and Python. I care about the behavior of a system under
concurrency, failure, retry, load, and continuous deployment—not only whether it passes the
happy-path demo.

My projects span developer-data ETL, real-time multi-source ingestion, scam-risk interception,
cloud infrastructure, and operational tooling. I enjoy turning complex architectures into
clear mental models, choosing simple designs that remain understandable, and using tests,
instrumentation, containerized dependencies, and CI to verify meaningful behavior.

I am still learning constantly, but I have grown comfortable crossing the boundary between
application code and infrastructure: database schemas, async jobs, message delivery,
gRPC boundaries, AWS services, Terraform modules, container workflows, and production-style
failure handling.

## Comfort zone 1 (I Want To Love You Till Your Dying Day / KimiShinu)

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <img src="./assets/kimishinu-1.gif" width="100%" alt="Comfort zone 1, left" />
    </td>
    <td width="50%" align="center">
      <img src="./assets/kimishinu-2.gif" width="100%" alt="Comfort zone 1, right" />
    </td>
  </tr>
</table>

## What I Know

- **Go backend engineering:** HTTP APIs, `chi`, middleware, authentication, OAuth2,
  background workers, request lifecycles, concurrency, cancellation, error handling,
  graceful shutdown, and service entrypoints
- **Distributed services:** gRPC and Protocol Buffers, Go/Rust/Python service boundaries,
  asynchronous workflows, River jobs, Kafka delivery, retry policies, idempotency,
  deduplication, and caller-owned resource cleanup
- **Data systems:** PostgreSQL, `pgx/pgxpool`, Squirrel, `sqlc`, Atlas migrations,
  relational modeling, constraints, indexes, transactions, Redis caching and sessions,
  and stateful ETL normalization
- **Ingestion and ETL:** multi-source polling, GitHub OAuth and webhooks, normalization,
  event processing, profile/telemetry collection, PDF text extraction, and structured
  context generation for AI pipelines
- **Python application work:** API and analysis services, async retry decorators,
  case/query transformation, service integration, and backend support code
- **Rust systems work:** gRPC sidecars, `tonic` and `prost`, PDF processing, typed service
  contracts, and splitting heavier workloads from Go application services
- **Security-minded backend work:** sessions, token handling, OAuth2 flows, webhook
  verification, input validation, account lifecycle work, interception layers, and
  suspicious/error response modeling
- **Cloud and infrastructure:** AWS VPCs and networking, ECS, RDS, ElastiCache, MSK,
  Terraform/OpenTofu modules, HCL, provider configuration, state and environment layout,
  Docker and Docker Compose
- **Testing and reliability:** unit and integration tests, Testcontainers for PostgreSQL,
  Redis and Kafka, race detection, handler and middleware testing, failure-oriented cases,
  CI-based validation, and containerized local environments
- **Observability:** structured logging, zerolog, OpenTelemetry Collector, Grafana Alloy,
  Loki, Tempo, Grafana dashboards, contextual errors, and distributed tracing
- **Delivery and operations:** GitHub Actions, per-service builds, ECS deployment artifacts,
  Jenkins and GitLab CI/CD workflows, filesystem/image scanning with Trivy, Makefiles,
  reproducible setup, and staged infrastructure
- **Engineering habits:** schema evolution, explicit contracts, clean service boundaries,
  readable APIs, measurable tests, low-surprise failures, and debugging systems under
  concurrency, load, and partial availability

I don't measure engineering by the number of tools I can list. I care about understanding
why a system behaves the way it does, choosing the simplest design that holds up under
pressure, and writing tests that catch meaningful regressions instead of inflating a
coverage percentage.

## Current Project

**Thinking:** my next project will revisit the idea of simplifying AWS for smaller, faster
workflows—especially the repetitive work of discovering and adding the IAM policies required
by a deployment. The `yashiro-miko` issue is also a temporary finish line: it pauses the
largest AWS setup concerns to protect focus while I strengthen weaker interview topics.

**Active:** **[Prolepsis](https://github.com/shawnfrost25/prolepsis)** is a developer-data ETL
and context engine that aggregates GitHub activity and other developer telemetry into
PostgreSQL for AI context. It combines a Go API, GitHub OAuth and webhooks, Redis sessions,
River jobs, Atlas and sqlc, and a Rust PDF-processing gRPC sidecar.

**Under development:** **[kimishinu-onigiri-bridge](https://github.com/shawnfrost25/kimishinu-onigiri-bridge)**
is a fan-made, non-commercial, high-concurrency news and update bridge for KimiShinu. It
collects, deduplicates, normalizes, and delivers updates from sources such as X, MangaDex,
YouTube, and relevant storefronts.

**Done:** **[yashiro-miko](https://github.com/cruddy-inc/yashiro-miko)** is complete for the
current development scope. It is a real-time payment-intent risk project with Go interception
and risk-floor services, Python analysis, AWS Terraform infrastructure, Kafka, PostgreSQL,
Redis, OpenTelemetry, Grafana, ECS deployment, CI/CD, and containerized testing. The work
finished with its interception layer and CI/CD upgrade; future upgrades are deliberately
separate from the next learning and interview-focus phase.

## Comfort zone 2 (Cosmic Princess Kaguya / CPK)

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <img src="./assets/cpk-1.gif" width="100%" alt="Comfort zone 2, left" />
    </td>
    <td width="50%" align="center">
      <img src="./assets/cpk-2.gif" width="100%" alt="Comfort zone 2, right" />
    </td>
  </tr>
</table>

> Comfort-zone GIFs were made by me (inspired by <a href="https://giphy.com/channel/kattayan_46/">kattayan_46</a>).
>
> The finale GIF is from <a href="https://giphy.com/kilianimes">kilianimes on GIPHY</a>.

## What I'm Learning Next

Sharper interview fundamentals, deeper Go runtime and concurrency knowledge, more reliable
test design, and practical distributed-systems decisions shaped by real failures. My next
project idea is to reduce the friction around AWS configuration—starting with a more
comfortable workflow for IAM policies—without pretending that infrastructure security can
be simplified by hiding the underlying requirements.

---

<div align="center">

## She's so me

<img src="./assets/so-me.gif" width="360" alt="She looks so me" />

</div>
