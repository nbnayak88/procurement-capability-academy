# OmniForge AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OMF-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OMF-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniForge. Use case: Enablement Wave Planner (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniForge. Use case: Enablement Wave Planner (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight plan. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniForge. Use case: Enablement Wave Planner (AIU-OMF-01). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniForge. Use case: Enablement Wave Planner (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniForge. Use case: Enablement Wave Planner (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OMF-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OMF-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OMF-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniForge. Use case: Confirmation Difference Spotter (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniForge. Use case: Confirmation Difference Spotter (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares order flow. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Order Exception Owner at OmniForge. Use case: Confirmation Difference Spotter (AIU-OMF-02). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniForge. Use case: Confirmation Difference Spotter (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniForge. Use case: Confirmation Difference Spotter (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OMF-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OMF-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OMF-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniForge. Use case: Late Delivery Predictor (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OMF-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OMF-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OMF-016 Explain

```
Role: you assist the Receiving Lead at OmniForge. Use case: Ship Notice Matcher (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Receiving Lead at OmniForge. Use case: Ship Notice Matcher (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight plan. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Receiving Lead at OmniForge. Use case: Ship Notice Matcher (AIU-OMF-04). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Receiving Lead at OmniForge. Use case: Ship Notice Matcher (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Receiving Lead at OmniForge. Use case: Ship Notice Matcher (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OMF-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OMF-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OMF-021 Explain

```
Role: you assist the Service Requester at OmniForge. Use case: Service Sheet Checker (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Service Requester at OmniForge. Use case: Service Sheet Checker (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares order flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Service Requester at OmniForge. Use case: Service Sheet Checker (AIU-OMF-05). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Service Requester at OmniForge. Use case: Service Sheet Checker (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Service Requester at OmniForge. Use case: Service Sheet Checker (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OMF-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OMF-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OMF-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniForge. Use case: Supplier Support Answerer (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniForge. Use case: Supplier Support Answerer (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniForge. Use case: Supplier Support Answerer (AIU-OMF-06). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniForge. Use case: Supplier Support Answerer (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniForge. Use case: Supplier Support Answerer (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OMF-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OMF-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OMF-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Invoice Rule Explainer (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Invoice Rule Explainer (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight plan. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Invoice Rule Explainer (AIU-OMF-07). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Invoice Rule Explainer (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Invoice Rule Explainer (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OMF-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OMF-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OMF-036 Explain

```
Role: you assist the Materials Planner at OmniForge. Use case: Capacity Gap Alerter (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Materials Planner at OmniForge. Use case: Capacity Gap Alerter (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Materials Planner at OmniForge. Use case: Capacity Gap Alerter (AIU-OMF-08). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Materials Planner at OmniForge. Use case: Capacity Gap Alerter (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Materials Planner at OmniForge. Use case: Capacity Gap Alerter (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OMF-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OMF-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OMF-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Relationship Review Pack Drafter (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Relationship Review Pack Drafter (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Relationship Review Pack Drafter (AIU-OMF-09). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Relationship Review Pack Drafter (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Relationship Review Pack Drafter (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OMF-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OMF-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OMF-046 Explain

```
Role: you assist the Network Integration Architect at OmniForge. Use case: Network Error Clusterer (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Network Integration Architect at OmniForge. Use case: Network Error Clusterer (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight plan. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Network Integration Architect at OmniForge. Use case: Network Error Clusterer (AIU-OMF-10). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniForge. Use case: Network Error Clusterer (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Network Integration Architect at OmniForge. Use case: Network Error Clusterer (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OMF-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OMF-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OMF-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniForge. Use case: Supplier Access Reviewer Assistant (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniForge. Use case: Supplier Access Reviewer Assistant (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares order flow. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Procurement Security Analyst at OmniForge. Use case: Supplier Access Reviewer Assistant (AIU-OMF-11). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniForge. Use case: Supplier Access Reviewer Assistant (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniForge. Use case: Supplier Access Reviewer Assistant (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OMF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Check the draft below against delivery schedules agreed with plants, weighbridge evidence for receipts and quality certificates with every batch. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
