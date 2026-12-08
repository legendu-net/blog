---
title: Job Scheduling and Management Using Apache Airflow
created: '2018-10-10T09:32:40-07:00'
date: '2026-12-06T02:04:00-08:00'
authors:
  - bendu
label: job-scheduling-and-management-using-apache-airflow
license: CC-BY-4.0
tags:
  - programming
  - Apache
  - Airflow
  - workflow
  - scheduler
  - scheduling
  - orchestration
---

**Things on this page are fragmentary and immature notes/thoughts of the author. Please read with your own judgement!**

## 2026 Update: Apache Airflow 3.x and Modern Alternatives

### Verdict: Is Apache Airflow Still the Best Choice?

- **For enterprise/team batch data engineering:** Yes, **Airflow 3.x** (starting with 3.0 in April 2025 and 3.1+ in September 2025) remains the industry standard. Airflow 3 modernized its architecture with a decoupled **Task Execution API & Task SDK** (workers no longer connect directly to the metadata database), a new **React SPA UI**, **DAG versioning**, **Data Assets / Asset Watchers** for event-driven pipelines, and native **Human-in-the-Loop** tasks (added in 3.1).
- **For personal/solo automation (data collection, backups, homelab scripts):** No — Airflow is overkill. Its multi-container Docker Compose stack requires **4 GB RAM minimum (8 GB recommended)** across API server, scheduler, triggerer, worker, Postgres, and broker containers, and imposes heavy DAG boilerplate for jobs that fit in a 20-line Python script or a `systemd` timer.

### 2026 Workflow Orchestrator & Automation Comparison

*(GitHub stars, development status, languages, and licenses verified via the GitHub API on `2026-11-25`.)*

```{list-table} 2026 Workflow Orchestrator & Automation Comparison
---
header-rows: 1
name: workflow-orchestrator-comparison-table
widths: 12 7 15 12 13 13 12 6 5 5
---
* - Orchestrator / Tool
  - Status
  - Primary Sweet Spot
  - Authoring Model
  - Self-Hosted Docker Footprint
  - Managed Cloud / Free Tier
  - Personal Fit (Data & Backups)
  - Language
  - License
  - Popularity (Stars)
* - [Windmill](https://github.com/windmill-labs/windmill)
  - Active
  - Lightweight scripts, internal UIs, webhooks, cron jobs
  - Python, TS, Go, Bash, SQL
  - ~1 – 2 GB RAM (trimmed: server + 1 worker + Postgres)
  - Developer free tier
  - Best all-in-one Docker UI for personal scripts & data collection
  - Rust
  - AGPL-3.0[^lic-wm]
  - ~18.7k ★
* - [Prefect](https://github.com/PrefectHQ/prefect)
  - Active
  - Dynamic Python workflows & observability
  - Python (`@flow` / `@task`)
  - ~1.5 GB RAM (server + Postgres)
  - Generous free developer tier (Prefect Cloud)
  - Great for pure Python + zero self-hosted server via Cloud
  - Python
  - Apache-2.0
  - ~24.2k ★
* - [Kestra](https://github.com/kestra-io/kestra)
  - Active
  - Event-driven ETL, polyglot CLI/API orchestration
  - Declarative YAML + inline scripts
  - ~1.5 – 2 GB RAM (JVM + Postgres)
  - Cloud trial / developer tier
  - Good for YAML pipelines & rich plugin triggers
  - Java
  - Apache-2.0
  - ~30.4k ★
* - [n8n](https://github.com/n8n-io/n8n)
  - Active
  - Visual SaaS/API/webhook & AI agent glue
  - Visual node graph (+ JS/Python nodes)
  - ~512 MB – 1 GB RAM
  - Paid Cloud (self-host free for personal use)
  - Best for API/webhook glue; weaker for heavy Python/DB ETL
  - TypeScript
  - Sustainable Use License[^lic-n8n]
  - ~212.1k ★
* - [Dagster](https://github.com/dagster-io/dagster)
  - Active
  - Asset-centric data pipelines & lineage
  - Python (Software-Defined Assets)
  - ~2 – 3+ GB RAM (webserver + daemon + Postgres)
  - Limited free tier (Dagster+)
  - Overkill for simple scripts; best for modeling data tables
  - Python
  - Apache-2.0
  - ~16.5k ★
* - [Temporal](https://github.com/temporalio/temporal)
  - Active
  - Durable microservice execution & long-running sagas
  - Code-first SDKs (Go, Python, TS, Java)
  - ~1.5 – 2+ GB RAM
  - Temporal Cloud (pay-as-you-go / credits)
  - Overkill for personal cron/backups; built for distributed apps
  - Go
  - MIT
  - ~24.6k ★
* - [Apache Airflow](https://github.com/apache/airflow)
  - Active
  - Enterprise batch ETL, MLOps, large data teams
  - Python DAGs (Airflow 3 Task SDK)
  - 4 GB min / 8 GB rec. (multi-container)
  - Managed via Astronomer, AWS MWAA, Cloud Composer (no free tier)
  - Heavyweight for solo use; high ops overhead for personal jobs
  - Python
  - Apache-2.0
  - ~47.7k ★
* - [restic](https://github.com/restic/restic) / [borgmatic](https://github.com/borgmatic-collective/borgmatic)
  - Active
  - Encrypted, deduplicated filesystem & DB backups
  - CLI / YAML config + `systemd` timer or `cron`
  - Native host binary (recommended) or light container
  - Works with Backblaze B2, S3, BorgBase, etc.
  - Best-in-class for backups (do not reinvent in an orchestrator)
  - Go / Python
  - BSD-2-Clause / GPL-3.0
  - ~37.5k ★ / ~2.4k ★
```

### Choosing a Stack for Personal Automation

1. **Database for collecting data:**
   - **Single-node personal analytics / time-series / scraping:** Use **DuckDB** (analytical queries, Parquet/CSV ingestion, zero-server single file) or **SQLite** (lightweight transactional/state storage with WAL mode for concurrent reads).
   - **Multi-service / concurrent writes / remote access:** Use **PostgreSQL** (optionally with `TimescaleDB` or `pgvector`).
1. **Self-hosted vs. managed cloud free tiers:**
   - **Self-host (Docker Compose or `systemd`)** when you already run an always-on Linux host/homelab/VPS, want zero execution-minute limits, and prefer keeping personal data and credentials local.
   - **Managed Cloud Free Tier** (such as **Prefect Cloud** or **Windmill Cloud**) when you do not want to maintain a server or Postgres instance and your jobs mostly call public APIs or cloud storage.
1. **Docker Compose vs. native `systemd` timers:**
   - **Use Docker Compose** for orchestrators, web UIs, and databases (Windmill, Prefect, Kestra, n8n, Postgres) to isolate dependencies and simplify upgrades.
   - **Use native host binaries + `systemd` timers** (see [](#manage-systemd-services-and-units)) for host-level backups (`restic` / `borgmatic`): running backups natively avoids bind-mount permission headaches, root-ownership quirks, and container-restart gaps.
1. **Recommended stacks:**
   - **Backups:** `restic` or `borgmatic` scheduled via a `systemd` timer to a local NAS, Backblaze B2, or S3.
   - **Minimalist / zero-ops data collection:** Standalone `uv` Python scripts (PEP 723 inline metadata) writing to DuckDB or SQLite, scheduled with `systemd` timers.
   - **Self-hosted UI / dashboard:** **Windmill** via Docker Compose (~1–2 GB RAM for a trimmed server + 1 worker + Postgres setup) for cron scheduling, secrets, logs, retries, and auto-generated UIs across Python, Bash, and SQL.
   - **Pure-Python cloud:** **Prefect** with Prefect Cloud's free tier (`@flow` / `@task` decorators) without self-hosting the Prefect server/DB (flows still execute via a local `flow.serve()` process or worker).

______________________________________________________________________

## Installation (MySQL, Legacy 2018 Notes)

> **Note:** The commands below target Airflow 1.x; in Airflow 3.x, `airflow initdb`, `airflow webserver`, and `pip install apache-airflow[mysql]` are replaced by `airflow db migrate`, `airflow api-server`, and constraints-file installs.

1. Install Apache AirFlow.

   ```bash
   sudo apt install \
       python3-dev python3-pip \
       mysql-server libmysqlclient-dev
   sudo AIRFLOW_GPL_UNIDECODE=yes pip3 install apache-airflow[mysql]
   ```

1. Add the following content into your `my.cnf` (e.g., `/etc/mysql/my.cnf`) file.

   ```ini
   [mysqld]
   explicit_defaults_for_timestamp=1
   ```

Below is an example of `my.cnf`.

```ini
#
# The MySQL database server configuration file.
#
# You can copy this to one of:
# - "/etc/mysql/my.cnf" to set global options,
# - "~/.my.cnf" to set user-specific options.
#
# One can use all long options that the program supports.
# Run program with --help to get a list of available options and with
# --print-defaults to see which it would actually understand and use.
#
# For explanations see
# http://dev.mysql.com/doc/mysql/en/server-system-variables.html

#
# * IMPORTANT: Additional settings that can override those from this file!
# The files must end with '.cnf', otherwise they'll be ignored.
#

!includedir /etc/mysql/conf.d/
!includedir /etc/mysql/mysql.conf.d/

[mysqld]
explicit_defaults_for_timestamp=1
```

3. Initial database.

   ```bash
   airflow initdb
   ```

1. Start the web server.

   ```bash
   airflow webserver -D -p 8080
   ```

1. Start a scheduler.

   ```bash
   airflow scheduler -D
   ```

## Tips and Traps

1. Just place your Python script which defines a DAG into the directory `AIRFLOW_HOME/dags/`
   and AirFlow will pick it up automatically.

1. Avoid defining tasks using the BashOperator.
   Some bash commands (e.g., `rsync`) might return the error code 0
   even if it essentially succeeds.
   It is quite challenge to handle exceptions/error code of shell command
   to ignore non-critical errors.

## Delete DAGs

https://gist.github.com/villasv/8bb1492beb46162c28dbc242d4887533

## References

https://airflow.apache.org/start.html

https://airflow.apache.org/installation.html

https://airflow.apache.org/tutorial.html

https://airflow.apache.org/cli.html

[Airflow Lesser Known Tips Tricks and Best Practises](https://medium.com/datareply/airflow-lesser-known-tips-tricks-and-best-practises-cf4d4a90f8f)

[We Are All Using AirFlow Wrong and How to Fix It](https://medium.com/bluecore-engineering/were-all-using-airflow-wrong-and-how-to-fix-it-a56f14cb0753)

[AirFlow Why Is Nothing Working](https://medium.com/bluecore-engineering/airflow-why-is-nothing-working-f705eb6b7b04)

[Yet Another Scalable Apache AirFlow with Docker Example Setup](https://medium.com/@tomaszdudek/yet-another-scalable-apache-airflow-with-docker-example-setup-84775af5c451)

https://kubernetes.io/blog/2018/06/28/airflow-on-kubernetes-part-1-a-different-kind-of-operator/

https://towardsdatascience.com/kubernetesexecutor-for-airflow-e2155e0f909c

https://bostata.com/built-to-scale-running-highly-concurrent-etl-with-apache-airflow/

- [Apache Airflow 3 Documentation](https://airflow.apache.org/docs/apache-airflow/stable/)
- [Windmill Documentation](https://www.windmill.dev/docs/intro)
- [Prefect Documentation](https://docs.prefect.io/)
- [Kestra Documentation](https://kestra.io/docs)
- [restic Documentation](https://restic.readthedocs.io/)
- [borgmatic Documentation](https://torsion.org/borgmatic/)

[^lic-wm]: Windmill's core is AGPL-3.0 (enterprise SSO/audit features are commercial).

[^lic-n8n]: n8n uses the source-available Sustainable Use License (free for personal/internal use; cannot be resold as a hosted service).
