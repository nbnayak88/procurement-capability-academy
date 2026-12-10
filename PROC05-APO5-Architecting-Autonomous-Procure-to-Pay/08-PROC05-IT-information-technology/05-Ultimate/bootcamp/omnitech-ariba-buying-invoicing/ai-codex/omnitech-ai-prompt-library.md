# OmniTech AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (OTS-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-OTS-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniTech. Use case: Guided Buying Assistant (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniTech. Use case: Guided Buying Assistant (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the hardware purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniTech. Use case: Guided Buying Assistant (AIU-OTS-01). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniTech. Use case: Guided Buying Assistant (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniTech. Use case: Guided Buying Assistant (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-OTS-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (OTS-R02). Compares catalogue prices with contract prices and lists differences.

### PR-OTS-006 Explain

```
Role: you assist the Catalogue Manager at OmniTech. Use case: Catalogue Price Checker (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the Catalogue Manager at OmniTech. Use case: Catalogue Price Checker (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the Catalogue Manager at OmniTech. Use case: Catalogue Price Checker (AIU-OTS-02). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniTech. Use case: Catalogue Price Checker (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the Catalogue Manager at OmniTech. Use case: Catalogue Price Checker (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-OTS-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (OTS-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-OTS-011 Explain

```
Role: you assist the Cost Centre Approver at OmniTech. Use case: Approval Pack Summariser (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Cost Centre Approver at OmniTech. Use case: Approval Pack Summariser (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Cost Centre Approver at OmniTech. Use case: Approval Pack Summariser (AIU-OTS-03). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniTech. Use case: Approval Pack Summariser (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniTech. Use case: Approval Pack Summariser (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-OTS-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (OTS-R05). Flags orders whose price or supplier differs from the contract.

### PR-OTS-016 Explain

```
Role: you assist the Buyer at OmniTech. Use case: Off-Contract Order Spotter (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Buyer at OmniTech. Use case: Off-Contract Order Spotter (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the hardware purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Buyer at OmniTech. Use case: Off-Contract Order Spotter (AIU-OTS-04). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Buyer at OmniTech. Use case: Off-Contract Order Spotter (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Buyer at OmniTech. Use case: Off-Contract Order Spotter (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-OTS-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (OTS-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-OTS-021 Explain

```
Role: you assist the Receiving Lead at OmniTech. Use case: Overdue Receipt Reminder (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Receiving Lead at OmniTech. Use case: Overdue Receipt Reminder (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Receiving Lead at OmniTech. Use case: Overdue Receipt Reminder (AIU-OTS-05). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Receiving Lead at OmniTech. Use case: Overdue Receipt Reminder (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Receiving Lead at OmniTech. Use case: Overdue Receipt Reminder (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-OTS-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (OTS-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-OTS-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniTech. Use case: Invoice Data Extractor (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniTech. Use case: Invoice Data Extractor (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniTech. Use case: Invoice Data Extractor (AIU-OTS-06). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniTech. Use case: Invoice Data Extractor (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniTech. Use case: Invoice Data Extractor (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-OTS-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (OTS-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-OTS-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Duplicate Invoice Detector (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Duplicate Invoice Detector (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the hardware purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Duplicate Invoice Detector (AIU-OTS-07). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Duplicate Invoice Detector (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Duplicate Invoice Detector (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OTS-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (OTS-A02). Suggests who should resolve each invoice exception and why.

### PR-OTS-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniTech. Use case: Exception Router (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniTech. Use case: Exception Router (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniTech. Use case: Exception Router (AIU-OTS-08). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniTech. Use case: Exception Router (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniTech. Use case: Exception Router (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-OTS-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (OTS-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-OTS-041 Explain

```
Role: you assist the Treasury Analyst at OmniTech. Use case: Bank Change Alert (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Treasury Analyst at OmniTech. Use case: Bank Change Alert (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Treasury Analyst at OmniTech. Use case: Bank Change Alert (AIU-OTS-09). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniTech. Use case: Bank Change Alert (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Treasury Analyst at OmniTech. Use case: Bank Change Alert (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-OTS-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (OTS-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-OTS-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniTech. Use case: Maverick Spend Finder (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniTech. Use case: Maverick Spend Finder (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the hardware purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniTech. Use case: Maverick Spend Finder (AIU-OTS-10). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniTech. Use case: Maverick Spend Finder (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniTech. Use case: Maverick Spend Finder (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-OTS-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (OTS-R11). Lists users who can both create suppliers and approve invoices.

### PR-OTS-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniTech. Use case: Separation of Duties Checker (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniTech. Use case: Separation of Duties Checker (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Internal Controls Analyst at OmniTech. Use case: Separation of Duties Checker (AIU-OTS-11). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniTech. Use case: Separation of Duties Checker (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniTech. Use case: Separation of Duties Checker (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-OTS-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Payment Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Payment Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the software requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Payment Fairness Auditor (AIU-OTS-12). Check the draft below against licence approval by the software owner, timesheet approval before contractor payment and budget checks on cloud spend. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Payment Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Payment Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
