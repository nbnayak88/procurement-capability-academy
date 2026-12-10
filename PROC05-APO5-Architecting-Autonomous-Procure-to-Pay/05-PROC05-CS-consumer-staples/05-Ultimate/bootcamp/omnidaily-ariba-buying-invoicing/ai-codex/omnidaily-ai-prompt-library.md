# OmniDaily AI prompt library (PROC05)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Guided Buying Assistant (Draft)

Owner: AI Requester Assistant Reviewer (ODG-A03). Answers requester questions on which channel and item to use, citing the policy.

### PR-ODG-001 Explain

```
Role: you assist the AI Requester Assistant Reviewer at OmniDaily. Use case: Guided Buying Assistant (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the AI Requester Assistant Reviewer at OmniDaily. Use case: Guided Buying Assistant (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the AI Requester Assistant Reviewer at OmniDaily. Use case: Guided Buying Assistant (AIU-ODG-01). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the AI Requester Assistant Reviewer at OmniDaily. Use case: Guided Buying Assistant (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the AI Requester Assistant Reviewer at OmniDaily. Use case: Guided Buying Assistant (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: raise a request for someone. The requester decides and submits.

Human check: AI Requester Assistant Reviewer reviews the output before any use.

## AIU-ODG-02 Catalogue Price Checker (Monitor)

Owner: Catalogue Manager (ODG-R02). Compares catalogue prices with contract prices and lists differences.

### PR-ODG-006 Explain

```
Role: you assist the Catalogue Manager at OmniDaily. Use case: Catalogue Price Checker (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the Catalogue Manager at OmniDaily. Use case: Catalogue Price Checker (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoices. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the Catalogue Manager at OmniDaily. Use case: Catalogue Price Checker (AIU-ODG-02). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the Catalogue Manager at OmniDaily. Use case: Catalogue Price Checker (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the Catalogue Manager at OmniDaily. Use case: Catalogue Price Checker (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The catalogue manager decides.

Human check: Catalogue Manager reviews the output before any use.

## AIU-ODG-03 Approval Pack Summariser (Draft)

Owner: Cost Centre Approver (ODG-R04). Summarises a request with budget, contract and policy facts for the approver.

### PR-ODG-011 Explain

```
Role: you assist the Cost Centre Approver at OmniDaily. Use case: Approval Pack Summariser (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Cost Centre Approver at OmniDaily. Use case: Approval Pack Summariser (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the packaging requests. Mark anything you are unsure of.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Cost Centre Approver at OmniDaily. Use case: Approval Pack Summariser (AIU-ODG-03). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Cost Centre Approver at OmniDaily. Use case: Approval Pack Summariser (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Cost Centre Approver at OmniDaily. Use case: Approval Pack Summariser (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a request. The approver decides.

Human check: Cost Centre Approver reviews the output before any use.

## AIU-ODG-04 Off-Contract Order Spotter (Monitor)

Owner: Buyer (ODG-R05). Flags orders whose price or supplier differs from the contract.

### PR-ODG-016 Explain

```
Role: you assist the Buyer at OmniDaily. Use case: Off-Contract Order Spotter (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Buyer at OmniDaily. Use case: Off-Contract Order Spotter (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Buyer at OmniDaily. Use case: Off-Contract Order Spotter (AIU-ODG-04). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Buyer at OmniDaily. Use case: Off-Contract Order Spotter (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Buyer at OmniDaily. Use case: Off-Contract Order Spotter (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: Buyer reviews the output before any use.

## AIU-ODG-05 Overdue Receipt Reminder (Monitor)

Owner: Receiving Lead (ODG-R06). Lists orders past their delivery date with no receipt and drafts a reminder.

### PR-ODG-021 Explain

```
Role: you assist the Receiving Lead at OmniDaily. Use case: Overdue Receipt Reminder (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Receiving Lead at OmniDaily. Use case: Overdue Receipt Reminder (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoices. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Receiving Lead at OmniDaily. Use case: Overdue Receipt Reminder (AIU-ODG-05). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Receiving Lead at OmniDaily. Use case: Overdue Receipt Reminder (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Receiving Lead at OmniDaily. Use case: Overdue Receipt Reminder (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. The requester confirms receipt.

Human check: Receiving Lead reviews the output before any use.

## AIU-ODG-06 Invoice Data Extractor (Recommend)

Owner: AI Invoice Capture Owner (ODG-A01). Reads invoice fields from documents with a confidence score for each field.

### PR-ODG-026 Explain

```
Role: you assist the AI Invoice Capture Owner at OmniDaily. Use case: Invoice Data Extractor (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the AI Invoice Capture Owner at OmniDaily. Use case: Invoice Data Extractor (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the packaging requests. Mark anything you are unsure of.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the AI Invoice Capture Owner at OmniDaily. Use case: Invoice Data Extractor (AIU-ODG-06). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the AI Invoice Capture Owner at OmniDaily. Use case: Invoice Data Extractor (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the AI Invoice Capture Owner at OmniDaily. Use case: Invoice Data Extractor (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post an invoice. Low-confidence fields go to a person.

Human check: AI Invoice Capture Owner reviews the output before any use.

## AIU-ODG-07 Duplicate Invoice Detector (Monitor)

Owner: Accounts Payable Lead (ODG-R07). Flags likely duplicate invoices by supplier, amount, date and reference.

### PR-ODG-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Duplicate Invoice Detector (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Duplicate Invoice Detector (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Duplicate Invoice Detector (AIU-ODG-07). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Duplicate Invoice Detector (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniDaily. Use case: Duplicate Invoice Detector (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: reject an invoice. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-ODG-08 Exception Router (Recommend)

Owner: AI Exception Routing Steward (ODG-A02). Suggests who should resolve each invoice exception and why.

### PR-ODG-036 Explain

```
Role: you assist the AI Exception Routing Steward at OmniDaily. Use case: Exception Router (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the AI Exception Routing Steward at OmniDaily. Use case: Exception Router (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoices. Mark anything you are unsure of.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the AI Exception Routing Steward at OmniDaily. Use case: Exception Router (AIU-ODG-08). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the AI Exception Routing Steward at OmniDaily. Use case: Exception Router (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the AI Exception Routing Steward at OmniDaily. Use case: Exception Router (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: resolve an exception. The named owner resolves it.

Human check: AI Exception Routing Steward reviews the output before any use.

## AIU-ODG-09 Bank Change Alert (Monitor)

Owner: Treasury Analyst (ODG-R08). Flags invoices for suppliers whose bank details changed recently.

### PR-ODG-041 Explain

```
Role: you assist the Treasury Analyst at OmniDaily. Use case: Bank Change Alert (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Treasury Analyst at OmniDaily. Use case: Bank Change Alert (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the packaging requests. Mark anything you are unsure of.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Treasury Analyst at OmniDaily. Use case: Bank Change Alert (AIU-ODG-09). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Treasury Analyst at OmniDaily. Use case: Bank Change Alert (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Treasury Analyst at OmniDaily. Use case: Bank Change Alert (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: release a payment. Treasury verifies and releases.

Human check: Treasury Analyst reviews the output before any use.

## AIU-ODG-10 Maverick Spend Finder (Recommend)

Owner: Procure-to-Pay Process Owner (ODG-R01). Finds buying outside agreed channels and suggests the right channel.

### PR-ODG-046 Explain

```
Role: you assist the Procure-to-Pay Process Owner at OmniDaily. Use case: Maverick Spend Finder (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Procure-to-Pay Process Owner at OmniDaily. Use case: Maverick Spend Finder (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the logistics purchase orders. Mark anything you are unsure of.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Procure-to-Pay Process Owner at OmniDaily. Use case: Maverick Spend Finder (AIU-ODG-10). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Procure-to-Pay Process Owner at OmniDaily. Use case: Maverick Spend Finder (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Procure-to-Pay Process Owner at OmniDaily. Use case: Maverick Spend Finder (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a requester. The process owner decides.

Human check: Procure-to-Pay Process Owner reviews the output before any use.

## AIU-ODG-11 Separation of Duties Checker (Monitor)

Owner: Internal Controls Analyst (ODG-R11). Lists users who can both create suppliers and approve invoices.

### PR-ODG-051 Explain

```
Role: you assist the Internal Controls Analyst at OmniDaily. Use case: Separation of Duties Checker (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Internal Controls Analyst at OmniDaily. Use case: Separation of Duties Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer invoices. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Internal Controls Analyst at OmniDaily. Use case: Separation of Duties Checker (AIU-ODG-11). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Internal Controls Analyst at OmniDaily. Use case: Separation of Duties Checker (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Internal Controls Analyst at OmniDaily. Use case: Separation of Duties Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Internal Controls Analyst reviews the output before any use.

## AIU-ODG-12 Payment Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether small suppliers' invoices wait longer in exceptions.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Payment Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Payment Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the packaging requests. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Payment Fairness Auditor (AIU-ODG-12). Check the draft below against batch acceptance before co-packer payment, surcharge rules in logistics contracts and plant approval limits. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Payment Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Payment Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
