# OmniDaily AI prompt library (PROC03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Clause Deviation Spotter (Recommend)

Owner: AI Clause Analysis Owner (ODG-A01). Compares a supplier redline with the clause library and lists deviations by risk.

### PR-ODG-001 Explain

```
Role: you assist the AI Clause Analysis Owner at OmniDaily. Use case: Clause Deviation Spotter (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the AI Clause Analysis Owner at OmniDaily. Use case: Clause Deviation Spotter (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the distribution services contract. Mark anything you are unsure of.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the AI Clause Analysis Owner at OmniDaily. Use case: Clause Deviation Spotter (AIU-ODG-01). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the AI Clause Analysis Owner at OmniDaily. Use case: Clause Deviation Spotter (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the AI Clause Analysis Owner at OmniDaily. Use case: Clause Deviation Spotter (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

## AIU-ODG-02 Contract Drafter (Draft)

Owner: Contract Manager (ODG-R02). Drafts a contract from the approved template and award terms, marking anything it could not fill.

### PR-ODG-006 Explain

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Drafter (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Drafter (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packing contract. Mark anything you are unsure of.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Drafter (AIU-ODG-02). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Drafter (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the Contract Manager at OmniDaily. Use case: Contract Drafter (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

## AIU-ODG-03 Legacy Contract Extractor (Draft)

Owner: AI Contract Extraction Steward (ODG-A02). Reads legacy contracts and proposes metadata such as parties, term, value and renewal date.

### PR-ODG-011 Explain

```
Role: you assist the AI Contract Extraction Steward at OmniDaily. Use case: Legacy Contract Extractor (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the AI Contract Extraction Steward at OmniDaily. Use case: Legacy Contract Extractor (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the AI Contract Extraction Steward at OmniDaily. Use case: Legacy Contract Extractor (AIU-ODG-03). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the AI Contract Extraction Steward at OmniDaily. Use case: Legacy Contract Extractor (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the AI Contract Extraction Steward at OmniDaily. Use case: Legacy Contract Extractor (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

## AIU-ODG-04 Obligation Finder (Recommend)

Owner: AI Obligation Signal Reviewer (ODG-A03). Finds obligations and milestones in a signed contract and proposes owners and dates.

### PR-ODG-016 Explain

```
Role: you assist the AI Obligation Signal Reviewer at OmniDaily. Use case: Obligation Finder (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the AI Obligation Signal Reviewer at OmniDaily. Use case: Obligation Finder (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the distribution services contract. Mark anything you are unsure of.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the AI Obligation Signal Reviewer at OmniDaily. Use case: Obligation Finder (AIU-ODG-04). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the AI Obligation Signal Reviewer at OmniDaily. Use case: Obligation Finder (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the AI Obligation Signal Reviewer at OmniDaily. Use case: Obligation Finder (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

## AIU-ODG-05 Renewal Advisor (Recommend)

Owner: Category Manager (ODG-R05). Lists contracts nearing expiry with spend, performance and market notes, and suggests renew, re-source or exit.

### PR-ODG-021 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Renewal Advisor (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Renewal Advisor (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packing contract. Mark anything you are unsure of.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Renewal Advisor (AIU-ODG-05). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Renewal Advisor (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Renewal Advisor (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-06 Approval Summary Writer (Draft)

Owner: Contract Approver (ODG-R08). Writes a one-page summary of the deal, risks and non-standard clauses for approvers.

### PR-ODG-026 Explain

```
Role: you assist the Contract Approver at OmniDaily. Use case: Approval Summary Writer (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the Contract Approver at OmniDaily. Use case: Approval Summary Writer (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the Contract Approver at OmniDaily. Use case: Approval Summary Writer (AIU-ODG-06). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the Contract Approver at OmniDaily. Use case: Approval Summary Writer (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the Contract Approver at OmniDaily. Use case: Approval Summary Writer (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

## AIU-ODG-07 Off-Contract Spend Detector (Monitor)

Owner: Category Manager (ODG-R05). Flags orders and invoices that bypass an active contract.

### PR-ODG-031 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Off-Contract Spend Detector (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Off-Contract Spend Detector (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the distribution services contract. Mark anything you are unsure of.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Off-Contract Spend Detector (AIU-ODG-07). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Off-Contract Spend Detector (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Off-Contract Spend Detector (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-08 Price Compliance Checker (Monitor)

Owner: Accounts Payable Lead (ODG-R12). Compares invoice prices with contract prices and lists differences.

### PR-ODG-036 Explain

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Price Compliance Checker (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Price Compliance Checker (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packing contract. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Price Compliance Checker (AIU-ODG-08). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Price Compliance Checker (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Price Compliance Checker (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-ODG-09 Supplier Question Answerer (Draft)

Owner: Contract Manager (ODG-R02). Drafts answers to supplier questions on contract status and next steps.

### PR-ODG-041 Explain

```
Role: you assist the Contract Manager at OmniDaily. Use case: Supplier Question Answerer (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Contract Manager at OmniDaily. Use case: Supplier Question Answerer (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Contract Manager at OmniDaily. Use case: Supplier Question Answerer (AIU-ODG-09). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Contract Manager at OmniDaily. Use case: Supplier Question Answerer (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Contract Manager at OmniDaily. Use case: Supplier Question Answerer (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

## AIU-ODG-10 Obligation Delay Assistant (Monitor)

Owner: Obligations Coordinator (ODG-R07). Watches obligations near their due date and suggests reminders.

### PR-ODG-046 Explain

```
Role: you assist the Obligations Coordinator at OmniDaily. Use case: Obligation Delay Assistant (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Obligations Coordinator at OmniDaily. Use case: Obligation Delay Assistant (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the distribution services contract. Mark anything you are unsure of.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Obligations Coordinator at OmniDaily. Use case: Obligation Delay Assistant (AIU-ODG-10). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Obligations Coordinator at OmniDaily. Use case: Obligation Delay Assistant (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Obligations Coordinator at OmniDaily. Use case: Obligation Delay Assistant (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

## AIU-ODG-11 Contract Measures Narrator (Draft)

Owner: Head of Contract Management (ODG-R01). Drafts a short reading of cycle time, compliance and renewals, labelling scenario and measured figures.

### PR-ODG-051 Explain

```
Role: you assist the Head of Contract Management at OmniDaily. Use case: Contract Measures Narrator (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Head of Contract Management at OmniDaily. Use case: Contract Measures Narrator (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packing contract. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Head of Contract Management at OmniDaily. Use case: Contract Measures Narrator (AIU-ODG-11). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Head of Contract Management at OmniDaily. Use case: Contract Measures Narrator (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Head of Contract Management at OmniDaily. Use case: Contract Measures Narrator (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

## AIU-ODG-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether automated drafting or review gives small suppliers harsher terms than others.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Check the draft below against food-safety and recall clauses, force majeure terms approved by legal and quality sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
