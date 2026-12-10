# OmniWorks AI prompt library (PROC03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Clause Deviation Spotter (Recommend)

Owner: AI Clause Analysis Owner (OW-A01). Compares a supplier redline with the clause library and lists deviations by risk.

### PR-OW-001 Explain

```
Role: you assist the AI Clause Analysis Owner at OmniWorks. Use case: Clause Deviation Spotter (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Clause Analysis Owner at OmniWorks. Use case: Clause Deviation Spotter (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts framework. Mark anything you are unsure of.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Clause Analysis Owner at OmniWorks. Use case: Clause Deviation Spotter (AIU-OW-01). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Clause Analysis Owner at OmniWorks. Use case: Clause Deviation Spotter (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Clause Analysis Owner at OmniWorks. Use case: Clause Deviation Spotter (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

## AIU-OW-02 Contract Drafter (Draft)

Owner: Contract Manager (OW-R02). Drafts a contract from the approved template and award terms, marking anything it could not fill.

### PR-OW-006 Explain

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Drafter (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Drafter (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the project subcontract. Mark anything you are unsure of.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Drafter (AIU-OW-02). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Drafter (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Contract Manager at OmniWorks. Use case: Contract Drafter (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

## AIU-OW-03 Legacy Contract Extractor (Draft)

Owner: AI Contract Extraction Steward (OW-A02). Reads legacy contracts and proposes metadata such as parties, term, value and renewal date.

### PR-OW-011 Explain

```
Role: you assist the AI Contract Extraction Steward at OmniWorks. Use case: Legacy Contract Extractor (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the AI Contract Extraction Steward at OmniWorks. Use case: Legacy Contract Extractor (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the castings supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the AI Contract Extraction Steward at OmniWorks. Use case: Legacy Contract Extractor (AIU-OW-03). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the AI Contract Extraction Steward at OmniWorks. Use case: Legacy Contract Extractor (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the AI Contract Extraction Steward at OmniWorks. Use case: Legacy Contract Extractor (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

## AIU-OW-04 Obligation Finder (Recommend)

Owner: AI Obligation Signal Reviewer (OW-A03). Finds obligations and milestones in a signed contract and proposes owners and dates.

### PR-OW-016 Explain

```
Role: you assist the AI Obligation Signal Reviewer at OmniWorks. Use case: Obligation Finder (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the AI Obligation Signal Reviewer at OmniWorks. Use case: Obligation Finder (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts framework. Mark anything you are unsure of.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the AI Obligation Signal Reviewer at OmniWorks. Use case: Obligation Finder (AIU-OW-04). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the AI Obligation Signal Reviewer at OmniWorks. Use case: Obligation Finder (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the AI Obligation Signal Reviewer at OmniWorks. Use case: Obligation Finder (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

## AIU-OW-05 Renewal Advisor (Recommend)

Owner: Category Manager (OW-R05). Lists contracts nearing expiry with spend, performance and market notes, and suggests renew, re-source or exit.

### PR-OW-021 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Renewal Advisor (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Renewal Advisor (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the project subcontract. Mark anything you are unsure of.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Renewal Advisor (AIU-OW-05). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Renewal Advisor (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Renewal Advisor (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OW-06 Approval Summary Writer (Draft)

Owner: Contract Approver (OW-R08). Writes a one-page summary of the deal, risks and non-standard clauses for approvers.

### PR-OW-026 Explain

```
Role: you assist the Contract Approver at OmniWorks. Use case: Approval Summary Writer (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Contract Approver at OmniWorks. Use case: Approval Summary Writer (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the castings supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Contract Approver at OmniWorks. Use case: Approval Summary Writer (AIU-OW-06). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Contract Approver at OmniWorks. Use case: Approval Summary Writer (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Contract Approver at OmniWorks. Use case: Approval Summary Writer (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

## AIU-OW-07 Off-Contract Spend Detector (Monitor)

Owner: Category Manager (OW-R05). Flags orders and invoices that bypass an active contract.

### PR-OW-031 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Off-Contract Spend Detector (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Off-Contract Spend Detector (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts framework. Mark anything you are unsure of.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Off-Contract Spend Detector (AIU-OW-07). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Off-Contract Spend Detector (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Off-Contract Spend Detector (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

## AIU-OW-08 Price Compliance Checker (Monitor)

Owner: Accounts Payable Lead (OW-R12). Compares invoice prices with contract prices and lists differences.

### PR-OW-036 Explain

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Compliance Checker (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Compliance Checker (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the project subcontract. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Compliance Checker (AIU-OW-08). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Compliance Checker (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Compliance Checker (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OW-09 Supplier Question Answerer (Draft)

Owner: Contract Manager (OW-R02). Drafts answers to supplier questions on contract status and next steps.

### PR-OW-041 Explain

```
Role: you assist the Contract Manager at OmniWorks. Use case: Supplier Question Answerer (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Contract Manager at OmniWorks. Use case: Supplier Question Answerer (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the castings supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Contract Manager at OmniWorks. Use case: Supplier Question Answerer (AIU-OW-09). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Contract Manager at OmniWorks. Use case: Supplier Question Answerer (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Contract Manager at OmniWorks. Use case: Supplier Question Answerer (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

## AIU-OW-10 Obligation Delay Assistant (Monitor)

Owner: Obligations Coordinator (OW-R07). Watches obligations near their due date and suggests reminders.

### PR-OW-046 Explain

```
Role: you assist the Obligations Coordinator at OmniWorks. Use case: Obligation Delay Assistant (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Obligations Coordinator at OmniWorks. Use case: Obligation Delay Assistant (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts framework. Mark anything you are unsure of.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Obligations Coordinator at OmniWorks. Use case: Obligation Delay Assistant (AIU-OW-10). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Obligations Coordinator at OmniWorks. Use case: Obligation Delay Assistant (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Obligations Coordinator at OmniWorks. Use case: Obligation Delay Assistant (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

## AIU-OW-11 Contract Measures Narrator (Draft)

Owner: Head of Contract Management (OW-R01). Drafts a short reading of cycle time, compliance and renewals, labelling scenario and measured figures.

### PR-OW-051 Explain

```
Role: you assist the Head of Contract Management at OmniWorks. Use case: Contract Measures Narrator (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Head of Contract Management at OmniWorks. Use case: Contract Measures Narrator (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the project subcontract. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Head of Contract Management at OmniWorks. Use case: Contract Measures Narrator (AIU-OW-11). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Head of Contract Management at OmniWorks. Use case: Contract Measures Narrator (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Head of Contract Management at OmniWorks. Use case: Contract Measures Narrator (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

## AIU-OW-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether automated drafting or review gives small suppliers harsher terms than others.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the castings supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Check the draft below against engineering-approved specifications, liquidated damages on projects and back-to-back terms with customer contracts. List each problem with the line it affects.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
