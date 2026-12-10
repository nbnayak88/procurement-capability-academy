# OmniGrid AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OGU-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OGU-001 Explain

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: KPI Definition Checker (AIU-OGU-01). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: KPI Definition Checker (AIU-OGU-01). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the storm materials scenario. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: KPI Definition Checker (AIU-OGU-01). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: KPI Definition Checker (AIU-OGU-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Data Governance Lead at OmniGrid. Use case: KPI Definition Checker (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OGU-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OGU-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OGU-006 Explain

```
Role: you assist the Data Engineer at OmniGrid. Use case: Pipeline Failure Alerter (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the Data Engineer at OmniGrid. Use case: Pipeline Failure Alerter (AIU-OGU-02). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the transformer lead-time model. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the Data Engineer at OmniGrid. Use case: Pipeline Failure Alerter (AIU-OGU-02). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the Data Engineer at OmniGrid. Use case: Pipeline Failure Alerter (AIU-OGU-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the Data Engineer at OmniGrid. Use case: Pipeline Failure Alerter (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OGU-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OGU-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OGU-011 Explain

```
Role: you assist the Analytics Architect at OmniGrid. Use case: Natural-Language Data Query (AIU-OGU-03). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Analytics Architect at OmniGrid. Use case: Natural-Language Data Query (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Analytics Architect at OmniGrid. Use case: Natural-Language Data Query (AIU-OGU-03). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Analytics Architect at OmniGrid. Use case: Natural-Language Data Query (AIU-OGU-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Analytics Architect at OmniGrid. Use case: Natural-Language Data Query (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OGU-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OGU-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OGU-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniGrid. Use case: Price Movement Forecaster (AIU-OGU-04). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniGrid. Use case: Price Movement Forecaster (AIU-OGU-04). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the storm materials scenario. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniGrid. Use case: Price Movement Forecaster (AIU-OGU-04). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniGrid. Use case: Price Movement Forecaster (AIU-OGU-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniGrid. Use case: Price Movement Forecaster (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OGU-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OGU-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OGU-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniGrid. Use case: Supplier Delay Predictor (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniGrid. Use case: Supplier Delay Predictor (AIU-OGU-05). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the transformer lead-time model. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniGrid. Use case: Supplier Delay Predictor (AIU-OGU-05). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniGrid. Use case: Supplier Delay Predictor (AIU-OGU-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniGrid. Use case: Supplier Delay Predictor (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OGU-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OGU-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OGU-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Scenario Builder (AIU-OGU-06). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Scenario Builder (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Scenario Builder (AIU-OGU-06). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Scenario Builder (AIU-OGU-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Scenario Builder (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OGU-07 Threshold Alerter (Monitor)

Owner: Category Manager (OGU-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OGU-031 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Threshold Alerter (AIU-OGU-07). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Threshold Alerter (AIU-OGU-07). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the storm materials scenario. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Threshold Alerter (AIU-OGU-07). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Threshold Alerter (AIU-OGU-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Threshold Alerter (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OGU-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OGU-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniGrid. Use case: Insight Narrative Drafter (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniGrid. Use case: Insight Narrative Drafter (AIU-OGU-08). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the transformer lead-time model. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniGrid. Use case: Insight Narrative Drafter (AIU-OGU-08). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniGrid. Use case: Insight Narrative Drafter (AIU-OGU-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniGrid. Use case: Insight Narrative Drafter (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OGU-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OGU-R01). Shows which dashboards are used and which are not.

### PR-OGU-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Dashboard Usage Analyser (AIU-OGU-09). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Dashboard Usage Analyser (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Dashboard Usage Analyser (AIU-OGU-09). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Dashboard Usage Analyser (AIU-OGU-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniGrid. Use case: Dashboard Usage Analyser (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OGU-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OGU-A05). Watches model accuracy over time and flags drift.

### PR-OGU-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniGrid. Use case: Model Drift Monitor (AIU-OGU-10). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniGrid. Use case: Model Drift Monitor (AIU-OGU-10). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the storm materials scenario. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the AI Model Risk Lead at OmniGrid. Use case: Model Drift Monitor (AIU-OGU-10). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniGrid. Use case: Model Drift Monitor (AIU-OGU-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniGrid. Use case: Model Drift Monitor (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OGU-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OGU-R11). Lists users with access to supplier prices outside their role.

### PR-OGU-051 Explain

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the transformer lead-time model. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OGU-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Check the draft below against regulator-ready reporting, efficiency evidence and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Model Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
