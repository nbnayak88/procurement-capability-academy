# OmniConnect AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (OCN-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-OCN-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniConnect. Use case: Guided Buying Assistant (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniConnect. Use case: Guided Buying Assistant (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniConnect. Use case: Guided Buying Assistant (AIU-OCN-01). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniConnect. Use case: Guided Buying Assistant (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniConnect. Use case: Guided Buying Assistant (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-OCN-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (OCN-R02). Compares catalogue prices with contract prices and lists differences.

### PR-OCN-006 Explain

```
Role: you assist the Catalogue Manager at OmniConnect. Use case: Catalogue Price Checker (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Catalogue Manager at OmniConnect. Use case: Catalogue Price Checker (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the content services invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Catalogue Manager at OmniConnect. Use case: Catalogue Price Checker (AIU-OCN-02). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniConnect. Use case: Catalogue Price Checker (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Catalogue Manager at OmniConnect. Use case: Catalogue Price Checker (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-OCN-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (OCN-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-OCN-011 Explain

```
Role: you assist the Cost Centre Approver at OmniConnect. Use case: Approval Pack Summariser (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Cost Centre Approver at OmniConnect. Use case: Approval Pack Summariser (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network maintenance requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Cost Centre Approver at OmniConnect. Use case: Approval Pack Summariser (AIU-OCN-03). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniConnect. Use case: Approval Pack Summariser (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniConnect. Use case: Approval Pack Summariser (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-OCN-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (OCN-R05). Flags orders whose price or supplier differs from the contract.

### PR-OCN-016 Explain

```
Role: you assist the Buyer at OmniConnect. Use case: Off-Contract Order Spotter (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Buyer at OmniConnect. Use case: Off-Contract Order Spotter (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Buyer at OmniConnect. Use case: Off-Contract Order Spotter (AIU-OCN-04). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Buyer at OmniConnect. Use case: Off-Contract Order Spotter (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Buyer at OmniConnect. Use case: Off-Contract Order Spotter (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-OCN-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (OCN-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-OCN-021 Explain

```
Role: you assist the Receiving Lead at OmniConnect. Use case: Overdue Receipt Reminder (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Receiving Lead at OmniConnect. Use case: Overdue Receipt Reminder (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the content services invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Receiving Lead at OmniConnect. Use case: Overdue Receipt Reminder (AIU-OCN-05). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Receiving Lead at OmniConnect. Use case: Overdue Receipt Reminder (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Receiving Lead at OmniConnect. Use case: Overdue Receipt Reminder (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-OCN-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (OCN-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-OCN-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniConnect. Use case: Invoice Data Extractor (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniConnect. Use case: Invoice Data Extractor (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network maintenance requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniConnect. Use case: Invoice Data Extractor (AIU-OCN-06). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniConnect. Use case: Invoice Data Extractor (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniConnect. Use case: Invoice Data Extractor (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-OCN-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (OCN-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-OCN-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Duplicate Invoice Detector (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Duplicate Invoice Detector (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Duplicate Invoice Detector (AIU-OCN-07). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Duplicate Invoice Detector (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Duplicate Invoice Detector (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OCN-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (OCN-A02). Suggests who should resolve each invoice exception and why.

### PR-OCN-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniConnect. Use case: Exception Router (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniConnect. Use case: Exception Router (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the content services invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniConnect. Use case: Exception Router (AIU-OCN-08). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniConnect. Use case: Exception Router (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniConnect. Use case: Exception Router (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-OCN-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (OCN-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-OCN-041 Explain

```
Role: you assist the Treasury Analyst at OmniConnect. Use case: Bank Change Alert (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Treasury Analyst at OmniConnect. Use case: Bank Change Alert (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network maintenance requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Treasury Analyst at OmniConnect. Use case: Bank Change Alert (AIU-OCN-09). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniConnect. Use case: Bank Change Alert (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Treasury Analyst at OmniConnect. Use case: Bank Change Alert (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-OCN-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (OCN-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-OCN-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniConnect. Use case: Maverick Spend Finder (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniConnect. Use case: Maverick Spend Finder (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the device purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniConnect. Use case: Maverick Spend Finder (AIU-OCN-10). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniConnect. Use case: Maverick Spend Finder (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniConnect. Use case: Maverick Spend Finder (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-OCN-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (OCN-R11). Lists users who can both create suppliers and approve invoices.

### PR-OCN-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniConnect. Use case: Separation of Duties Checker (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniConnect. Use case: Separation of Duties Checker (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the content services invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Internal Controls Analyst at OmniConnect. Use case: Separation of Duties Checker (AIU-OCN-11). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniConnect. Use case: Separation of Duties Checker (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniConnect. Use case: Separation of Duties Checker (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-OCN-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Payment Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Payment Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network maintenance requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Payment Fairness Auditor (AIU-OCN-12). Check the draft below against work-order links for network maintenance, delivery acceptance for content services and price protection on devices. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Payment Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Payment Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
