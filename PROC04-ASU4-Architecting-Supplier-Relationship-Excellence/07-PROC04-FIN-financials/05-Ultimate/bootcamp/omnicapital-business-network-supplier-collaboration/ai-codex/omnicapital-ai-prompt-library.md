# OmniCapital AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OCF-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OCF-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniCapital. Use case: Enablement Wave Planner (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniCapital. Use case: Enablement Wave Planner (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services schedule. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniCapital. Use case: Enablement Wave Planner (AIU-OCF-01). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniCapital. Use case: Enablement Wave Planner (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniCapital. Use case: Enablement Wave Planner (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OCF-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OCF-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OCF-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniCapital. Use case: Confirmation Difference Spotter (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniCapital. Use case: Confirmation Difference Spotter (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing service sheets. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Order Exception Owner at OmniCapital. Use case: Confirmation Difference Spotter (AIU-OCF-02). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniCapital. Use case: Confirmation Difference Spotter (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniCapital. Use case: Confirmation Difference Spotter (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OCF-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OCF-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OCF-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services order flow. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniCapital. Use case: Late Delivery Predictor (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OCF-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OCF-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OCF-016 Explain

```
Role: you assist the Receiving Lead at OmniCapital. Use case: Ship Notice Matcher (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Receiving Lead at OmniCapital. Use case: Ship Notice Matcher (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services schedule. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Receiving Lead at OmniCapital. Use case: Ship Notice Matcher (AIU-OCF-04). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Receiving Lead at OmniCapital. Use case: Ship Notice Matcher (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Receiving Lead at OmniCapital. Use case: Ship Notice Matcher (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OCF-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OCF-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OCF-021 Explain

```
Role: you assist the Service Requester at OmniCapital. Use case: Service Sheet Checker (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Service Requester at OmniCapital. Use case: Service Sheet Checker (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing service sheets. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Service Requester at OmniCapital. Use case: Service Sheet Checker (AIU-OCF-05). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Service Requester at OmniCapital. Use case: Service Sheet Checker (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Service Requester at OmniCapital. Use case: Service Sheet Checker (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OCF-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OCF-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OCF-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniCapital. Use case: Supplier Support Answerer (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniCapital. Use case: Supplier Support Answerer (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services order flow. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniCapital. Use case: Supplier Support Answerer (AIU-OCF-06). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniCapital. Use case: Supplier Support Answerer (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniCapital. Use case: Supplier Support Answerer (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OCF-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OCF-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OCF-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Invoice Rule Explainer (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Invoice Rule Explainer (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Invoice Rule Explainer (AIU-OCF-07). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Invoice Rule Explainer (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Invoice Rule Explainer (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OCF-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OCF-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OCF-036 Explain

```
Role: you assist the Materials Planner at OmniCapital. Use case: Capacity Gap Alerter (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Materials Planner at OmniCapital. Use case: Capacity Gap Alerter (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing service sheets. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Materials Planner at OmniCapital. Use case: Capacity Gap Alerter (AIU-OCF-08). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Materials Planner at OmniCapital. Use case: Capacity Gap Alerter (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Materials Planner at OmniCapital. Use case: Capacity Gap Alerter (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OCF-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OCF-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OCF-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Relationship Review Pack Drafter (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Relationship Review Pack Drafter (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services order flow. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Relationship Review Pack Drafter (AIU-OCF-09). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Relationship Review Pack Drafter (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Relationship Review Pack Drafter (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OCF-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OCF-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OCF-046 Explain

```
Role: you assist the Network Integration Architect at OmniCapital. Use case: Network Error Clusterer (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Network Integration Architect at OmniCapital. Use case: Network Error Clusterer (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Network Integration Architect at OmniCapital. Use case: Network Error Clusterer (AIU-OCF-10). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniCapital. Use case: Network Error Clusterer (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Network Integration Architect at OmniCapital. Use case: Network Error Clusterer (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OCF-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OCF-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OCF-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniCapital. Use case: Supplier Access Reviewer Assistant (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniCapital. Use case: Supplier Access Reviewer Assistant (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the outsourcing service sheets. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Procurement Security Analyst at OmniCapital. Use case: Supplier Access Reviewer Assistant (AIU-OCF-11). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniCapital. Use case: Supplier Access Reviewer Assistant (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniCapital. Use case: Supplier Access Reviewer Assistant (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OCF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology services order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Check the draft below against service level evidence with service sheets, data access controls for supplier users and four-eyes approval. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
