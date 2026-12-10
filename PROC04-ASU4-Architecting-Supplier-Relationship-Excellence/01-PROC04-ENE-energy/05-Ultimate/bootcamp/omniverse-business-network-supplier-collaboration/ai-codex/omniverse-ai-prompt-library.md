# OmniVerse AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OVE-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OVE-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniVerse. Use case: Enablement Wave Planner (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniVerse. Use case: Enablement Wave Planner (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the drilling consumables forecast. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniVerse. Use case: Enablement Wave Planner (AIU-OVE-01). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniVerse. Use case: Enablement Wave Planner (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniVerse. Use case: Enablement Wave Planner (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OVE-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OVE-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OVE-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniVerse. Use case: Confirmation Difference Spotter (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniVerse. Use case: Confirmation Difference Spotter (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround materials delivery plan. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Order Exception Owner at OmniVerse. Use case: Confirmation Difference Spotter (AIU-OVE-02). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniVerse. Use case: Confirmation Difference Spotter (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniVerse. Use case: Confirmation Difference Spotter (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OVE-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OVE-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OVE-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services order flow. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniVerse. Use case: Late Delivery Predictor (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OVE-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OVE-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OVE-016 Explain

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Ship Notice Matcher (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Ship Notice Matcher (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the drilling consumables forecast. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Ship Notice Matcher (AIU-OVE-04). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Ship Notice Matcher (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Receiving Lead at OmniVerse. Use case: Ship Notice Matcher (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OVE-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OVE-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OVE-021 Explain

```
Role: you assist the Service Requester at OmniVerse. Use case: Service Sheet Checker (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Service Requester at OmniVerse. Use case: Service Sheet Checker (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround materials delivery plan. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Service Requester at OmniVerse. Use case: Service Sheet Checker (AIU-OVE-05). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Service Requester at OmniVerse. Use case: Service Sheet Checker (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Service Requester at OmniVerse. Use case: Service Sheet Checker (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OVE-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OVE-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OVE-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniVerse. Use case: Supplier Support Answerer (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniVerse. Use case: Supplier Support Answerer (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services order flow. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniVerse. Use case: Supplier Support Answerer (AIU-OVE-06). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniVerse. Use case: Supplier Support Answerer (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniVerse. Use case: Supplier Support Answerer (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OVE-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OVE-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OVE-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Invoice Rule Explainer (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Invoice Rule Explainer (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the drilling consumables forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Invoice Rule Explainer (AIU-OVE-07). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Invoice Rule Explainer (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniVerse. Use case: Invoice Rule Explainer (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OVE-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OVE-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OVE-036 Explain

```
Role: you assist the Materials Planner at OmniVerse. Use case: Capacity Gap Alerter (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Materials Planner at OmniVerse. Use case: Capacity Gap Alerter (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround materials delivery plan. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Materials Planner at OmniVerse. Use case: Capacity Gap Alerter (AIU-OVE-08). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Materials Planner at OmniVerse. Use case: Capacity Gap Alerter (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Materials Planner at OmniVerse. Use case: Capacity Gap Alerter (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OVE-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OVE-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OVE-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Relationship Review Pack Drafter (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Relationship Review Pack Drafter (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services order flow. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Relationship Review Pack Drafter (AIU-OVE-09). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Relationship Review Pack Drafter (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniVerse. Use case: Relationship Review Pack Drafter (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OVE-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OVE-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OVE-046 Explain

```
Role: you assist the Network Integration Architect at OmniVerse. Use case: Network Error Clusterer (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Network Integration Architect at OmniVerse. Use case: Network Error Clusterer (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the drilling consumables forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Network Integration Architect at OmniVerse. Use case: Network Error Clusterer (AIU-OVE-10). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniVerse. Use case: Network Error Clusterer (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Network Integration Architect at OmniVerse. Use case: Network Error Clusterer (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OVE-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OVE-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OVE-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniVerse. Use case: Supplier Access Reviewer Assistant (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniVerse. Use case: Supplier Access Reviewer Assistant (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround materials delivery plan. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Procurement Security Analyst at OmniVerse. Use case: Supplier Access Reviewer Assistant (AIU-OVE-11). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniVerse. Use case: Supplier Access Reviewer Assistant (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniVerse. Use case: Supplier Access Reviewer Assistant (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OVE-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Check the draft below against sanctions checks on shipping routes, safety documents with every delivery and joint-venture visibility of orders. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
