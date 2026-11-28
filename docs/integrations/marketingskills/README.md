# MarketingSkills interoperability — CRM Ops AI Skills

Upstream: https://github.com/coreyhaines31/marketingskills (MIT; preserve attribution and upstream licence when copying files).

This repository's evidence-first CRM skills remain primary for Adobe Campaign Classic v7/v8, Stensul, campaign QA, deliverability, workflow troubleshooting, reporting, capacity, and postmortems. Upstream marketing skills are optional supplementary playbooks, not replacements.

## Approved candidate mappings
- email-sequence → lifecycle journey ideation only; adapt to ACC operational controls.
- churn-prevention → retention hypothesis and test design.
- customer-research → VOC synthesis using sanitized evidence.
- analytics-tracking → measurement specification and event taxonomy.
- ab-test-setup → experiment design and statistical guardrails.
- revops → lifecycle handoff and lead governance.
- content-strategy / copywriting → draft content only, subject to brand and legal review.

## Mandatory controls
Preserve FACT / HYPOTHESIS / ASSUMPTION / UNKNOWN labels. Never invent campaign IDs, counts, owners, dates, approvals, or results. Never place customer PII, credentials, production exports, or employer/client confidential material in prompts or examples. Use synthetic data.

No skill may send, schedule, launch, modify audiences, write to CRM, alter consent, or change production workflows. Existing QA, approval, and audit controls remain mandatory. Fail closed when evidence or policy is missing.

## Import process
Pin an upstream commit; inspect SKILL.md, scripts, references, assets, and licence; copy only approved skills into a separate `.agents/skills/upstream-marketingskills/` namespace; add tests and provenance; review updates by diff. Do not overwrite this repository's ten existing skills.
