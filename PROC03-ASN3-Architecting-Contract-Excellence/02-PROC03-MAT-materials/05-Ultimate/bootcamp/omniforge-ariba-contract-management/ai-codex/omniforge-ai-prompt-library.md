# OmniForge AI prompt library (PROC03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Clause Deviation Spotter (Recommend)

Owner: AI Clause Analysis Owner (OMF-A01). Compares a supplier redline with the clause library and lists deviations by risk.

### PR-OMF-001 Explain

```
Role: you assist the AI Clause Analysis Owner at OmniForge. Use case: Clause Deviation Spotter (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the AI Clause Analysis Owner at OmniForge. Use case: Clause Deviation Spotter (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk logistics contract. Mark anything you are unsure of.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the AI Clause Analysis Owner at OmniForge. Use case: Clause Deviation Spotter (AIU-OMF-01). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the AI Clause Analysis Owner at OmniForge. Use case: Clause Deviation Spotter (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the AI Clause Analysis Owner at OmniForge. Use case: Clause Deviation Spotter (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

## AIU-OMF-02 Contract Drafter (Draft)

Owner: Contract Manager (OMF-R02). Drafts a contract from the approved template and award terms, marking anything it could not fill.

### PR-OMF-006 Explain

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Drafter (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Drafter (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Drafter (AIU-OMF-02). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Drafter (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Drafter (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

## AIU-OMF-03 Legacy Contract Extractor (Draft)

Owner: AI Contract Extraction Steward (OMF-A02). Reads legacy contracts and proposes metadata such as parties, term, value and renewal date.

### PR-OMF-011 Explain

```
Role: you assist the AI Contract Extraction Steward at OmniForge. Use case: Legacy Contract Extractor (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the AI Contract Extraction Steward at OmniForge. Use case: Legacy Contract Extractor (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the long-term fuel supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the AI Contract Extraction Steward at OmniForge. Use case: Legacy Contract Extractor (AIU-OMF-03). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the AI Contract Extraction Steward at OmniForge. Use case: Legacy Contract Extractor (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the AI Contract Extraction Steward at OmniForge. Use case: Legacy Contract Extractor (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

## AIU-OMF-04 Obligation Finder (Recommend)

Owner: AI Obligation Signal Reviewer (OMF-A03). Finds obligations and milestones in a signed contract and proposes owners and dates.

### PR-OMF-016 Explain

```
Role: you assist the AI Obligation Signal Reviewer at OmniForge. Use case: Obligation Finder (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the AI Obligation Signal Reviewer at OmniForge. Use case: Obligation Finder (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk logistics contract. Mark anything you are unsure of.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the AI Obligation Signal Reviewer at OmniForge. Use case: Obligation Finder (AIU-OMF-04). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the AI Obligation Signal Reviewer at OmniForge. Use case: Obligation Finder (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the AI Obligation Signal Reviewer at OmniForge. Use case: Obligation Finder (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

## AIU-OMF-05 Renewal Advisor (Recommend)

Owner: Category Manager (OMF-R05). Lists contracts nearing expiry with spend, performance and market notes, and suggests renew, re-source or exit.

### PR-OMF-021 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Renewal Advisor (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Renewal Advisor (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Renewal Advisor (AIU-OMF-05). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Renewal Advisor (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Renewal Advisor (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-06 Approval Summary Writer (Draft)

Owner: Contract Approver (OMF-R08). Writes a one-page summary of the deal, risks and non-standard clauses for approvers.

### PR-OMF-026 Explain

```
Role: you assist the Contract Approver at OmniForge. Use case: Approval Summary Writer (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Contract Approver at OmniForge. Use case: Approval Summary Writer (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the long-term fuel supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Contract Approver at OmniForge. Use case: Approval Summary Writer (AIU-OMF-06). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Contract Approver at OmniForge. Use case: Approval Summary Writer (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Contract Approver at OmniForge. Use case: Approval Summary Writer (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

## AIU-OMF-07 Off-Contract Spend Detector (Monitor)

Owner: Category Manager (OMF-R05). Flags orders and invoices that bypass an active contract.

### PR-OMF-031 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Off-Contract Spend Detector (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Off-Contract Spend Detector (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk logistics contract. Mark anything you are unsure of.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Off-Contract Spend Detector (AIU-OMF-07). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Off-Contract Spend Detector (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Off-Contract Spend Detector (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-08 Price Compliance Checker (Monitor)

Owner: Accounts Payable Lead (OMF-R12). Compares invoice prices with contract prices and lists differences.

### PR-OMF-036 Explain

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Compliance Checker (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Compliance Checker (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Compliance Checker (AIU-OMF-08). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Compliance Checker (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Compliance Checker (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OMF-09 Supplier Question Answerer (Draft)

Owner: Contract Manager (OMF-R02). Drafts answers to supplier questions on contract status and next steps.

### PR-OMF-041 Explain

```
Role: you assist the Contract Manager at OmniForge. Use case: Supplier Question Answerer (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Contract Manager at OmniForge. Use case: Supplier Question Answerer (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the long-term fuel supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Contract Manager at OmniForge. Use case: Supplier Question Answerer (AIU-OMF-09). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Contract Manager at OmniForge. Use case: Supplier Question Answerer (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Contract Manager at OmniForge. Use case: Supplier Question Answerer (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

## AIU-OMF-10 Obligation Delay Assistant (Monitor)

Owner: Obligations Coordinator (OMF-R07). Watches obligations near their due date and suggests reminders.

### PR-OMF-046 Explain

```
Role: you assist the Obligations Coordinator at OmniForge. Use case: Obligation Delay Assistant (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Obligations Coordinator at OmniForge. Use case: Obligation Delay Assistant (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk logistics contract. Mark anything you are unsure of.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Obligations Coordinator at OmniForge. Use case: Obligation Delay Assistant (AIU-OMF-10). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Obligations Coordinator at OmniForge. Use case: Obligation Delay Assistant (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Obligations Coordinator at OmniForge. Use case: Obligation Delay Assistant (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

## AIU-OMF-11 Contract Measures Narrator (Draft)

Owner: Head of Contract Management (OMF-R01). Drafts a short reading of cycle time, compliance and renewals, labelling scenario and measured figures.

### PR-OMF-051 Explain

```
Role: you assist the Head of Contract Management at OmniForge. Use case: Contract Measures Narrator (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Head of Contract Management at OmniForge. Use case: Contract Measures Narrator (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Head of Contract Management at OmniForge. Use case: Contract Measures Narrator (AIU-OMF-11). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Head of Contract Management at OmniForge. Use case: Contract Measures Narrator (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Head of Contract Management at OmniForge. Use case: Contract Measures Narrator (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

## AIU-OMF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether automated drafting or review gives small suppliers harsher terms than others.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the long-term fuel supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Check the draft below against index-linked price clauses, take-or-pay limits approved by finance and plant sign-off on specifications. List each problem with the line it affects.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
