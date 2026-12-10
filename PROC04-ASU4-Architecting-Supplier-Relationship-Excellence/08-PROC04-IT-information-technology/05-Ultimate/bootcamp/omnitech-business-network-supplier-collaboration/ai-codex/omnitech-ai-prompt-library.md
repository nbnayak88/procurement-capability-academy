# OmniTech AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Enablement Wave Planner (Recommend)

Owner: Supplier Enablement Lead (OTS-R02). Suggests which suppliers to enable next from spend, volume and readiness, with the reason.

### PR-OTS-001 Explain

```
Role: you assist the Supplier Enablement Lead at OmniTech. Use case: Enablement Wave Planner (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Supplier Enablement Lead at OmniTech. Use case: Enablement Wave Planner (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud capacity forecast. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Supplier Enablement Lead at OmniTech. Use case: Enablement Wave Planner (AIU-OTS-01). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Supplier Enablement Lead at OmniTech. Use case: Enablement Wave Planner (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Supplier Enablement Lead at OmniTech. Use case: Enablement Wave Planner (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. The enablement lead decides each wave.

Human check: Supplier Enablement Lead reviews the output before any use.

## AIU-OTS-02 Confirmation Difference Spotter (Monitor)

Owner: AI Order Exception Owner (OTS-A01). Flags supplier confirmations that differ from the order on price, quantity or date.

### PR-OTS-006 Explain

```
Role: you assist the AI Order Exception Owner at OmniTech. Use case: Confirmation Difference Spotter (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Order Exception Owner at OmniTech. Use case: Confirmation Difference Spotter (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor service sheets. Mark anything you are unsure of.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Order Exception Owner at OmniTech. Use case: Confirmation Difference Spotter (AIU-OTS-02). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Order Exception Owner at OmniTech. Use case: Confirmation Difference Spotter (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Order Exception Owner at OmniTech. Use case: Confirmation Difference Spotter (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept or reject a confirmation. The buyer decides.

Human check: AI Order Exception Owner reviews the output before any use.

## AIU-OTS-03 Late Delivery Predictor (Recommend)

Owner: AI Delivery Risk Steward (OTS-A02). Predicts likely late deliveries from confirmations, ship notices and history, with confidence.

### PR-OTS-011 Explain

```
Role: you assist the AI Delivery Risk Steward at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the AI Delivery Risk Steward at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware order flow. Mark anything you are unsure of.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the AI Delivery Risk Steward at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the AI Delivery Risk Steward at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the AI Delivery Risk Steward at OmniTech. Use case: Late Delivery Predictor (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order or plan. The planner decides the response.

Human check: AI Delivery Risk Steward reviews the output before any use.

## AIU-OTS-04 Ship Notice Matcher (Monitor)

Owner: Receiving Lead (OTS-R05). Matches ship notices to orders and lists differences before goods arrive.

### PR-OTS-016 Explain

```
Role: you assist the Receiving Lead at OmniTech. Use case: Ship Notice Matcher (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Receiving Lead at OmniTech. Use case: Ship Notice Matcher (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud capacity forecast. Mark anything you are unsure of.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Receiving Lead at OmniTech. Use case: Ship Notice Matcher (AIU-OTS-04). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Receiving Lead at OmniTech. Use case: Ship Notice Matcher (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Receiving Lead at OmniTech. Use case: Ship Notice Matcher (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: post a receipt. Receiving checks and posts.

Human check: Receiving Lead reviews the output before any use.

## AIU-OTS-05 Service Sheet Checker (Recommend)

Owner: Service Requester (OTS-R06). Checks a service sheet against the order and contract rates and lists issues.

### PR-OTS-021 Explain

```
Role: you assist the Service Requester at OmniTech. Use case: Service Sheet Checker (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Service Requester at OmniTech. Use case: Service Sheet Checker (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor service sheets. Mark anything you are unsure of.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Service Requester at OmniTech. Use case: Service Sheet Checker (AIU-OTS-05). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Service Requester at OmniTech. Use case: Service Sheet Checker (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Service Requester at OmniTech. Use case: Service Sheet Checker (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a service sheet. The requester approves or rejects.

Human check: Service Requester reviews the output before any use.

## AIU-OTS-06 Supplier Support Answerer (Draft)

Owner: AI Supplier Support Reviewer (OTS-A03). Drafts answers to supplier questions on orders, receipts and payment status from network data.

### PR-OTS-026 Explain

```
Role: you assist the AI Supplier Support Reviewer at OmniTech. Use case: Supplier Support Answerer (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the AI Supplier Support Reviewer at OmniTech. Use case: Supplier Support Answerer (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware order flow. Mark anything you are unsure of.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the AI Supplier Support Reviewer at OmniTech. Use case: Supplier Support Answerer (AIU-OTS-06). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the AI Supplier Support Reviewer at OmniTech. Use case: Supplier Support Answerer (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the AI Supplier Support Reviewer at OmniTech. Use case: Supplier Support Answerer (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise a payment date not in the system. A person sends.

Human check: AI Supplier Support Reviewer reviews the output before any use.

## AIU-OTS-07 Invoice Rule Explainer (Draft)

Owner: Accounts Payable Lead (OTS-R07). Explains to a supplier in plain words why a network invoice was rejected and how to fix it.

### PR-OTS-031 Explain

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Invoice Rule Explainer (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Invoice Rule Explainer (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud capacity forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Invoice Rule Explainer (AIU-OTS-07). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Invoice Rule Explainer (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Accounts Payable Lead at OmniTech. Use case: Invoice Rule Explainer (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an invoice rule. Payables reviews before sending.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OTS-08 Capacity Gap Alerter (Monitor)

Owner: Materials Planner (OTS-R04). Compares supplier capacity commitments with forecasts and flags gaps.

### PR-OTS-036 Explain

```
Role: you assist the Materials Planner at OmniTech. Use case: Capacity Gap Alerter (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Materials Planner at OmniTech. Use case: Capacity Gap Alerter (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor service sheets. Mark anything you are unsure of.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Materials Planner at OmniTech. Use case: Capacity Gap Alerter (AIU-OTS-08). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Materials Planner at OmniTech. Use case: Capacity Gap Alerter (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Materials Planner at OmniTech. Use case: Capacity Gap Alerter (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a forecast. Alerts only; planners act.

Human check: Materials Planner reviews the output before any use.

## AIU-OTS-09 Relationship Review Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OTS-R01). Drafts the quarterly review pack from network measures, labelling scenario and measured figures.

### PR-OTS-041 Explain

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Relationship Review Pack Drafter (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Relationship Review Pack Drafter (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware order flow. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Relationship Review Pack Drafter (AIU-OTS-09). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Relationship Review Pack Drafter (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniTech. Use case: Relationship Review Pack Drafter (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks before sharing.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OTS-10 Network Error Clusterer (Monitor)

Owner: Network Integration Architect (OTS-R09). Groups recurring document errors by cause so the root cause can be fixed.

### PR-OTS-046 Explain

```
Role: you assist the Network Integration Architect at OmniTech. Use case: Network Error Clusterer (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Network Integration Architect at OmniTech. Use case: Network Error Clusterer (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the cloud capacity forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Network Integration Architect at OmniTech. Use case: Network Error Clusterer (AIU-OTS-10). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Network Integration Architect at OmniTech. Use case: Network Error Clusterer (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Network Integration Architect at OmniTech. Use case: Network Error Clusterer (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an integration. The architect decides fixes.

Human check: Network Integration Architect reviews the output before any use.

## AIU-OTS-11 Supplier Access Reviewer Assistant (Recommend)

Owner: Procurement Security Analyst (OTS-R11). Lists supplier users with unusual access or inactivity for review.

### PR-OTS-051 Explain

```
Role: you assist the Procurement Security Analyst at OmniTech. Use case: Supplier Access Reviewer Assistant (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Procurement Security Analyst at OmniTech. Use case: Supplier Access Reviewer Assistant (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contractor service sheets. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Procurement Security Analyst at OmniTech. Use case: Supplier Access Reviewer Assistant (AIU-OTS-11). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Procurement Security Analyst at OmniTech. Use case: Supplier Access Reviewer Assistant (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Procurement Security Analyst at OmniTech. Use case: Supplier Access Reviewer Assistant (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The analyst decides.

Human check: Procurement Security Analyst reviews the output before any use.

## AIU-OTS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether network rules and automation reject or delay small suppliers more often.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the hardware order flow. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Check the draft below against service sheets checked against contract rates, capacity commitments for critical hardware and supplier access controls. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
