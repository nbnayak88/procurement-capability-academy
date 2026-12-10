# OmniConnect AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OCN-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OCN-001 Explain

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: KPI Definition Checker (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: KPI Definition Checker (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the vendor delay model. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: KPI Definition Checker (AIU-OCN-01). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: KPI Definition Checker (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Data Governance Lead at OmniConnect. Use case: KPI Definition Checker (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OCN-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OCN-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OCN-006 Explain

```
Role: you assist the Data Engineer at OmniConnect. Use case: Pipeline Failure Alerter (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Data Engineer at OmniConnect. Use case: Pipeline Failure Alerter (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the device demand scenario. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Data Engineer at OmniConnect. Use case: Pipeline Failure Alerter (AIU-OCN-02). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Data Engineer at OmniConnect. Use case: Pipeline Failure Alerter (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Data Engineer at OmniConnect. Use case: Pipeline Failure Alerter (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OCN-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OCN-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OCN-011 Explain

```
Role: you assist the Analytics Architect at OmniConnect. Use case: Natural-Language Data Query (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Analytics Architect at OmniConnect. Use case: Natural-Language Data Query (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Analytics Architect at OmniConnect. Use case: Natural-Language Data Query (AIU-OCN-03). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Analytics Architect at OmniConnect. Use case: Natural-Language Data Query (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Analytics Architect at OmniConnect. Use case: Natural-Language Data Query (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OCN-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OCN-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OCN-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniConnect. Use case: Price Movement Forecaster (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniConnect. Use case: Price Movement Forecaster (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the vendor delay model. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniConnect. Use case: Price Movement Forecaster (AIU-OCN-04). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniConnect. Use case: Price Movement Forecaster (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniConnect. Use case: Price Movement Forecaster (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OCN-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OCN-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OCN-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniConnect. Use case: Supplier Delay Predictor (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniConnect. Use case: Supplier Delay Predictor (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the device demand scenario. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniConnect. Use case: Supplier Delay Predictor (AIU-OCN-05). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniConnect. Use case: Supplier Delay Predictor (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniConnect. Use case: Supplier Delay Predictor (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OCN-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OCN-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OCN-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Scenario Builder (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Scenario Builder (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Scenario Builder (AIU-OCN-06). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Scenario Builder (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Scenario Builder (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OCN-07 Threshold Alerter (Monitor)

Owner: Category Manager (OCN-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OCN-031 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Threshold Alerter (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Threshold Alerter (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the vendor delay model. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Threshold Alerter (AIU-OCN-07). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Threshold Alerter (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Threshold Alerter (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OCN-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OCN-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniConnect. Use case: Insight Narrative Drafter (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniConnect. Use case: Insight Narrative Drafter (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the device demand scenario. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniConnect. Use case: Insight Narrative Drafter (AIU-OCN-08). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniConnect. Use case: Insight Narrative Drafter (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniConnect. Use case: Insight Narrative Drafter (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OCN-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OCN-R01). Shows which dashboards are used and which are not.

### PR-OCN-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Dashboard Usage Analyser (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Dashboard Usage Analyser (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Dashboard Usage Analyser (AIU-OCN-09). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Dashboard Usage Analyser (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniConnect. Use case: Dashboard Usage Analyser (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OCN-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OCN-A05). Watches model accuracy over time and flags drift.

### PR-OCN-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniConnect. Use case: Model Drift Monitor (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniConnect. Use case: Model Drift Monitor (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the vendor delay model. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the AI Model Risk Lead at OmniConnect. Use case: Model Drift Monitor (AIU-OCN-10). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniConnect. Use case: Model Drift Monitor (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniConnect. Use case: Model Drift Monitor (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OCN-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OCN-R11). Lists users with access to supplier prices outside their role.

### PR-OCN-051 Explain

```
Role: you assist the Data Protection Officer at OmniConnect. Use case: Price Data Access Checker (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Data Protection Officer at OmniConnect. Use case: Price Data Access Checker (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the device demand scenario. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Data Protection Officer at OmniConnect. Use case: Price Data Access Checker (AIU-OCN-11). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniConnect. Use case: Price Data Access Checker (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Data Protection Officer at OmniConnect. Use case: Price Data Access Checker (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OCN-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Check the draft below against capex and opex KPIs, vendor data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Model Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
