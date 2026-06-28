# Runbook — Renewal-notification pipeline

Owner: Revenue Engineering · Pager: #platform-oncall

## What it does
Schedules renewal reminders at T-60/T-30/T-14/T-7 days and emits `renewal.at_risk` webhooks when an account crosses the churn-risk threshold.

## Common alerts
- **Pipeline stalled** — scheduler lease not renewed. Check the `renewals` leader election in the pod logs; restart the leader pod.
- **Duplicate reminders** — idempotency key collision after a redeploy. Confirm `notification_sent` rows before manual replay.

## Escalation
If a Tier-0 enterprise renewal is within 14 days and reminders have not sent, page the Revenue Engineering lead directly — do not wait for the next on-call rotation.
