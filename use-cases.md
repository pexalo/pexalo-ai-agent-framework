# Pexalo AI Agent Framework: use cases

These are design patterns, not promises of results. A real implementation requires local discovery, controls, testing, and measurement.

## Lead qualification agent

**Situation:** Inbound enquiries arrive across forms and email with inconsistent detail.

**Documented workflow:** Classify the enquiry, retrieve qualification criteria, calculate a structured score, draft the next action, and require approval where appropriate.

**Expected value:** Faster triage and more consistent follow-up.

**Controls to consider:** Do not make sensitive inferences; log scoring inputs and allow human override.

## Support triage agent

**Situation:** A team spends time reading, categorising, and routing repetitive requests.

**Documented workflow:** Identify intent, retrieve approved support information, propose a response or route, and escalate uncertain or high-risk cases.

**Expected value:** Shorter queues without removing accountable human ownership.

**Controls to consider:** Use confidence thresholds, restricted tools, and clear escalation rules.

## Reporting agent

**Situation:** Operational data is scattered across systems and manually assembled each week.

**Documented workflow:** Retrieve authorised data, validate freshness, calculate defined metrics, produce a cited summary, and flag missing data.

**Expected value:** More consistent reporting and earlier visibility of exceptions.

**Controls to consider:** Keep source lineage, deterministic calculations, and human review for material decisions.

## Document intake agent

**Situation:** Staff manually extract standard fields from varied documents.

**Documented workflow:** Classify the document, extract required fields, validate against rules, request missing information, and write only approved fields to the destination.

**Expected value:** Less rekeying and clearer exception handling.

**Controls to consider:** Scan uploads, limit retention, mask sensitive data, and route low-confidence fields for review.

## Content operations agent

**Situation:** Marketing work requires repeated research, drafting, review, and publishing steps.

**Documented workflow:** Create a brief from approved sources, draft within brand rules, run factual and policy checks, request approval, and pass final content to publishing tools.

**Expected value:** A repeatable production workflow with traceable sources.

**Controls to consider:** Require source attribution, rights checks, brand review, and publishing approval.

## Use-case qualification checklist

1. Name the workflow owner and the current problem.
2. Measure current volume, time, cost, errors, and exceptions.
3. Identify systems, data, permissions, and policy constraints.
4. Choose the lowest-complexity design that can deliver the outcome.
5. Define approvals, fallbacks, incident ownership, and stop criteria.
6. Pilot on representative cases and compare with the baseline.
7. Expand only after quality, safety, reliability, and value are demonstrated.
