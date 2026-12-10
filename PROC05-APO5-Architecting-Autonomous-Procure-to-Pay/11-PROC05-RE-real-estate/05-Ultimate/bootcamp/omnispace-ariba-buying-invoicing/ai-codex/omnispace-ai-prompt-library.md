# OmniSpace AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (OSP-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-OSP-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniSpace. Use case: Guided Buying Assistant (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniSpace. Use case: Guided Buying Assistant (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniSpace. Use case: Guided Buying Assistant (AIU-OSP-01). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniSpace. Use case: Guided Buying Assistant (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniSpace. Use case: Guided Buying Assistant (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-OSP-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (OSP-R02). Compares catalogue prices with contract prices and lists differences.

### PR-OSP-006 Explain

```
Role: you assist the Catalogue Manager at OmniSpace. Use case: Catalogue Price Checker (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Catalogue Manager at OmniSpace. Use case: Catalogue Price Checker (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the construction invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Catalogue Manager at OmniSpace. Use case: Catalogue Price Checker (AIU-OSP-02). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniSpace. Use case: Catalogue Price Checker (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Catalogue Manager at OmniSpace. Use case: Catalogue Price Checker (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-OSP-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (OSP-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-OSP-011 Explain

```
Role: you assist the Cost Centre Approver at OmniSpace. Use case: Approval Pack Summariser (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Cost Centre Approver at OmniSpace. Use case: Approval Pack Summariser (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the facilities requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Cost Centre Approver at OmniSpace. Use case: Approval Pack Summariser (AIU-OSP-03). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniSpace. Use case: Approval Pack Summariser (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniSpace. Use case: Approval Pack Summariser (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-OSP-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (OSP-R05). Flags orders whose price or supplier differs from the contract.

### PR-OSP-016 Explain

```
Role: you assist the Buyer at OmniSpace. Use case: Off-Contract Order Spotter (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Buyer at OmniSpace. Use case: Off-Contract Order Spotter (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Buyer at OmniSpace. Use case: Off-Contract Order Spotter (AIU-OSP-04). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Buyer at OmniSpace. Use case: Off-Contract Order Spotter (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Buyer at OmniSpace. Use case: Off-Contract Order Spotter (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-OSP-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (OSP-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-OSP-021 Explain

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Overdue Receipt Reminder (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Overdue Receipt Reminder (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the construction invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Overdue Receipt Reminder (AIU-OSP-05). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Overdue Receipt Reminder (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Overdue Receipt Reminder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-OSP-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (OSP-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-OSP-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniSpace. Use case: Invoice Data Extractor (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniSpace. Use case: Invoice Data Extractor (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the facilities requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniSpace. Use case: Invoice Data Extractor (AIU-OSP-06). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniSpace. Use case: Invoice Data Extractor (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniSpace. Use case: Invoice Data Extractor (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-OSP-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (OSP-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-OSP-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Duplicate Invoice Detector (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Duplicate Invoice Detector (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Duplicate Invoice Detector (AIU-OSP-07). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Duplicate Invoice Detector (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Duplicate Invoice Detector (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OSP-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (OSP-A02). Suggests who should resolve each invoice exception and why.

### PR-OSP-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniSpace. Use case: Exception Router (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniSpace. Use case: Exception Router (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the construction invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniSpace. Use case: Exception Router (AIU-OSP-08). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniSpace. Use case: Exception Router (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniSpace. Use case: Exception Router (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-OSP-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (OSP-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-OSP-041 Explain

```
Role: you assist the Treasury Analyst at OmniSpace. Use case: Bank Change Alert (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Treasury Analyst at OmniSpace. Use case: Bank Change Alert (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the facilities requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Treasury Analyst at OmniSpace. Use case: Bank Change Alert (AIU-OSP-09). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniSpace. Use case: Bank Change Alert (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Treasury Analyst at OmniSpace. Use case: Bank Change Alert (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-OSP-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (OSP-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-OSP-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniSpace. Use case: Maverick Spend Finder (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniSpace. Use case: Maverick Spend Finder (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniSpace. Use case: Maverick Spend Finder (AIU-OSP-10). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniSpace. Use case: Maverick Spend Finder (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniSpace. Use case: Maverick Spend Finder (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-OSP-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (OSP-R11). Lists users who can both create suppliers and approve invoices.

### PR-OSP-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniSpace. Use case: Separation of Duties Checker (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniSpace. Use case: Separation of Duties Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the construction invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Internal Controls Analyst at OmniSpace. Use case: Separation of Duties Checker (AIU-OSP-11). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniSpace. Use case: Separation of Duties Checker (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniSpace. Use case: Separation of Duties Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-OSP-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Payment Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Payment Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the facilities requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Payment Fairness Auditor (AIU-OSP-12). Check the draft below against certified progress before construction payment, retention rules and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Payment Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Payment Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
