# OmniHealth AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OHS-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OHS-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniHealth. Use case: Enablement Wave Planner (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniHealth. Use case: Enablement Wave Planner (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniHealth. Use case: Enablement Wave Planner (AIU-OHS-01). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniHealth. Use case: Enablement Wave Planner (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniHealth. Use case: Enablement Wave Planner (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OHS-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OHS-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OHS-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniHealth. Use case: Confirmation Difference Spotter (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniHealth. Use case: Confirmation Difference Spotter (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment replenishment. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Order Exception Owner at OmniHealth. Use case: Confirmation Difference Spotter (AIU-OHS-02). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniHealth. Use case: Confirmation Difference Spotter (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniHealth. Use case: Confirmation Difference Spotter (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OHS-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OHS-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OHS-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniHealth. Use case: Late Delivery Predictor (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OHS-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OHS-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OHS-016 Explain

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Ship Notice Matcher (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Ship Notice Matcher (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Ship Notice Matcher (AIU-OHS-04). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Ship Notice Matcher (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Receiving Lead at OmniHealth. Use case: Ship Notice Matcher (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OHS-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OHS-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OHS-021 Explain

```
Role: you assist the Service Requester at OmniHealth. Use case: Service Sheet Checker (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Service Requester at OmniHealth. Use case: Service Sheet Checker (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment replenishment. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Service Requester at OmniHealth. Use case: Service Sheet Checker (AIU-OHS-05). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Service Requester at OmniHealth. Use case: Service Sheet Checker (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Service Requester at OmniHealth. Use case: Service Sheet Checker (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OHS-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OHS-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OHS-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniHealth. Use case: Supplier Support Answerer (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniHealth. Use case: Supplier Support Answerer (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniHealth. Use case: Supplier Support Answerer (AIU-OHS-06). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniHealth. Use case: Supplier Support Answerer (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniHealth. Use case: Supplier Support Answerer (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OHS-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OHS-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OHS-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Invoice Rule Explainer (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Invoice Rule Explainer (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Invoice Rule Explainer (AIU-OHS-07). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Invoice Rule Explainer (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniHealth. Use case: Invoice Rule Explainer (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OHS-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OHS-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OHS-036 Explain

```
Role: you assist the Materials Planner at OmniHealth. Use case: Capacity Gap Alerter (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Materials Planner at OmniHealth. Use case: Capacity Gap Alerter (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment replenishment. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Materials Planner at OmniHealth. Use case: Capacity Gap Alerter (AIU-OHS-08). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Materials Planner at OmniHealth. Use case: Capacity Gap Alerter (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Materials Planner at OmniHealth. Use case: Capacity Gap Alerter (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OHS-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OHS-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OHS-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Relationship Review Pack Drafter (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Relationship Review Pack Drafter (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Relationship Review Pack Drafter (AIU-OHS-09). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Relationship Review Pack Drafter (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniHealth. Use case: Relationship Review Pack Drafter (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OHS-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OHS-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OHS-046 Explain

```
Role: you assist the Network Integration Architect at OmniHealth. Use case: Network Error Clusterer (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Network Integration Architect at OmniHealth. Use case: Network Error Clusterer (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the pharmaceutical delivery schedule. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Network Integration Architect at OmniHealth. Use case: Network Error Clusterer (AIU-OHS-10). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniHealth. Use case: Network Error Clusterer (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Network Integration Architect at OmniHealth. Use case: Network Error Clusterer (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OHS-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OHS-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OHS-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniHealth. Use case: Supplier Access Reviewer Assistant (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniHealth. Use case: Supplier Access Reviewer Assistant (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the implant consignment replenishment. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Procurement Security Analyst at OmniHealth. Use case: Supplier Access Reviewer Assistant (AIU-OHS-11). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniHealth. Use case: Supplier Access Reviewer Assistant (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniHealth. Use case: Supplier Access Reviewer Assistant (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OHS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the clinical consumables order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Check the draft below against lot and expiry tracking, cold-chain evidence and recall notices through the network. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
