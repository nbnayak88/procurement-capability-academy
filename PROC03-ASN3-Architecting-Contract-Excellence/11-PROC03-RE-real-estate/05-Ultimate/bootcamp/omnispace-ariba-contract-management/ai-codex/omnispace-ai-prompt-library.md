# OmniSpace AI prompt library (PROC03)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Clause Deviation Spotter (Recommend)

Owner: AI Clause Analysis Owner (OSP-A01). Compares a supplier redline with the clause library and lists deviations by risk.

### PR-OSP-001 Explain

```
Role: you assist the AI Clause Analysis Owner at OmniSpace. Use case: Clause Deviation Spotter (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the AI Clause Analysis Owner at OmniSpace. Use case: Clause Deviation Spotter (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy services contract. Mark anything you are unsure of.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the AI Clause Analysis Owner at OmniSpace. Use case: Clause Deviation Spotter (AIU-OSP-01). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the AI Clause Analysis Owner at OmniSpace. Use case: Clause Deviation Spotter (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the AI Clause Analysis Owner at OmniSpace. Use case: Clause Deviation Spotter (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a redline. Legal or the contract manager decides each deviation.

Human check: AI Clause Analysis Owner reviews the output before any use.

## AIU-OSP-02 Contract Drafter (Draft)

Owner: Contract Manager (OSP-R02). Drafts a contract from the approved template and award terms, marking anything it could not fill.

### PR-OSP-006 Explain

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Drafter (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Drafter (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Drafter (AIU-OSP-02). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Drafter (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Drafter (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a draft to a supplier. The contract manager checks before sending.

Human check: Contract Manager reviews the output before any use.

## AIU-OSP-03 Legacy Contract Extractor (Draft)

Owner: AI Contract Extraction Steward (OSP-A02). Reads legacy contracts and proposes metadata such as parties, term, value and renewal date.

### PR-OSP-011 Explain

```
Role: you assist the AI Contract Extraction Steward at OmniSpace. Use case: Legacy Contract Extractor (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the AI Contract Extraction Steward at OmniSpace. Use case: Legacy Contract Extractor (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor building contract. Mark anything you are unsure of.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the AI Contract Extraction Steward at OmniSpace. Use case: Legacy Contract Extractor (AIU-OSP-03). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the AI Contract Extraction Steward at OmniSpace. Use case: Legacy Contract Extractor (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the AI Contract Extraction Steward at OmniSpace. Use case: Legacy Contract Extractor (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the repository record. The data steward confirms low-confidence fields.

Human check: AI Contract Extraction Steward reviews the output before any use.

## AIU-OSP-04 Obligation Finder (Recommend)

Owner: AI Obligation Signal Reviewer (OSP-A03). Finds obligations and milestones in a signed contract and proposes owners and dates.

### PR-OSP-016 Explain

```
Role: you assist the AI Obligation Signal Reviewer at OmniSpace. Use case: Obligation Finder (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the AI Obligation Signal Reviewer at OmniSpace. Use case: Obligation Finder (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy services contract. Mark anything you are unsure of.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the AI Obligation Signal Reviewer at OmniSpace. Use case: Obligation Finder (AIU-OSP-04). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the AI Obligation Signal Reviewer at OmniSpace. Use case: Obligation Finder (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the AI Obligation Signal Reviewer at OmniSpace. Use case: Obligation Finder (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: assign or waive an obligation. The contract owner confirms each obligation.

Human check: AI Obligation Signal Reviewer reviews the output before any use.

## AIU-OSP-05 Renewal Advisor (Recommend)

Owner: Category Manager (OSP-R05). Lists contracts nearing expiry with spend, performance and market notes, and suggests renew, re-source or exit.

### PR-OSP-021 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Renewal Advisor (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Renewal Advisor (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Renewal Advisor (AIU-OSP-05). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Renewal Advisor (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Renewal Advisor (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew or terminate a contract. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-06 Approval Summary Writer (Draft)

Owner: Contract Approver (OSP-R08). Writes a one-page summary of the deal, risks and non-standard clauses for approvers.

### PR-OSP-026 Explain

```
Role: you assist the Contract Approver at OmniSpace. Use case: Approval Summary Writer (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Contract Approver at OmniSpace. Use case: Approval Summary Writer (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor building contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Contract Approver at OmniSpace. Use case: Approval Summary Writer (AIU-OSP-06). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Contract Approver at OmniSpace. Use case: Approval Summary Writer (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Contract Approver at OmniSpace. Use case: Approval Summary Writer (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a contract. Approvers read the contract and decide.

Human check: Contract Approver reviews the output before any use.

## AIU-OSP-07 Off-Contract Spend Detector (Monitor)

Owner: Category Manager (OSP-R05). Flags orders and invoices that bypass an active contract.

### PR-OSP-031 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Off-Contract Spend Detector (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Off-Contract Spend Detector (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy services contract. Mark anything you are unsure of.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Off-Contract Spend Detector (AIU-OSP-07). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Off-Contract Spend Detector (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Off-Contract Spend Detector (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block an order. Alerts only; the buyer or category manager acts.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-08 Price Compliance Checker (Monitor)

Owner: Accounts Payable Lead (OSP-R12). Compares invoice prices with contract prices and lists differences.

### PR-OSP-036 Explain

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Compliance Checker (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Compliance Checker (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Compliance Checker (AIU-OSP-08). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Compliance Checker (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Price Compliance Checker (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice. Payables decides each difference.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OSP-09 Supplier Question Answerer (Draft)

Owner: Contract Manager (OSP-R02). Drafts answers to supplier questions on contract status and next steps.

### PR-OSP-041 Explain

```
Role: you assist the Contract Manager at OmniSpace. Use case: Supplier Question Answerer (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Contract Manager at OmniSpace. Use case: Supplier Question Answerer (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor building contract. Mark anything you are unsure of.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Contract Manager at OmniSpace. Use case: Supplier Question Answerer (AIU-OSP-09). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Contract Manager at OmniSpace. Use case: Supplier Question Answerer (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Contract Manager at OmniSpace. Use case: Supplier Question Answerer (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: agree terms. A person sends.

Human check: Contract Manager reviews the output before any use.

## AIU-OSP-10 Obligation Delay Assistant (Monitor)

Owner: Obligations Coordinator (OSP-R07). Watches obligations near their due date and suggests reminders.

### PR-OSP-046 Explain

```
Role: you assist the Obligations Coordinator at OmniSpace. Use case: Obligation Delay Assistant (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Obligations Coordinator at OmniSpace. Use case: Obligation Delay Assistant (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy services contract. Mark anything you are unsure of.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Obligations Coordinator at OmniSpace. Use case: Obligation Delay Assistant (AIU-OSP-10). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Obligations Coordinator at OmniSpace. Use case: Obligation Delay Assistant (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Obligations Coordinator at OmniSpace. Use case: Obligation Delay Assistant (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: waive an obligation. Reminders only; owners decide.

Human check: Obligations Coordinator reviews the output before any use.

## AIU-OSP-11 Contract Measures Narrator (Draft)

Owner: Head of Contract Management (OSP-R01). Drafts a short reading of cycle time, compliance and renewals, labelling scenario and measured figures.

### PR-OSP-051 Explain

```
Role: you assist the Head of Contract Management at OmniSpace. Use case: Contract Measures Narrator (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Head of Contract Management at OmniSpace. Use case: Contract Measures Narrator (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management contract. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Head of Contract Management at OmniSpace. Use case: Contract Measures Narrator (AIU-OSP-11). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Head of Contract Management at OmniSpace. Use case: Contract Measures Narrator (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Head of Contract Management at OmniSpace. Use case: Contract Measures Narrator (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Head of Contract Management reviews the output before any use.

## AIU-OSP-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether automated drafting or review gives small suppliers harsher terms than others.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor building contract. Mark anything you are unsure of.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Check the draft below against standard building contract forms, retention and bonds, and investment committee approval of amendments. List each problem with the line it affects.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a template. Reports to the owner; never edits templates.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
