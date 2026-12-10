# OmniVerse AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (OVE-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-OVE-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniVerse. Use case: Guided Buying Assistant (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniVerse. Use case: Guided Buying Assistant (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the turnaround purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniVerse. Use case: Guided Buying Assistant (AIU-OVE-01). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniVerse. Use case: Guided Buying Assistant (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniVerse. Use case: Guided Buying Assistant (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-OVE-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (OVE-R02). Compares catalogue prices with contract prices and lists differences.

### PR-OVE-006 Explain

```
Role: you assist the Catalogue Manager at OmniVerse. Use case: Catalogue Price Checker (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the Catalogue Manager at OmniVerse. Use case: Catalogue Price Checker (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the field services invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the Catalogue Manager at OmniVerse. Use case: Catalogue Price Checker (AIU-OVE-02). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniVerse. Use case: Catalogue Price Checker (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the Catalogue Manager at OmniVerse. Use case: Catalogue Price Checker (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-OVE-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (OVE-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-OVE-011 Explain

```
Role: you assist the Cost Centre Approver at OmniVerse. Use case: Approval Pack Summariser (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Cost Centre Approver at OmniVerse. Use case: Approval Pack Summariser (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the maintenance spares requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Cost Centre Approver at OmniVerse. Use case: Approval Pack Summariser (AIU-OVE-03). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniVerse. Use case: Approval Pack Summariser (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniVerse. Use case: Approval Pack Summariser (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-OVE-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (OVE-R05). Flags orders whose price or supplier differs from the contract.

### PR-OVE-016 Explain

```
Role: you assist the Buyer at OmniVerse. Use case: Off-Contract Order Spotter (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Buyer at OmniVerse. Use case: Off-Contract Order Spotter (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the turnaround purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Buyer at OmniVerse. Use case: Off-Contract Order Spotter (AIU-OVE-04). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Buyer at OmniVerse. Use case: Off-Contract Order Spotter (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Buyer at OmniVerse. Use case: Off-Contract Order Spotter (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-OVE-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (OVE-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-OVE-021 Explain

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Overdue Receipt Reminder (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Overdue Receipt Reminder (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the field services invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Overdue Receipt Reminder (AIU-OVE-05). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Overdue Receipt Reminder (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Overdue Receipt Reminder (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-OVE-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (OVE-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-OVE-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniVerse. Use case: Invoice Data Extractor (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniVerse. Use case: Invoice Data Extractor (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the maintenance spares requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniVerse. Use case: Invoice Data Extractor (AIU-OVE-06). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniVerse. Use case: Invoice Data Extractor (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniVerse. Use case: Invoice Data Extractor (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-OVE-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (OVE-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-OVE-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Duplicate Invoice Detector (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Duplicate Invoice Detector (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the turnaround purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Duplicate Invoice Detector (AIU-OVE-07). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Duplicate Invoice Detector (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Duplicate Invoice Detector (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OVE-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (OVE-A02). Suggests who should resolve each invoice exception and why.

### PR-OVE-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniVerse. Use case: Exception Router (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniVerse. Use case: Exception Router (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the field services invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniVerse. Use case: Exception Router (AIU-OVE-08). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniVerse. Use case: Exception Router (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniVerse. Use case: Exception Router (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-OVE-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (OVE-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-OVE-041 Explain

```
Role: you assist the Treasury Analyst at OmniVerse. Use case: Bank Change Alert (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Treasury Analyst at OmniVerse. Use case: Bank Change Alert (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the maintenance spares requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Treasury Analyst at OmniVerse. Use case: Bank Change Alert (AIU-OVE-09). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniVerse. Use case: Bank Change Alert (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Treasury Analyst at OmniVerse. Use case: Bank Change Alert (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-OVE-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (OVE-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-OVE-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniVerse. Use case: Maverick Spend Finder (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniVerse. Use case: Maverick Spend Finder (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the turnaround purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniVerse. Use case: Maverick Spend Finder (AIU-OVE-10). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniVerse. Use case: Maverick Spend Finder (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniVerse. Use case: Maverick Spend Finder (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-OVE-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (OVE-R11). Lists users who can both create suppliers and approve invoices.

### PR-OVE-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniVerse. Use case: Separation of Duties Checker (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniVerse. Use case: Separation of Duties Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the field services invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Internal Controls Analyst at OmniVerse. Use case: Separation of Duties Checker (AIU-OVE-11). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniVerse. Use case: Separation of Duties Checker (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniVerse. Use case: Separation of Duties Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-OVE-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Payment Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Payment Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the maintenance spares requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Payment Fairness Auditor (AIU-OVE-12). Check the draft below against work-order links on every maintenance request, field tickets for every service invoice and sanctions screening before payment. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Payment Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Payment Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
