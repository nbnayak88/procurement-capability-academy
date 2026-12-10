# OmniHealth AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (OHS-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-OHS-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniHealth. Use case: Guided Buying Assistant (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniHealth. Use case: Guided Buying Assistant (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment service orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniHealth. Use case: Guided Buying Assistant (AIU-OHS-01). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniHealth. Use case: Guided Buying Assistant (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniHealth. Use case: Guided Buying Assistant (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-OHS-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (OHS-R02). Compares catalogue prices with contract prices and lists differences.

### PR-OHS-006 Explain

```
Role: you assist the Catalogue Manager at OmniHealth. Use case: Catalogue Price Checker (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Catalogue Manager at OmniHealth. Use case: Catalogue Price Checker (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Catalogue Manager at OmniHealth. Use case: Catalogue Price Checker (AIU-OHS-02). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniHealth. Use case: Catalogue Price Checker (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Catalogue Manager at OmniHealth. Use case: Catalogue Price Checker (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-OHS-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (OHS-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-OHS-011 Explain

```
Role: you assist the Cost Centre Approver at OmniHealth. Use case: Approval Pack Summariser (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Cost Centre Approver at OmniHealth. Use case: Approval Pack Summariser (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the ward consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Cost Centre Approver at OmniHealth. Use case: Approval Pack Summariser (AIU-OHS-03). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniHealth. Use case: Approval Pack Summariser (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniHealth. Use case: Approval Pack Summariser (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-OHS-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (OHS-R05). Flags orders whose price or supplier differs from the contract.

### PR-OHS-016 Explain

```
Role: you assist the Buyer at OmniHealth. Use case: Off-Contract Order Spotter (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Buyer at OmniHealth. Use case: Off-Contract Order Spotter (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment service orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Buyer at OmniHealth. Use case: Off-Contract Order Spotter (AIU-OHS-04). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Buyer at OmniHealth. Use case: Off-Contract Order Spotter (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Buyer at OmniHealth. Use case: Off-Contract Order Spotter (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-OHS-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (OHS-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-OHS-021 Explain

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Overdue Receipt Reminder (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Overdue Receipt Reminder (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Overdue Receipt Reminder (AIU-OHS-05). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Overdue Receipt Reminder (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Overdue Receipt Reminder (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-OHS-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (OHS-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-OHS-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniHealth. Use case: Invoice Data Extractor (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniHealth. Use case: Invoice Data Extractor (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the ward consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniHealth. Use case: Invoice Data Extractor (AIU-OHS-06). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniHealth. Use case: Invoice Data Extractor (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniHealth. Use case: Invoice Data Extractor (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-OHS-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (OHS-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-OHS-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Duplicate Invoice Detector (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Duplicate Invoice Detector (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment service orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Duplicate Invoice Detector (AIU-OHS-07). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Duplicate Invoice Detector (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Duplicate Invoice Detector (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OHS-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (OHS-A02). Suggests who should resolve each invoice exception and why.

### PR-OHS-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniHealth. Use case: Exception Router (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniHealth. Use case: Exception Router (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniHealth. Use case: Exception Router (AIU-OHS-08). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniHealth. Use case: Exception Router (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniHealth. Use case: Exception Router (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-OHS-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (OHS-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-OHS-041 Explain

```
Role: you assist the Treasury Analyst at OmniHealth. Use case: Bank Change Alert (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Treasury Analyst at OmniHealth. Use case: Bank Change Alert (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the ward consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Treasury Analyst at OmniHealth. Use case: Bank Change Alert (AIU-OHS-09). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniHealth. Use case: Bank Change Alert (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Treasury Analyst at OmniHealth. Use case: Bank Change Alert (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-OHS-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (OHS-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-OHS-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniHealth. Use case: Maverick Spend Finder (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniHealth. Use case: Maverick Spend Finder (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the equipment service orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniHealth. Use case: Maverick Spend Finder (AIU-OHS-10). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniHealth. Use case: Maverick Spend Finder (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniHealth. Use case: Maverick Spend Finder (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-OHS-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (OHS-R11). Lists users who can both create suppliers and approve invoices.

### PR-OHS-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniHealth. Use case: Separation of Duties Checker (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniHealth. Use case: Separation of Duties Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Internal Controls Analyst at OmniHealth. Use case: Separation of Duties Checker (AIU-OHS-11). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniHealth. Use case: Separation of Duties Checker (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniHealth. Use case: Separation of Duties Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-OHS-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Payment Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Payment Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the ward consumables requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Payment Fairness Auditor (AIU-OHS-12). Check the draft below against implant usage records before payment, group purchasing contract prices and clinical approval for new items. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Payment Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Payment Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
