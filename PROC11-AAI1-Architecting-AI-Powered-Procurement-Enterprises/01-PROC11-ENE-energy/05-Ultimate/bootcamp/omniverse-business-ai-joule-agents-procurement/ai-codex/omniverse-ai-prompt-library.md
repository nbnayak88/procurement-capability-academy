# OmniVerse AI prompt library (PROC11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Joule Procurement Assistant (Draft)

Owner: AI Output Reviewer (OVE-A03). Answers buyer questions on orders, contracts and policy, citing the data used.

### PR-OVE-001 Explain

```
Role: you assist the AI Output Reviewer at OmniVerse. Use case: Joule Procurement Assistant (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the AI Output Reviewer at OmniVerse. Use case: Joule Procurement Assistant (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the contractor questions. Mark anything you are unsure of.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the AI Output Reviewer at OmniVerse. Use case: Joule Procurement Assistant (AIU-OVE-01). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the AI Output Reviewer at OmniVerse. Use case: Joule Procurement Assistant (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the AI Output Reviewer at OmniVerse. Use case: Joule Procurement Assistant (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

## AIU-OVE-02 Sourcing Event Drafter Agent (Draft)

Owner: AI Agent Owner (OVE-A01). Drafts a sourcing event from a request with lots, criteria and supplier list.

### PR-OVE-006 Explain

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Sourcing Event Drafter Agent (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Sourcing Event Drafter Agent (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Sourcing Event Drafter Agent (AIU-OVE-02). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Sourcing Event Drafter Agent (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Sourcing Event Drafter Agent (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OVE-03 Supplier Q&A Agent (Draft)

Owner: AI Agent Owner (OVE-A01). Drafts answers to supplier questions during an event from the event documents.

### PR-OVE-011 Explain

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Supplier Q&A Agent (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Supplier Q&A Agent (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services award. Mark anything you are unsure of.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Supplier Q&A Agent (AIU-OVE-03). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Supplier Q&A Agent (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Supplier Q&A Agent (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OVE-04 Bid Comparison Agent (Recommend)

Owner: Category Manager (OVE-R03). Compares bids against criteria and lists differences with evidence.

### PR-OVE-016 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Bid Comparison Agent (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Bid Comparison Agent (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the contractor questions. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Bid Comparison Agent (AIU-OVE-04). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Bid Comparison Agent (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Bid Comparison Agent (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-05 Contract Clause Agent (Recommend)

Owner: Legal and Compliance Advisor (OVE-R11). Compares supplier redlines with the clause library and flags deviations.

### PR-OVE-021 Explain

```
Role: you assist the Legal and Compliance Advisor at OmniVerse. Use case: Contract Clause Agent (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Legal and Compliance Advisor at OmniVerse. Use case: Contract Clause Agent (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Legal and Compliance Advisor at OmniVerse. Use case: Contract Clause Agent (AIU-OVE-05). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Legal and Compliance Advisor at OmniVerse. Use case: Contract Clause Agent (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Legal and Compliance Advisor at OmniVerse. Use case: Contract Clause Agent (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

## AIU-OVE-06 Invoice Exception Agent (Recommend)

Owner: Buyer (OVE-R04). Proposes a resolution for an invoice exception with evidence.

### PR-OVE-026 Explain

```
Role: you assist the Buyer at OmniVerse. Use case: Invoice Exception Agent (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Buyer at OmniVerse. Use case: Invoice Exception Agent (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services award. Mark anything you are unsure of.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Buyer at OmniVerse. Use case: Invoice Exception Agent (AIU-OVE-06). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Buyer at OmniVerse. Use case: Invoice Exception Agent (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Buyer at OmniVerse. Use case: Invoice Exception Agent (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-OVE-07 Prompt Injection Tester (Monitor)

Owner: Information Security Analyst (OVE-R10). Runs injection and misuse tests against agents and reports failures.

### PR-OVE-031 Explain

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Prompt Injection Tester (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Prompt Injection Tester (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the contractor questions. Mark anything you are unsure of.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Prompt Injection Tester (AIU-OVE-07). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Prompt Injection Tester (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Information Security Analyst at OmniVerse. Use case: Prompt Injection Tester (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

## AIU-OVE-08 Agent Evaluation Runner (Monitor)

Owner: AI Evaluation Steward (OVE-A02). Runs evaluation sets on each agent version and compares to thresholds.

### PR-OVE-036 Explain

```
Role: you assist the AI Evaluation Steward at OmniVerse. Use case: Agent Evaluation Runner (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the AI Evaluation Steward at OmniVerse. Use case: Agent Evaluation Runner (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the AI Evaluation Steward at OmniVerse. Use case: Agent Evaluation Runner (AIU-OVE-08). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the AI Evaluation Steward at OmniVerse. Use case: Agent Evaluation Runner (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the AI Evaluation Steward at OmniVerse. Use case: Agent Evaluation Runner (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

## AIU-OVE-09 Agent Action Logger (Monitor)

Owner: AI Agent Owner (OVE-A01). Logs every agent action with inputs, tools used and outcome.

### PR-OVE-041 Explain

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Agent Action Logger (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Agent Action Logger (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services award. Mark anything you are unsure of.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Agent Action Logger (AIU-OVE-09). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Agent Action Logger (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the AI Agent Owner at OmniVerse. Use case: Agent Action Logger (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

## AIU-OVE-10 AI Value Tracker (Draft)

Owner: Procurement AI Product Owner (OVE-R01). Drafts value reports per use case, labelling scenario and measured figures.

### PR-OVE-046 Explain

```
Role: you assist the Procurement AI Product Owner at OmniVerse. Use case: AI Value Tracker (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Procurement AI Product Owner at OmniVerse. Use case: AI Value Tracker (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the contractor questions. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Procurement AI Product Owner at OmniVerse. Use case: AI Value Tracker (AIU-OVE-10). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Procurement AI Product Owner at OmniVerse. Use case: AI Value Tracker (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Procurement AI Product Owner at OmniVerse. Use case: AI Value Tracker (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

## AIU-OVE-11 AI Cost Monitor (Monitor)

Owner: BTP and Joule Administrator (OVE-R12). Tracks AI usage cost by use case and alerts on spikes.

### PR-OVE-051 Explain

```
Role: you assist the BTP and Joule Administrator at OmniVerse. Use case: AI Cost Monitor (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the BTP and Joule Administrator at OmniVerse. Use case: AI Cost Monitor (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the BTP and Joule Administrator at OmniVerse. Use case: AI Cost Monitor (AIU-OVE-11). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the BTP and Joule Administrator at OmniVerse. Use case: AI Cost Monitor (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the BTP and Joule Administrator at OmniVerse. Use case: AI Cost Monitor (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

## AIU-OVE-12 AI Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether agent outputs disadvantage suppliers by region, size or ownership.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: AI Supplier Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: AI Supplier Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling services award. Mark anything you are unsure of.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: AI Supplier Fairness Auditor (AIU-OVE-12). Check the draft below against human approval for every award and payment, sanctions checks outside the agent and joint-venture data limits. List each problem with the line it affects.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: AI Supplier Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: AI Supplier Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
