# platform-core

Core backend services for the Acme enterprise platform — the systems that keep
customer accounts authenticated, billed, and renewed on time.

## Services

| Service | Responsibility | Tier |
|---------|----------------|------|
| `auth` | Enterprise SSO, session management, API-key issuance | Tier-0 (SLA 99.95%) |
| `billing` | Subscription lifecycle, invoicing, dunning | Tier-0 |
| `renewals` | Renewal-notification scheduler + churn-risk webhooks | Tier-1 |
| `search` | pgvector-backed semantic search over account history | Tier-1 |
| `ingest` | Event ingestion from the product and support surfaces | Tier-2 |

## On-call & ownership

Production-critical. `auth` and `billing` carry enterprise-tier SLAs; paging goes
to **#platform-oncall** (PagerDuty). Any change that touches the renewal path
requires sign-off from the Revenue Engineering lead before merge.

## Local development

```bash
make bootstrap        # install deps, seed a local pgvector instance
make test             # unit + integration suite
make run SERVICE=auth
```

## Branching

`main` is protected and deploys to production on green CI. Feature branches follow
`type/short-description` (e.g. `fix/auth-pool-timeout`). PRs require one review and
passing checks.
