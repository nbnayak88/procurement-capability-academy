# OmniDaily AI prompt library (PROC11)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Joule Procurement Assistant (Draft)

Owner: AI Output Reviewer (ODG-A03). Answers buyer questions on orders, contracts and policy, citing the data used.

### PR-ODG-001 Explain

```
Role: you assist the AI Output Reviewer at OmniDaily. Use case: Joule Procurement Assistant (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the AI Output Reviewer at OmniDaily. Use case: Joule Procurement Assistant (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging contract review. Mark anything you are unsure of.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the AI Output Reviewer at OmniDaily. Use case: Joule Procurement Assistant (AIU-ODG-01). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the AI Output Reviewer at OmniDaily. Use case: Joule Procurement Assistant (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the AI Output Reviewer at OmniDaily. Use case: Joule Procurement Assistant (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a document. The buyer acts.

Human check: AI Output Reviewer reviews the output before any use.

## AIU-ODG-02 Sourcing Event Drafter Agent (Draft)

Owner: AI Agent Owner (ODG-A01). Drafts a sourcing event from a request with lots, criteria and supplier list.

### PR-ODG-006 Explain

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Sourcing Event Drafter Agent (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Sourcing Event Drafter Agent (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Sourcing Event Drafter Agent (AIU-ODG-02). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Sourcing Event Drafter Agent (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Sourcing Event Drafter Agent (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an event. The category manager publishes.

Human check: AI Agent Owner reviews the output before any use.

## AIU-ODG-03 Supplier Q&A Agent (Draft)

Owner: AI Agent Owner (ODG-A01). Drafts answers to supplier questions during an event from the event documents.

### PR-ODG-011 Explain

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Supplier Q&A Agent (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Supplier Q&A Agent (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient tender. Mark anything you are unsure of.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Supplier Q&A Agent (AIU-ODG-03). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Supplier Q&A Agent (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Supplier Q&A Agent (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send answers to all suppliers. The event owner sends.

Human check: AI Agent Owner reviews the output before any use.

## AIU-ODG-04 Bid Comparison Agent (Recommend)

Owner: Category Manager (ODG-R03). Compares bids against criteria and lists differences with evidence.

### PR-ODG-016 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Bid Comparison Agent (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Bid Comparison Agent (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging contract review. Mark anything you are unsure of.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Bid Comparison Agent (AIU-ODG-04). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Bid Comparison Agent (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Bid Comparison Agent (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: award a contract. The panel decides.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-05 Contract Clause Agent (Recommend)

Owner: Legal and Compliance Advisor (ODG-R11). Compares supplier redlines with the clause library and flags deviations.

### PR-ODG-021 Explain

```
Role: you assist the Legal and Compliance Advisor at OmniDaily. Use case: Contract Clause Agent (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Legal and Compliance Advisor at OmniDaily. Use case: Contract Clause Agent (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Legal and Compliance Advisor at OmniDaily. Use case: Contract Clause Agent (AIU-ODG-05). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Legal and Compliance Advisor at OmniDaily. Use case: Contract Clause Agent (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Legal and Compliance Advisor at OmniDaily. Use case: Contract Clause Agent (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a clause. Legal decides.

Human check: Legal and Compliance Advisor reviews the output before any use.

## AIU-ODG-06 Invoice Exception Agent (Recommend)

Owner: Buyer (ODG-R04). Proposes a resolution for an invoice exception with evidence.

### PR-ODG-026 Explain

```
Role: you assist the Buyer at OmniDaily. Use case: Invoice Exception Agent (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Buyer at OmniDaily. Use case: Invoice Exception Agent (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient tender. Mark anything you are unsure of.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Buyer at OmniDaily. Use case: Invoice Exception Agent (AIU-ODG-06). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Buyer at OmniDaily. Use case: Invoice Exception Agent (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Buyer at OmniDaily. Use case: Invoice Exception Agent (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve the exception. The buyer approves.

Human check: Buyer reviews the output before any use.

## AIU-ODG-07 Prompt Injection Tester (Monitor)

Owner: Information Security Analyst (ODG-R10). Runs injection and misuse tests against agents and reports failures.

### PR-ODG-031 Explain

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Prompt Injection Tester (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Prompt Injection Tester (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging contract review. Mark anything you are unsure of.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Prompt Injection Tester (AIU-ODG-07). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Prompt Injection Tester (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Information Security Analyst at OmniDaily. Use case: Prompt Injection Tester (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release an agent. Security decides.

Human check: Information Security Analyst reviews the output before any use.

## AIU-ODG-08 Agent Evaluation Runner (Monitor)

Owner: AI Evaluation Steward (ODG-A02). Runs evaluation sets on each agent version and compares to thresholds.

### PR-ODG-036 Explain

```
Role: you assist the AI Evaluation Steward at OmniDaily. Use case: Agent Evaluation Runner (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the AI Evaluation Steward at OmniDaily. Use case: Agent Evaluation Runner (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the AI Evaluation Steward at OmniDaily. Use case: Agent Evaluation Runner (AIU-ODG-08). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the AI Evaluation Steward at OmniDaily. Use case: Agent Evaluation Runner (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the AI Evaluation Steward at OmniDaily. Use case: Agent Evaluation Runner (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release below threshold. The steward blocks or approves.

Human check: AI Evaluation Steward reviews the output before any use.

## AIU-ODG-09 Agent Action Logger (Monitor)

Owner: AI Agent Owner (ODG-A01). Logs every agent action with inputs, tools used and outcome.

### PR-ODG-041 Explain

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Agent Action Logger (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Agent Action Logger (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient tender. Mark anything you are unsure of.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Agent Action Logger (AIU-ODG-09). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Agent Action Logger (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the AI Agent Owner at OmniDaily. Use case: Agent Action Logger (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete logs. Owners review logs.

Human check: AI Agent Owner reviews the output before any use.

## AIU-ODG-10 AI Value Tracker (Draft)

Owner: Procurement AI Product Owner (ODG-R01). Drafts value reports per use case, labelling scenario and measured figures.

### PR-ODG-046 Explain

```
Role: you assist the Procurement AI Product Owner at OmniDaily. Use case: AI Value Tracker (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Procurement AI Product Owner at OmniDaily. Use case: AI Value Tracker (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the packaging contract review. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Procurement AI Product Owner at OmniDaily. Use case: AI Value Tracker (AIU-ODG-10). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Procurement AI Product Owner at OmniDaily. Use case: AI Value Tracker (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Procurement AI Product Owner at OmniDaily. Use case: AI Value Tracker (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The owner checks first.

Human check: Procurement AI Product Owner reviews the output before any use.

## AIU-ODG-11 AI Cost Monitor (Monitor)

Owner: BTP and Joule Administrator (ODG-R12). Tracks AI usage cost by use case and alerts on spikes.

### PR-ODG-051 Explain

```
Role: you assist the BTP and Joule Administrator at OmniDaily. Use case: AI Cost Monitor (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the BTP and Joule Administrator at OmniDaily. Use case: AI Cost Monitor (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoice exceptions. Mark anything you are unsure of.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the BTP and Joule Administrator at OmniDaily. Use case: AI Cost Monitor (AIU-ODG-11). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the BTP and Joule Administrator at OmniDaily. Use case: AI Cost Monitor (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the BTP and Joule Administrator at OmniDaily. Use case: AI Cost Monitor (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch off a use case. The administrator and owner decide.

Human check: BTP and Joule Administrator reviews the output before any use.

## AIU-ODG-12 AI Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether agent outputs disadvantage suppliers by region, size or ownership.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Supplier Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Supplier Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient tender. Mark anything you are unsure of.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Supplier Fairness Auditor (AIU-ODG-12). Check the draft below against human approval for awards, food-safety checks outside the agent and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Supplier Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: AI Supplier Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an agent. Reports to the owner; never edits agents.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
