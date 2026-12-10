# OmniSpace AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OSP-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OSP-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniSpace. Use case: Enablement Wave Planner (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniSpace. Use case: Enablement Wave Planner (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out order flow. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniSpace. Use case: Enablement Wave Planner (AIU-OSP-01). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniSpace. Use case: Enablement Wave Planner (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniSpace. Use case: Enablement Wave Planner (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OSP-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OSP-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OSP-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniSpace. Use case: Confirmation Difference Spotter (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniSpace. Use case: Confirmation Difference Spotter (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities service sheets. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Order Exception Owner at OmniSpace. Use case: Confirmation Difference Spotter (AIU-OSP-02). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniSpace. Use case: Confirmation Difference Spotter (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniSpace. Use case: Confirmation Difference Spotter (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OSP-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OSP-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OSP-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniSpace. Use case: Late Delivery Predictor (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OSP-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OSP-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OSP-016 Explain

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Ship Notice Matcher (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Ship Notice Matcher (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out order flow. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Ship Notice Matcher (AIU-OSP-04). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Ship Notice Matcher (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Receiving Lead at OmniSpace. Use case: Ship Notice Matcher (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OSP-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OSP-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OSP-021 Explain

```
Role: you assist the Service Requester at OmniSpace. Use case: Service Sheet Checker (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Service Requester at OmniSpace. Use case: Service Sheet Checker (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities service sheets. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Service Requester at OmniSpace. Use case: Service Sheet Checker (AIU-OSP-05). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Service Requester at OmniSpace. Use case: Service Sheet Checker (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Service Requester at OmniSpace. Use case: Service Sheet Checker (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OSP-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OSP-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OSP-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniSpace. Use case: Supplier Support Answerer (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniSpace. Use case: Supplier Support Answerer (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials schedule. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniSpace. Use case: Supplier Support Answerer (AIU-OSP-06). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniSpace. Use case: Supplier Support Answerer (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniSpace. Use case: Supplier Support Answerer (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OSP-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OSP-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OSP-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Invoice Rule Explainer (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Invoice Rule Explainer (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out order flow. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Invoice Rule Explainer (AIU-OSP-07). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Invoice Rule Explainer (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniSpace. Use case: Invoice Rule Explainer (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OSP-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OSP-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OSP-036 Explain

```
Role: you assist the Materials Planner at OmniSpace. Use case: Capacity Gap Alerter (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Materials Planner at OmniSpace. Use case: Capacity Gap Alerter (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities service sheets. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Materials Planner at OmniSpace. Use case: Capacity Gap Alerter (AIU-OSP-08). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Materials Planner at OmniSpace. Use case: Capacity Gap Alerter (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Materials Planner at OmniSpace. Use case: Capacity Gap Alerter (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OSP-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OSP-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OSP-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Relationship Review Pack Drafter (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Relationship Review Pack Drafter (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials schedule. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Relationship Review Pack Drafter (AIU-OSP-09). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Relationship Review Pack Drafter (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniSpace. Use case: Relationship Review Pack Drafter (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OSP-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OSP-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OSP-046 Explain

```
Role: you assist the Network Integration Architect at OmniSpace. Use case: Network Error Clusterer (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Network Integration Architect at OmniSpace. Use case: Network Error Clusterer (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the fit-out order flow. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Network Integration Architect at OmniSpace. Use case: Network Error Clusterer (AIU-OSP-10). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniSpace. Use case: Network Error Clusterer (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Network Integration Architect at OmniSpace. Use case: Network Error Clusterer (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OSP-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OSP-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OSP-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniSpace. Use case: Supplier Access Reviewer Assistant (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniSpace. Use case: Supplier Access Reviewer Assistant (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities service sheets. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Procurement Security Analyst at OmniSpace. Use case: Supplier Access Reviewer Assistant (AIU-OSP-11). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniSpace. Use case: Supplier Access Reviewer Assistant (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniSpace. Use case: Supplier Access Reviewer Assistant (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OSP-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials schedule. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Check the draft below against certified progress for service sheets, site delivery windows and property-level cost coding. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
