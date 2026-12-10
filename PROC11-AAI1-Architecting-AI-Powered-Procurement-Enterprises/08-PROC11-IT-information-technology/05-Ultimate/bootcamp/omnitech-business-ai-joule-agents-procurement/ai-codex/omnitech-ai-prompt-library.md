# OmniTech AI prompt library (PROC11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Joule Procurement Assistant (Draft)

Owner: AI Output Reviewer (OTS-A03). Answers buyer questions on orders, contracts and policy, citing the data used.

### PR-OTS-001 Explain

```
Role: you assist the AI Output Reviewer at OmniTech. Use case: Joule Procurement Assistant (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the AI Output Reviewer at OmniTech. Use case: Joule Procurement Assistant (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud contract review. Mark anything you are unsure of.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the AI Output Reviewer at OmniTech. Use case: Joule Procurement Assistant (AIU-OTS-01). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the AI Output Reviewer at OmniTech. Use case: Joule Procurement Assistant (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the AI Output Reviewer at OmniTech. Use case: Joule Procurement Assistant (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

## AIU-OTS-02 Sourcing Event Drafter Agent (Draft)

Owner: AI Agent Owner (OTS-A01). Drafts a sourcing event from a request with lots, criteria and supplier list.

### PR-OTS-006 Explain

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Sourcing Event Drafter Agent (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Sourcing Event Drafter Agent (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Sourcing Event Drafter Agent (AIU-OTS-02). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Sourcing Event Drafter Agent (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Sourcing Event Drafter Agent (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OTS-03 Supplier Q&A Agent (Draft)

Owner: AI Agent Owner (OTS-A01). Drafts answers to supplier questions during an event from the event documents.

### PR-OTS-011 Explain

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Supplier Q&A Agent (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Supplier Q&A Agent (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Supplier Q&A Agent (AIU-OTS-03). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Supplier Q&A Agent (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Supplier Q&A Agent (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OTS-04 Bid Comparison Agent (Recommend)

Owner: Category Manager (OTS-R03). Compares bids against criteria and lists differences with evidence.

### PR-OTS-016 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Bid Comparison Agent (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Bid Comparison Agent (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud contract review. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Bid Comparison Agent (AIU-OTS-04). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Bid Comparison Agent (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Bid Comparison Agent (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-05 Contract Clause Agent (Recommend)

Owner: Legal and Compliance Advisor (OTS-R11). Compares supplier redlines with the clause library and flags deviations.

### PR-OTS-021 Explain

```
Role: you assist the Legal and Compliance Advisor at OmniTech. Use case: Contract Clause Agent (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Legal and Compliance Advisor at OmniTech. Use case: Contract Clause Agent (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Legal and Compliance Advisor at OmniTech. Use case: Contract Clause Agent (AIU-OTS-05). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Legal and Compliance Advisor at OmniTech. Use case: Contract Clause Agent (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Legal and Compliance Advisor at OmniTech. Use case: Contract Clause Agent (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

## AIU-OTS-06 Invoice Exception Agent (Recommend)

Owner: Buyer (OTS-R04). Proposes a resolution for an invoice exception with evidence.

### PR-OTS-026 Explain

```
Role: you assist the Buyer at OmniTech. Use case: Invoice Exception Agent (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the Buyer at OmniTech. Use case: Invoice Exception Agent (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the Buyer at OmniTech. Use case: Invoice Exception Agent (AIU-OTS-06). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the Buyer at OmniTech. Use case: Invoice Exception Agent (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the Buyer at OmniTech. Use case: Invoice Exception Agent (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OTS-07 Prompt Injection Tester (Monitor)

Owner: Information Security Analyst (OTS-R10). Runs injection and misuse tests against agents and reports failures.

### PR-OTS-031 Explain

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Prompt Injection Tester (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Prompt Injection Tester (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud contract review. Mark anything you are unsure of.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Prompt Injection Tester (AIU-OTS-07). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Prompt Injection Tester (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Information Security Analyst at OmniTech. Use case: Prompt Injection Tester (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OTS-08 Agent Evaluation Runner (Monitor)

Owner: AI Evaluation Steward (OTS-A02). Runs evaluation sets on each agent version and compares to thresholds.

### PR-OTS-036 Explain

```
Role: you assist the AI Evaluation Steward at OmniTech. Use case: Agent Evaluation Runner (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the AI Evaluation Steward at OmniTech. Use case: Agent Evaluation Runner (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the AI Evaluation Steward at OmniTech. Use case: Agent Evaluation Runner (AIU-OTS-08). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the AI Evaluation Steward at OmniTech. Use case: Agent Evaluation Runner (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the AI Evaluation Steward at OmniTech. Use case: Agent Evaluation Runner (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

## AIU-OTS-09 Agent Action Logger (Monitor)

Owner: AI Agent Owner (OTS-A01). Logs every agent action with inputs, tools used and outcome.

### PR-OTS-041 Explain

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Agent Action Logger (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Agent Action Logger (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Agent Action Logger (AIU-OTS-09). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Agent Action Logger (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the AI Agent Owner at OmniTech. Use case: Agent Action Logger (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OTS-10 AI Value Tracker (Draft)

Owner: Procurement AI Product Owner (OTS-R01). Drafts value reports per use case, labelling scenario and measured figures.

### PR-OTS-046 Explain

```
Role: you assist the Procurement AI Product Owner at OmniTech. Use case: AI Value Tracker (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Procurement AI Product Owner at OmniTech. Use case: AI Value Tracker (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud contract review. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Procurement AI Product Owner at OmniTech. Use case: AI Value Tracker (AIU-OTS-10). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Procurement AI Product Owner at OmniTech. Use case: AI Value Tracker (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Procurement AI Product Owner at OmniTech. Use case: AI Value Tracker (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

## AIU-OTS-11 AI Cost Monitor (Monitor)

Owner: BTP and Joule Administrator (OTS-R12). Tracks AI usage cost by use case and alerts on spikes.

### PR-OTS-051 Explain

```
Role: you assist the BTP and Joule Administrator at OmniTech. Use case: AI Cost Monitor (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the BTP and Joule Administrator at OmniTech. Use case: AI Cost Monitor (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the BTP and Joule Administrator at OmniTech. Use case: AI Cost Monitor (AIU-OTS-11). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the BTP and Joule Administrator at OmniTech. Use case: AI Cost Monitor (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the BTP and Joule Administrator at OmniTech. Use case: AI Cost Monitor (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

## AIU-OTS-12 AI Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether agent outputs disadvantage suppliers by region, size or ownership.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: AI Supplier Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: AI Supplier Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: AI Supplier Fairness Auditor (AIU-OTS-12). Check the draft below against human approval for awards, least-privilege agent access and security testing before release. List each problem with the line it affects.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: AI Supplier Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: AI Supplier Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
