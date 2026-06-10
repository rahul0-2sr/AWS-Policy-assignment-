# IAM Access Automation Platform

> Assign the right AWS permissions to the right people, automatically — and never more than they need.

A platform that takes an employee's **role** and **environment** and provisions exactly the AWS IAM permissions required for that role, following the principle of least privilege. No hand-written JSON, no over-provisioned accounts, no permissions left behind when someone changes teams or leaves.

---

## The problem

In most companies, AWS permissions are a mess. People accumulate access they no longer need, policies are copied and pasted with extra permissions "just in case," and nobody can confidently answer *"who can access what, and why?"* This is a security risk and a compliance nightmare.

Manually maintaining least-privilege IAM across dozens or hundreds of employees, multiple environments (dev/staging/prod), and changing teams is effectively impossible by hand.

## The solution

Define a role once. The platform handles the rest:

- **Role-to-policy mapping** — say *"Backend Engineer, dev"* and get a minimal, correct IAM policy.
- **Environment-aware** — the same role gets read-write in dev but read-only in prod, automatically.
- **Drift detection** — if someone edits a policy manually in AWS, the platform notices and alerts.
- **Approval workflows** — high-risk grants (production DB, billing) require manager sign-off.
- **Immutable audit trail** — every change is recorded in tamper-proof (WORM) storage for SOC 2.
- **Usage-based recommendations** — analyzes real CloudTrail activity to suggest removing unused permissions.

---

## How it works

```
HR system / Admin  ──►  Policy engine  ──►  Policy store  ──►  AWS provisioner  ──►  AWS IAM
   (role, team)         (role × context      (templates,        (boto3: attach,
                         → permissions)       versioned)          revoke)

                              ▲                                        │
                              │                                        ▼
                         Drift detector  ◄──────────────────────  CloudTrail
                         (alerts on manual changes)              (logs every change)
```

The **policy engine** is deliberately cloud-agnostic — it produces an abstract permission set, and a per-cloud **provisioner** translates it into real API calls. This is why adding GCP or Azure later means adding a provisioner, not rewriting the core.

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Vite, Tailwind CSS, React Query |
| API | FastAPI, Pydantic, JWT / OAuth2 |
| Core logic | Python policy engine, boto3 provisioner |
| Async work | Celery + Redis |
| Data | PostgreSQL (row-level security), Redis, S3 |
| Infra | Docker, Kubernetes (EKS), Terraform |
| CI/CD | GitHub Actions, ECR, ArgoCD |
| Observability | Prometheus, Grafana, OpenTelemetry |
| Security | AWS KMS, Secrets Manager, WAF, mTLS, IRSA |

---

## Architecture & security highlights

- **Four-layer network perimeter** — WAF → API Gateway → private VPC subnets → per-resource security groups.
- **Encryption everywhere** — AES-256 at rest (KMS), TLS 1.3 in transit, mTLS between services.
- **Zero-trust internals** — pods get short-lived credentials via IRSA; default-deny network policies.
- **Multi-tenancy** — Postgres row-level security plus one AWS account per tenant for complete isolation.
- **Tamper-evident audit** — CloudTrail + application events shipped to WORM-locked S3.

---

## Roadmap

The project is built in four phases, each with a detailed build guide (see `/docs`).

| Phase | Focus | Duration | Outcome |
|-------|-------|----------|---------|
| **1 — MVP & Local Build** | Policy engine, provisioner, local stack | Months 1–3 | Working demo: role in, least-privilege policy out, applied to a sandbox account |
| **2 — Harden & Beta** | Drift detection, approvals, audit trail, perimeter, CI | Months 4–6 | Secure, observable, tested by 3–5 beta users |
| **3 — Public Launch** | Multi-tenancy, SSO, EKS, billing, SOC 2 | Months 7–9 | A real SaaS product with paying customers |
| **4 — Scale & Differentiate** | ML recommendations, anomaly detection, multi-cloud | Month 10+ | A defensible, scalable business |

---

## Getting started

> Full step-by-step instructions, with every terminal command, live in the phase guides under `/docs`. Start with **Phase 1 — MVP & Local Build**.

```bash
# Clone
git clone git@github.com:yourname/iam-platform.git
cd iam-platform

# Bring up the full local stack (database, backend, frontend, redis)
docker compose up

# Frontend:  http://localhost:5173
# API docs:  http://localhost:8000/docs
```

You'll need: Docker, the AWS CLI configured with a **sandbox** account profile, Python 3.12 (via pyenv), and Node 20 (via nvm). Phase 1 of the guide walks through installing all of these.

---

## Repository structure

```
iam-platform/
├─ backend/          FastAPI app — engine, aws provisioner, models, auth
│  └─ tests/         pytest + moto (mocked AWS, never touches real account)
├─ frontend/         React admin console (Vite)
├─ infra/            Terraform — VPC, EKS, RDS, S3 (Phase 3+)
├─ docs/             Phase build guides, decision log, diagrams
├─ docker-compose.yml
└─ README.md
```

---

## Documentation

- **Phase 1 — MVP & Local Build** — environment setup, policy engine, boto3, moto, Docker Compose
- **Phase 2 — Harden & Beta** — Celery, drift detection, approvals, audit trail, perimeter, CI, beta program
- **Phase 3 — Public Launch** — multi-tenancy, SSO, Kubernetes, billing, docs site, SOC 2, go-to-market
- **Phase 4 — Scale & Differentiate** — ML recommendations, anomaly detection, multi-cloud, SDK, hiring, fundraising

Each guide includes a glossary, troubleshooting, a cost tracker, a decision log, and a SOC 2-mapped security checklist.

---

## Security & compliance

This platform controls AWS permissions, so security is the foundation, not an afterthought. The design maps directly to SOC 2 Trust Services Criteria (Security, Availability, Confidentiality, Processing Integrity, Privacy). Every phase guide includes a security checklist annotated with the relevant control IDs.

**Responsible use:** always develop against a dedicated sandbox AWS account, never your primary account. Set a billing alarm before you begin.

---

## Status

🚧 In development — Phase 1.

## License

Proprietary — all rights reserved. (Update this line to your chosen license, e.g. MIT, before open-sourcing.)
