# OmniForge AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (OMF-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-OMF-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniForge. Use case: Guided Buying Assistant (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniForge. Use case: Guided Buying Assistant (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the maintenance service orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniForge. Use case: Guided Buying Assistant (AIU-OMF-01). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniForge. Use case: Guided Buying Assistant (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniForge. Use case: Guided Buying Assistant (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-OMF-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (OMF-R02). Compares catalogue prices with contract prices and lists differences.

### PR-OMF-006 Explain

```
Role: you assist the Catalogue Manager at OmniForge. Use case: Catalogue Price Checker (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Catalogue Manager at OmniForge. Use case: Catalogue Price Checker (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Catalogue Manager at OmniForge. Use case: Catalogue Price Checker (AIU-OMF-02). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniForge. Use case: Catalogue Price Checker (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Catalogue Manager at OmniForge. Use case: Catalogue Price Checker (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-OMF-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (OMF-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-OMF-011 Explain

```
Role: you assist the Cost Centre Approver at OmniForge. Use case: Approval Pack Summariser (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Cost Centre Approver at OmniForge. Use case: Approval Pack Summariser (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the plant consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Cost Centre Approver at OmniForge. Use case: Approval Pack Summariser (AIU-OMF-03). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniForge. Use case: Approval Pack Summariser (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniForge. Use case: Approval Pack Summariser (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-OMF-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (OMF-R05). Flags orders whose price or supplier differs from the contract.

### PR-OMF-016 Explain

```
Role: you assist the Buyer at OmniForge. Use case: Off-Contract Order Spotter (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Buyer at OmniForge. Use case: Off-Contract Order Spotter (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the maintenance service orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Buyer at OmniForge. Use case: Off-Contract Order Spotter (AIU-OMF-04). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Buyer at OmniForge. Use case: Off-Contract Order Spotter (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Buyer at OmniForge. Use case: Off-Contract Order Spotter (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-OMF-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (OMF-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-OMF-021 Explain

```
Role: you assist the Receiving Lead at OmniForge. Use case: Overdue Receipt Reminder (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Receiving Lead at OmniForge. Use case: Overdue Receipt Reminder (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Receiving Lead at OmniForge. Use case: Overdue Receipt Reminder (AIU-OMF-05). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Receiving Lead at OmniForge. Use case: Overdue Receipt Reminder (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Receiving Lead at OmniForge. Use case: Overdue Receipt Reminder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-OMF-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (OMF-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-OMF-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniForge. Use case: Invoice Data Extractor (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniForge. Use case: Invoice Data Extractor (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the plant consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniForge. Use case: Invoice Data Extractor (AIU-OMF-06). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniForge. Use case: Invoice Data Extractor (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniForge. Use case: Invoice Data Extractor (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-OMF-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (OMF-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-OMF-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Duplicate Invoice Detector (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Duplicate Invoice Detector (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the maintenance service orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Duplicate Invoice Detector (AIU-OMF-07). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Duplicate Invoice Detector (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Duplicate Invoice Detector (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OMF-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (OMF-A02). Suggests who should resolve each invoice exception and why.

### PR-OMF-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniForge. Use case: Exception Router (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniForge. Use case: Exception Router (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniForge. Use case: Exception Router (AIU-OMF-08). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniForge. Use case: Exception Router (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniForge. Use case: Exception Router (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-OMF-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (OMF-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-OMF-041 Explain

```
Role: you assist the Treasury Analyst at OmniForge. Use case: Bank Change Alert (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Treasury Analyst at OmniForge. Use case: Bank Change Alert (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the plant consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Treasury Analyst at OmniForge. Use case: Bank Change Alert (AIU-OMF-09). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniForge. Use case: Bank Change Alert (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Treasury Analyst at OmniForge. Use case: Bank Change Alert (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-OMF-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (OMF-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-OMF-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniForge. Use case: Maverick Spend Finder (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniForge. Use case: Maverick Spend Finder (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the maintenance service orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniForge. Use case: Maverick Spend Finder (AIU-OMF-10). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniForge. Use case: Maverick Spend Finder (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniForge. Use case: Maverick Spend Finder (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-OMF-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (OMF-R11). Lists users who can both create suppliers and approve invoices.

### PR-OMF-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniForge. Use case: Separation of Duties Checker (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniForge. Use case: Separation of Duties Checker (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Internal Controls Analyst at OmniForge. Use case: Separation of Duties Checker (AIU-OMF-11). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniForge. Use case: Separation of Duties Checker (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniForge. Use case: Separation of Duties Checker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-OMF-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Payment Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Payment Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the plant consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Payment Fairness Auditor (AIU-OMF-12). Check the draft below against weighbridge evidence for freight invoices, index-linked price checks and plant-level approval limits. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Payment Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Payment Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
