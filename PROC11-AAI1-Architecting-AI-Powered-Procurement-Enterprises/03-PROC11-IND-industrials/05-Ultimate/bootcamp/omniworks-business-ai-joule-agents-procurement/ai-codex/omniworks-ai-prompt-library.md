# OmniWorks AI prompt library (PROC11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Joule Procurement Assistant (Draft)

Owner: AI Output Reviewer (OW-A03). Answers buyer questions on orders, contracts and policy, citing the data used.

### PR-OW-001 Explain

```
Role: you assist the AI Output Reviewer at OmniWorks. Use case: Joule Procurement Assistant (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Output Reviewer at OmniWorks. Use case: Joule Procurement Assistant (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the MRO requests. Mark anything you are unsure of.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Output Reviewer at OmniWorks. Use case: Joule Procurement Assistant (AIU-OW-01). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Output Reviewer at OmniWorks. Use case: Joule Procurement Assistant (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Output Reviewer at OmniWorks. Use case: Joule Procurement Assistant (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

## AIU-OW-02 Sourcing Event Drafter Agent (Draft)

Owner: AI Agent Owner (OW-A01). Drafts a sourcing event from a request with lots, criteria and supplier list.

### PR-OW-006 Explain

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Sourcing Event Drafter Agent (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Sourcing Event Drafter Agent (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract contract review. Mark anything you are unsure of.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Sourcing Event Drafter Agent (AIU-OW-02). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Sourcing Event Drafter Agent (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Sourcing Event Drafter Agent (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OW-03 Supplier Q&A Agent (Draft)

Owner: AI Agent Owner (OW-A01). Drafts answers to supplier questions during an event from the event documents.

### PR-OW-011 Explain

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Supplier Q&A Agent (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Supplier Q&A Agent (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Supplier Q&A Agent (AIU-OW-03). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Supplier Q&A Agent (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Supplier Q&A Agent (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OW-04 Bid Comparison Agent (Recommend)

Owner: Category Manager (OW-R03). Compares bids against criteria and lists differences with evidence.

### PR-OW-016 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Bid Comparison Agent (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Bid Comparison Agent (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the MRO requests. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Bid Comparison Agent (AIU-OW-04). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Bid Comparison Agent (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Bid Comparison Agent (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OW-05 Contract Clause Agent (Recommend)

Owner: Legal and Compliance Advisor (OW-R11). Compares supplier redlines with the clause library and flags deviations.

### PR-OW-021 Explain

```
Role: you assist the Legal and Compliance Advisor at OmniWorks. Use case: Contract Clause Agent (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Legal and Compliance Advisor at OmniWorks. Use case: Contract Clause Agent (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract contract review. Mark anything you are unsure of.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Legal and Compliance Advisor at OmniWorks. Use case: Contract Clause Agent (AIU-OW-05). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Legal and Compliance Advisor at OmniWorks. Use case: Contract Clause Agent (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Legal and Compliance Advisor at OmniWorks. Use case: Contract Clause Agent (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

## AIU-OW-06 Invoice Exception Agent (Recommend)

Owner: Buyer (OW-R04). Proposes a resolution for an invoice exception with evidence.

### PR-OW-026 Explain

```
Role: you assist the Buyer at OmniWorks. Use case: Invoice Exception Agent (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Buyer at OmniWorks. Use case: Invoice Exception Agent (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Buyer at OmniWorks. Use case: Invoice Exception Agent (AIU-OW-06). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Buyer at OmniWorks. Use case: Invoice Exception Agent (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Buyer at OmniWorks. Use case: Invoice Exception Agent (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OW-07 Prompt Injection Tester (Monitor)

Owner: Information Security Analyst (OW-R10). Runs injection and misuse tests against agents and reports failures.

### PR-OW-031 Explain

```
Role: you assist the Information Security Analyst at OmniWorks. Use case: Prompt Injection Tester (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Information Security Analyst at OmniWorks. Use case: Prompt Injection Tester (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the MRO requests. Mark anything you are unsure of.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Information Security Analyst at OmniWorks. Use case: Prompt Injection Tester (AIU-OW-07). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Information Security Analyst at OmniWorks. Use case: Prompt Injection Tester (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Information Security Analyst at OmniWorks. Use case: Prompt Injection Tester (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OW-08 Agent Evaluation Runner (Monitor)

Owner: AI Evaluation Steward (OW-A02). Runs evaluation sets on each agent version and compares to thresholds.

### PR-OW-036 Explain

```
Role: you assist the AI Evaluation Steward at OmniWorks. Use case: Agent Evaluation Runner (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Evaluation Steward at OmniWorks. Use case: Agent Evaluation Runner (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract contract review. Mark anything you are unsure of.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Evaluation Steward at OmniWorks. Use case: Agent Evaluation Runner (AIU-OW-08). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Evaluation Steward at OmniWorks. Use case: Agent Evaluation Runner (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Evaluation Steward at OmniWorks. Use case: Agent Evaluation Runner (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

## AIU-OW-09 Agent Action Logger (Monitor)

Owner: AI Agent Owner (OW-A01). Logs every agent action with inputs, tools used and outcome.

### PR-OW-041 Explain

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Agent Action Logger (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Agent Action Logger (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Agent Action Logger (AIU-OW-09). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Agent Action Logger (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the AI Agent Owner at OmniWorks. Use case: Agent Action Logger (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OW-10 AI Value Tracker (Draft)

Owner: Procurement AI Product Owner (OW-R01). Drafts value reports per use case, labelling scenario and measured figures.

### PR-OW-046 Explain

```
Role: you assist the Procurement AI Product Owner at OmniWorks. Use case: AI Value Tracker (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Procurement AI Product Owner at OmniWorks. Use case: AI Value Tracker (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the MRO requests. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Procurement AI Product Owner at OmniWorks. Use case: AI Value Tracker (AIU-OW-10). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Procurement AI Product Owner at OmniWorks. Use case: AI Value Tracker (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Procurement AI Product Owner at OmniWorks. Use case: AI Value Tracker (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

## AIU-OW-11 AI Cost Monitor (Monitor)

Owner: BTP and Joule Administrator (OW-R12). Tracks AI usage cost by use case and alerts on spikes.

### PR-OW-051 Explain

```
Role: you assist the BTP and Joule Administrator at OmniWorks. Use case: AI Cost Monitor (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the BTP and Joule Administrator at OmniWorks. Use case: AI Cost Monitor (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract contract review. Mark anything you are unsure of.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the BTP and Joule Administrator at OmniWorks. Use case: AI Cost Monitor (AIU-OW-11). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the BTP and Joule Administrator at OmniWorks. Use case: AI Cost Monitor (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the BTP and Joule Administrator at OmniWorks. Use case: AI Cost Monitor (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

## AIU-OW-12 AI Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether agent outputs disadvantage suppliers by region, size or ownership.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Supplier Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Supplier Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Supplier Fairness Auditor (AIU-OW-12). Check the draft below against human approval for awards, engineering data access limits and export control checks outside the agent. List each problem with the line it affects.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Supplier Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: AI Supplier Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
