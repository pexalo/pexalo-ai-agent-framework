# Pexalo AI Agent Framework: frequently asked questions

These answers describe public concepts and documentation boundaries. Confirm current product capabilities and deployment commitments directly with Pexalo.

## Agent design

### What is the Pexalo AI Agent Framework?

It is a documented approach for turning a defined workflow into a bounded AI specialist with instructions, approved knowledge, tools, controls, evaluation, and monitoring. This repository is public documentation, not the production runtime.

### How is a specialist agent different from a general assistant?

A specialist has a narrow role, clear success criteria, limited knowledge and tools, and known escalation paths. That boundary makes evaluation and accountability more practical.

### Do all workflows need an AI agent?

No. Stable, rule-based processes are often better served by ordinary automation. Agent reasoning is useful when the workflow contains variable language, context, or exceptions.

### How is an agent role defined?

Start with the business outcome, owner, trigger, inputs, allowed decisions, tools, output format, prohibited actions, and escalation conditions.

### Can one agent perform several jobs?

It can, but broad roles are harder to test and govern. Split roles when responsibilities, data access, evaluation criteria, or owners differ materially.

### What is model routing?

Model routing chooses an appropriate model for each task based on capability, risk, latency, data requirements, and cost instead of assuming one model fits every step.

## Knowledge and tools

### Can an agent use company knowledge?

Yes, through approved retrieval or system connections. Sources should have owners, access controls, freshness rules, and citations where decisions depend on them.

### Can agents update a CRM or send email?

Yes when the tool is explicitly connected and authorised. High-impact writes should use validation, narrow permissions, previews, approval, idempotency, and audit logs.

### What is the difference between memory and a knowledge base?

Memory preserves task or interaction context. A knowledge base is a governed source of organisational information retrieved when needed. They should have separate access and retention rules.

### How are tool errors handled?

The runtime should detect timeouts and invalid responses, retry only safe operations, avoid duplicate writes, record the failure, and escalate when recovery is uncertain.

## Safety and reliability

### Can an agent hallucinate?

Yes. Models can produce unsupported statements or incorrect tool arguments. Grounding, structured outputs, validation, evaluations, and human review reduce—but do not eliminate—this risk.

### How is prompt injection handled?

Treat external content as untrusted, separate instructions from data, allowlist tools and destinations, validate tool arguments, minimise privileges, and test adversarial inputs.

### When is human approval required?

Approval is appropriate for irreversible actions, material financial or legal impact, external publishing, sensitive communications, permission changes, and low-confidence cases.

### How is agent performance measured?

Use task-specific measures such as completion, accuracy, exception rate, human correction, latency, cost, policy compliance, and business outcome—not a single generic score.

### What happens when confidence is low?

The agent should ask for missing information, choose a safer action, or escalate with its evidence and uncertainty instead of guessing.

### Can agents be audited?

They should be designed to record inputs, retrieved sources, tool requests, approvals, outputs, errors, and relevant configuration versions, subject to privacy and retention rules.

## Implementation

### How does a Pexalo engagement begin?

Pexalo's public method begins with an operational audit before recommendations and build decisions. See [the Pexalo method](https://pexalo.com/method).

### How long does implementation take?

It depends on workflow clarity, integrations, data readiness, controls, testing, and change management. A bounded pilot should be estimated after discovery rather than promised from a generic template.

### Who owns the agent?

Ownership and operating responsibilities should be explicit in the engagement terms. Pexalo's public approach is described on its [About page](https://pexalo.com/about/) and [security page](https://pexalo.com/security).

### Can the framework work with existing software?

That is the intended pattern: connect to existing systems through controlled interfaces where practical. See [Pexalo integrations](https://pexalo.com/integrations).

### Is this repository open-source software?

No. It is public design documentation unless and until a software license and source release say otherwise.
