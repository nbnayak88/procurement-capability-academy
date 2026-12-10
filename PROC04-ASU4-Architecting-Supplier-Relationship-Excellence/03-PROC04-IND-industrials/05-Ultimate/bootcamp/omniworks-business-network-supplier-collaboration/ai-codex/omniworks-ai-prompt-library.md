# OmniWorks AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OW-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OW-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniWorks. Use case: Enablement Wave Planner (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniWorks. Use case: Enablement Wave Planner (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts forecast. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniWorks. Use case: Enablement Wave Planner (AIU-OW-01). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniWorks. Use case: Enablement Wave Planner (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniWorks. Use case: Enablement Wave Planner (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OW-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OW-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OW-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniWorks. Use case: Confirmation Difference Spotter (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniWorks. Use case: Confirmation Difference Spotter (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract order flow. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Order Exception Owner at OmniWorks. Use case: Confirmation Difference Spotter (AIU-OW-02). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniWorks. Use case: Confirmation Difference Spotter (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniWorks. Use case: Confirmation Difference Spotter (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OW-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OW-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OW-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component call-off schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniWorks. Use case: Late Delivery Predictor (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OW-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OW-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OW-016 Explain

```
Role: you assist the Receiving Lead at OmniWorks. Use case: Ship Notice Matcher (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Receiving Lead at OmniWorks. Use case: Ship Notice Matcher (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts forecast. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Receiving Lead at OmniWorks. Use case: Ship Notice Matcher (AIU-OW-04). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Receiving Lead at OmniWorks. Use case: Ship Notice Matcher (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Receiving Lead at OmniWorks. Use case: Ship Notice Matcher (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OW-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OW-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OW-021 Explain

```
Role: you assist the Service Requester at OmniWorks. Use case: Service Sheet Checker (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Service Requester at OmniWorks. Use case: Service Sheet Checker (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract order flow. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Service Requester at OmniWorks. Use case: Service Sheet Checker (AIU-OW-05). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Service Requester at OmniWorks. Use case: Service Sheet Checker (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Service Requester at OmniWorks. Use case: Service Sheet Checker (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OW-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OW-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OW-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniWorks. Use case: Supplier Support Answerer (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniWorks. Use case: Supplier Support Answerer (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component call-off schedule. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniWorks. Use case: Supplier Support Answerer (AIU-OW-06). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniWorks. Use case: Supplier Support Answerer (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniWorks. Use case: Supplier Support Answerer (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OW-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OW-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OW-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Invoice Rule Explainer (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Invoice Rule Explainer (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Invoice Rule Explainer (AIU-OW-07). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Invoice Rule Explainer (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Invoice Rule Explainer (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OW-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OW-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OW-036 Explain

```
Role: you assist the Materials Planner at OmniWorks. Use case: Capacity Gap Alerter (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Materials Planner at OmniWorks. Use case: Capacity Gap Alerter (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Materials Planner at OmniWorks. Use case: Capacity Gap Alerter (AIU-OW-08). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Materials Planner at OmniWorks. Use case: Capacity Gap Alerter (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Materials Planner at OmniWorks. Use case: Capacity Gap Alerter (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OW-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OW-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OW-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Relationship Review Pack Drafter (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Relationship Review Pack Drafter (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component call-off schedule. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Relationship Review Pack Drafter (AIU-OW-09). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Relationship Review Pack Drafter (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Relationship Review Pack Drafter (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OW-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OW-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OW-046 Explain

```
Role: you assist the Network Integration Architect at OmniWorks. Use case: Network Error Clusterer (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Network Integration Architect at OmniWorks. Use case: Network Error Clusterer (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Network Integration Architect at OmniWorks. Use case: Network Error Clusterer (AIU-OW-10). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniWorks. Use case: Network Error Clusterer (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Network Integration Architect at OmniWorks. Use case: Network Error Clusterer (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OW-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OW-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OW-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniWorks. Use case: Supplier Access Reviewer Assistant (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniWorks. Use case: Supplier Access Reviewer Assistant (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract order flow. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Procurement Security Analyst at OmniWorks. Use case: Supplier Access Reviewer Assistant (AIU-OW-11). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniWorks. Use case: Supplier Access Reviewer Assistant (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniWorks. Use case: Supplier Access Reviewer Assistant (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OW-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component call-off schedule. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Check the draft below against engineering revision on every order, capacity commitment for critical parts and first-article evidence for new parts. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
