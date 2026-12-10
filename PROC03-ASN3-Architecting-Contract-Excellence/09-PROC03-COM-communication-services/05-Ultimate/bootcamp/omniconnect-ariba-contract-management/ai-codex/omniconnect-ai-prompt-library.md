# OmniConnect AI prompt library (PROC03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Clause Deviation Spotter (Recommend)

Owner: AI Clause Analysis Owner (OCN-A01). Compares a supplier redline with the clause library and lists deviations by risk.

### PR-OCN-001 Explain

```
Role: you assist the AI Clause Analysis Owner at OmniConnect. Use case: Clause Deviation Spotter (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the AI Clause Analysis Owner at OmniConnect. Use case: Clause Deviation Spotter (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the tower lease contract. Mark anything you are unsure of.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the AI Clause Analysis Owner at OmniConnect. Use case: Clause Deviation Spotter (AIU-OCN-01). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the AI Clause Analysis Owner at OmniConnect. Use case: Clause Deviation Spotter (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the AI Clause Analysis Owner at OmniConnect. Use case: Clause Deviation Spotter (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

## AIU-OCN-02 Contract Drafter (Draft)

Owner: Contract Manager (OCN-R02). Drafts a contract from the approved template and award terms, marking anything it could not fill.

### PR-OCN-006 Explain

```
Role: you assist the Contract Manager at OmniConnect. Use case: Contract Drafter (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Contract Manager at OmniConnect. Use case: Contract Drafter (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the content licence agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Contract Manager at OmniConnect. Use case: Contract Drafter (AIU-OCN-02). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Contract Manager at OmniConnect. Use case: Contract Drafter (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Contract Manager at OmniConnect. Use case: Contract Drafter (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

## AIU-OCN-03 Legacy Contract Extractor (Draft)

Owner: AI Contract Extraction Steward (OCN-A02). Reads legacy contracts and proposes metadata such as parties, term, value and renewal date.

### PR-OCN-011 Explain

```
Role: you assist the AI Contract Extraction Steward at OmniConnect. Use case: Legacy Contract Extractor (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the AI Contract Extraction Steward at OmniConnect. Use case: Legacy Contract Extractor (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the AI Contract Extraction Steward at OmniConnect. Use case: Legacy Contract Extractor (AIU-OCN-03). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the AI Contract Extraction Steward at OmniConnect. Use case: Legacy Contract Extractor (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the AI Contract Extraction Steward at OmniConnect. Use case: Legacy Contract Extractor (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

## AIU-OCN-04 Obligation Finder (Recommend)

Owner: AI Obligation Signal Reviewer (OCN-A03). Finds obligations and milestones in a signed contract and proposes owners and dates.

### PR-OCN-016 Explain

```
Role: you assist the AI Obligation Signal Reviewer at OmniConnect. Use case: Obligation Finder (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the AI Obligation Signal Reviewer at OmniConnect. Use case: Obligation Finder (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the tower lease contract. Mark anything you are unsure of.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the AI Obligation Signal Reviewer at OmniConnect. Use case: Obligation Finder (AIU-OCN-04). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the AI Obligation Signal Reviewer at OmniConnect. Use case: Obligation Finder (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the AI Obligation Signal Reviewer at OmniConnect. Use case: Obligation Finder (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

## AIU-OCN-05 Renewal Advisor (Recommend)

Owner: Category Manager (OCN-R05). Lists contracts nearing expiry with spend, performance and market notes, and suggests renew, re-source or exit.

### PR-OCN-021 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Renewal Advisor (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Renewal Advisor (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the content licence agreement. Mark anything you are unsure of.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Renewal Advisor (AIU-OCN-05). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Renewal Advisor (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Renewal Advisor (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-06 Approval Summary Writer (Draft)

Owner: Contract Approver (OCN-R08). Writes a one-page summary of the deal, risks and non-standard clauses for approvers.

### PR-OCN-026 Explain

```
Role: you assist the Contract Approver at OmniConnect. Use case: Approval Summary Writer (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Contract Approver at OmniConnect. Use case: Approval Summary Writer (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Contract Approver at OmniConnect. Use case: Approval Summary Writer (AIU-OCN-06). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Contract Approver at OmniConnect. Use case: Approval Summary Writer (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Contract Approver at OmniConnect. Use case: Approval Summary Writer (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

## AIU-OCN-07 Off-Contract Spend Detector (Monitor)

Owner: Category Manager (OCN-R05). Flags orders and invoices that bypass an active contract.

### PR-OCN-031 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Off-Contract Spend Detector (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Off-Contract Spend Detector (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the tower lease contract. Mark anything you are unsure of.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Off-Contract Spend Detector (AIU-OCN-07). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Off-Contract Spend Detector (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Off-Contract Spend Detector (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-08 Price Compliance Checker (Monitor)

Owner: Accounts Payable Lead (OCN-R12). Compares invoice prices with contract prices and lists differences.

### PR-OCN-036 Explain

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Compliance Checker (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Compliance Checker (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the content licence agreement. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Compliance Checker (AIU-OCN-08). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Compliance Checker (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Compliance Checker (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OCN-09 Supplier Question Answerer (Draft)

Owner: Contract Manager (OCN-R02). Drafts answers to supplier questions on contract status and next steps.

### PR-OCN-041 Explain

```
Role: you assist the Contract Manager at OmniConnect. Use case: Supplier Question Answerer (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Contract Manager at OmniConnect. Use case: Supplier Question Answerer (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Contract Manager at OmniConnect. Use case: Supplier Question Answerer (AIU-OCN-09). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Contract Manager at OmniConnect. Use case: Supplier Question Answerer (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Contract Manager at OmniConnect. Use case: Supplier Question Answerer (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

## AIU-OCN-10 Obligation Delay Assistant (Monitor)

Owner: Obligations Coordinator (OCN-R07). Watches obligations near their due date and suggests reminders.

### PR-OCN-046 Explain

```
Role: you assist the Obligations Coordinator at OmniConnect. Use case: Obligation Delay Assistant (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Obligations Coordinator at OmniConnect. Use case: Obligation Delay Assistant (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the tower lease contract. Mark anything you are unsure of.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Obligations Coordinator at OmniConnect. Use case: Obligation Delay Assistant (AIU-OCN-10). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Obligations Coordinator at OmniConnect. Use case: Obligation Delay Assistant (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Obligations Coordinator at OmniConnect. Use case: Obligation Delay Assistant (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

## AIU-OCN-11 Contract Measures Narrator (Draft)

Owner: Head of Contract Management (OCN-R01). Drafts a short reading of cycle time, compliance and renewals, labelling scenario and measured figures.

### PR-OCN-051 Explain

```
Role: you assist the Head of Contract Management at OmniConnect. Use case: Contract Measures Narrator (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Head of Contract Management at OmniConnect. Use case: Contract Measures Narrator (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the content licence agreement. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Head of Contract Management at OmniConnect. Use case: Contract Measures Narrator (AIU-OCN-11). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Head of Contract Management at OmniConnect. Use case: Contract Measures Narrator (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Head of Contract Management at OmniConnect. Use case: Contract Measures Narrator (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

## AIU-OCN-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether automated drafting or review gives small suppliers harsher terms than others.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Check the draft below against network security clauses, rights territory and term limits, and lease escalation rules approved by finance. List each problem with the line it affects.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
