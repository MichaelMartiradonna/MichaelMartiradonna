# Michael Martiradonna

**Implementation Engineer: Data Migration and Customer Onboarding**

Trainer turned implementation engineer. Nearly twenty years coaching people one on one, thirteen of them as a certified trainer, getting clients from messy starting points to their goals step by step; now I do the same with customer data. I built Cutover to move messy data into new systems, flagging every problem so nothing gets missed.

## Projects

### Data Migration & Integrations
- **[Cutover](https://github.com/MichaelMartiradonna/cutover)** — fail-closed data migration toolkit (`84` tests, CI green). Validate, map, reconcile, verified S3 upload, runbook, [HTML readiness scorecard](https://github.com/MichaelMartiradonna/cutover#proof), [local-LLM rule drafter with hash-bound human approval](https://github.com/MichaelMartiradonna/cutover/tree/main/ai), [Pyodide browser demo](https://github.com/MichaelMartiradonna/cutover/tree/main/demo), [SQL parity checks](https://github.com/MichaelMartiradonna/cutover/tree/main/sql) (`12/12`), [AWS EC2/IAM runbook](https://github.com/MichaelMartiradonna/cutover/blob/main/deploy/aws.md), and [Salesforce](https://github.com/MichaelMartiradonna/cutover/tree/main/destinations/salesforce) + [HubSpot API](https://github.com/MichaelMartiradonna/cutover/tree/main/destinations/hubspot) destinations (`200` records each, idempotent re-run `0` duplicates).
- **[Intake Webhook & Onboarding Pipeline](https://github.com/MichaelMartiradonna/intake-webhook)** — self-hosted Docker `n8n` intake validation with CSV formula-injection protection (`12` Newman requests, `24` assertions) plus a Zero-to-Live onboarding pipeline connecting browser intake → `n8n` → Cutover → HubSpot or Zendesk/JSON fallback tickets (Docker E2E CI green).
- **[HookGuard](https://github.com/MichaelMartiradonna/hookguard)** — reliable FastAPI + SQLite webhook receiver with HMAC-SHA256 signatures, replay protection, idempotency keys, exponential-backoff retries, crash-safe leases, and dead-letter replay (`43` tests, CI green).

### Data Quality, ML & QA
- **[Data-Quality Monitor](https://github.com/MichaelMartiradonna/data-quality-monitor)** — DuckDB SQL checks for schema drift, volume, null rate, and PSI distribution shift; caught `8/8` planted faults with `0` false alarms (`89` checks, `14` tests). [Live HTML health report](https://michaelmartiradonna.github.io/data-quality-monitor/)
- **[Ames Home-Price Lab](https://github.com/MichaelMartiradonna/ames-housing-mlops)** — end-to-end ML service (`MAE $17,765` on `586` held-out homes, `72%` below baseline, `86` tests, Docker & CI). [Tableau dashboard](https://public.tableau.com/app/profile/michael.martiradonna/viz/AmesHomeSalesandModelError/AmesHomeSalesModelError) · [Live demo (wakes in ~30 s)](https://ames-home-price-lab.streamlit.app/) · [Video, 5:45](https://youtu.be/1mW6WnJn5k4)
- **[Gym Swap](https://github.com/MichaelMartiradonna/gym-swap-demo)** — rules-driven exercise substitution app (`133` exercises, `270` reviewed comparisons, `362` source tests, Build `2.8.2`). Fixed all `7` Jira-filed bugs (`GS-1`–`GS-7`) with a `26`-check Playwright regression suite on desktop and phone in CI plus a Zendesk support workflow. [Live demo](https://gymswap.seeform.ai)

### Cloud & Kubernetes
- **[Kubernetes Intake Service](https://github.com/MichaelMartiradonna/k8s-intake-service)** — hardened non-root, read-only-rootfs API on Kubernetes with probes, Calico `default-deny-all` NetworkPolicy, `3s` pod-kill self-healing, and CPU HPA (`2 -> 4` pods at `344%/50%` CPU), verified end to end in `$0` GitHub Actions `kind` CI (`12` tests).
- **[AWS Cloud Guardrail](https://github.com/MichaelMartiradonna/aws-cloud-guardrail)** — Terraform IaC for CloudTrail → EventBridge → Lambda → Bedrock fallback → SNS port-22/3389 misconfiguration alerts (`23.4s` live delivery) plus a read-only FinOps zombie EBS/EIP scanner (`8` tests + `terraform validate` CI green).

**Tools shown in these repos:** Python · SQL (PostgreSQL, MySQL, SQLite, DuckDB) · FastAPI · JavaScript · YAML · AWS (S3, EC2, IAM, CloudTrail, EventBridge, Lambda, SNS) · Terraform · Kubernetes · Docker · GitHub Actions · n8n · Postman/Newman · Playwright · Tableau · Jira · Zendesk · Salesforce admin basics · HubSpot API · Ollama (local LLM)

Portfolio: [michaelmartiradonna.dev](https://michaelmartiradonna.dev) · [LinkedIn](https://www.linkedin.com/in/michaelmartiradonna/) · mjmartiradonna@gmail.com · Schererville, IN (Chicago area) · remote
