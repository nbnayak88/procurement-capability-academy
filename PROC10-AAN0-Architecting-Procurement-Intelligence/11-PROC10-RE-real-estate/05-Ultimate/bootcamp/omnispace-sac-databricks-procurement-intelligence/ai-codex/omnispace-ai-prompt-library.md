# OmniSpace AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OSP-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OSP-001 Explain

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: KPI Definition Checker (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: KPI Definition Checker (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities spend benchmark. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: KPI Definition Checker (AIU-OSP-01). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: KPI Definition Checker (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Data Governance Lead at OmniSpace. Use case: KPI Definition Checker (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OSP-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OSP-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OSP-006 Explain

```
Role: you assist the Data Engineer at OmniSpace. Use case: Pipeline Failure Alerter (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the Data Engineer at OmniSpace. Use case: Pipeline Failure Alerter (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials price forecast. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the Data Engineer at OmniSpace. Use case: Pipeline Failure Alerter (AIU-OSP-02). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the Data Engineer at OmniSpace. Use case: Pipeline Failure Alerter (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the Data Engineer at OmniSpace. Use case: Pipeline Failure Alerter (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OSP-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OSP-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OSP-011 Explain

```
Role: you assist the Analytics Architect at OmniSpace. Use case: Natural-Language Data Query (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Analytics Architect at OmniSpace. Use case: Natural-Language Data Query (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction cost dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Analytics Architect at OmniSpace. Use case: Natural-Language Data Query (AIU-OSP-03). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Analytics Architect at OmniSpace. Use case: Natural-Language Data Query (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Analytics Architect at OmniSpace. Use case: Natural-Language Data Query (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OSP-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OSP-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OSP-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniSpace. Use case: Price Movement Forecaster (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniSpace. Use case: Price Movement Forecaster (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities spend benchmark. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniSpace. Use case: Price Movement Forecaster (AIU-OSP-04). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniSpace. Use case: Price Movement Forecaster (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniSpace. Use case: Price Movement Forecaster (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OSP-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OSP-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OSP-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniSpace. Use case: Supplier Delay Predictor (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniSpace. Use case: Supplier Delay Predictor (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials price forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniSpace. Use case: Supplier Delay Predictor (AIU-OSP-05). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniSpace. Use case: Supplier Delay Predictor (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniSpace. Use case: Supplier Delay Predictor (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OSP-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OSP-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OSP-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Scenario Builder (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Scenario Builder (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction cost dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Scenario Builder (AIU-OSP-06). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Scenario Builder (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Scenario Builder (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OSP-07 Threshold Alerter (Monitor)

Owner: Category Manager (OSP-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OSP-031 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Threshold Alerter (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Threshold Alerter (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities spend benchmark. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Threshold Alerter (AIU-OSP-07). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Threshold Alerter (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Threshold Alerter (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OSP-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OSP-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniSpace. Use case: Insight Narrative Drafter (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniSpace. Use case: Insight Narrative Drafter (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials price forecast. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniSpace. Use case: Insight Narrative Drafter (AIU-OSP-08). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniSpace. Use case: Insight Narrative Drafter (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniSpace. Use case: Insight Narrative Drafter (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OSP-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OSP-R01). Shows which dashboards are used and which are not.

### PR-OSP-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Dashboard Usage Analyser (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Dashboard Usage Analyser (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction cost dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Dashboard Usage Analyser (AIU-OSP-09). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Dashboard Usage Analyser (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniSpace. Use case: Dashboard Usage Analyser (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OSP-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OSP-A05). Watches model accuracy over time and flags drift.

### PR-OSP-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniSpace. Use case: Model Drift Monitor (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniSpace. Use case: Model Drift Monitor (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the facilities spend benchmark. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the AI Model Risk Lead at OmniSpace. Use case: Model Drift Monitor (AIU-OSP-10). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniSpace. Use case: Model Drift Monitor (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniSpace. Use case: Model Drift Monitor (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OSP-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OSP-R11). Lists users with access to supplier prices outside their role.

### PR-OSP-051 Explain

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the materials price forecast. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OSP-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction cost dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Check the draft below against property-level KPIs, tenant data exclusion and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Model Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
