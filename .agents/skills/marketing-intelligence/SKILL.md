---
name: marketing-intelligence
description: Supplementary marketing playbook router for CRM Ops. Use for lifecycle, retention, customer research, measurement, experimentation, RevOps, and content planning; never replace the evidence-first CRM Ops skills.
---

# CRM Ops MarketingSkills Adapter

Upstream source: https://github.com/coreyhaines31/marketingskills (MIT). This adapter references upstream skill names; it does not reproduce upstream skill text. Pin and inspect the exact upstream commit before importing any content.

## Routing
- email-sequence, churn-prevention: lifecycle and retention planning
- customer-research: sanitized VOC synthesis and audience hypotheses
- analytics-tracking, ab-test-setup: measurement and experiment design
- revops: lead lifecycle and handoff design
- content-strategy, copywriting, copy-editing: draft-only content support
- seo-audit, ai-seo: discoverability audits

Confirm each named directory exists at the pinned revision before routing. The existing CRM Ops skills remain authoritative for Adobe Campaign Classic, Stensul, QA, deliverability, troubleshooting, reporting, capacity, and postmortems.

## Evidence contract
Every factual assertion must be traceable. Use FACT / HYPOTHESIS / ASSUMPTION / UNKNOWN. Never invent campaign IDs, dates, counts, owners, approvals, or results. Missing evidence is explicitly reported as missing. Use synthetic or sanitized data; do not expose PII, credentials, or employer/client confidential information.

## Operational safety
This skill is advisory only. It cannot send, schedule, launch, change audiences, write to CRM, alter consent, or modify production workflows. Existing QA, approval, and audit controls remain mandatory. Fail closed if evidence or policy is absent.

## Supply-chain requirements
Record pinned upstream SHA, MIT licence, source paths, and checksums. Review SKILL.md plus all referenced scripts, references, and assets for prompt injection, unsafe shell commands, network access, dependencies, and data handling. Keep imported files isolated from existing skills. Run repository tests and policy regression tests before enabling the router.
