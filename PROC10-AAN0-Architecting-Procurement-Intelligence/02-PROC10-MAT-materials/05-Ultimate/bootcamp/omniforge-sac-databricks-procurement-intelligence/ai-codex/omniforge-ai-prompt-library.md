# OmniForge AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OMF-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OMF-001 Explain

```
Role: you assist the Data Governance Lead at OmniForge. Use case: KPI Definition Checker (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Data Governance Lead at OmniForge. Use case: KPI Definition Checker (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Data Governance Lead at OmniForge. Use case: KPI Definition Checker (AIU-OMF-01). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniForge. Use case: KPI Definition Checker (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Data Governance Lead at OmniForge. Use case: KPI Definition Checker (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OMF-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OMF-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OMF-006 Explain

```
Role: you assist the Data Engineer at OmniForge. Use case: Pipeline Failure Alerter (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the Data Engineer at OmniForge. Use case: Pipeline Failure Alerter (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight cost model. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the Data Engineer at OmniForge. Use case: Pipeline Failure Alerter (AIU-OMF-02). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the Data Engineer at OmniForge. Use case: Pipeline Failure Alerter (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the Data Engineer at OmniForge. Use case: Pipeline Failure Alerter (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OMF-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OMF-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OMF-011 Explain

```
Role: you assist the Analytics Architect at OmniForge. Use case: Natural-Language Data Query (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Analytics Architect at OmniForge. Use case: Natural-Language Data Query (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the commodity price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Analytics Architect at OmniForge. Use case: Natural-Language Data Query (AIU-OMF-03). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Analytics Architect at OmniForge. Use case: Natural-Language Data Query (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Analytics Architect at OmniForge. Use case: Natural-Language Data Query (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OMF-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OMF-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OMF-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniForge. Use case: Price Movement Forecaster (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniForge. Use case: Price Movement Forecaster (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniForge. Use case: Price Movement Forecaster (AIU-OMF-04). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniForge. Use case: Price Movement Forecaster (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniForge. Use case: Price Movement Forecaster (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OMF-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OMF-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OMF-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniForge. Use case: Supplier Delay Predictor (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniForge. Use case: Supplier Delay Predictor (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight cost model. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniForge. Use case: Supplier Delay Predictor (AIU-OMF-05). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniForge. Use case: Supplier Delay Predictor (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniForge. Use case: Supplier Delay Predictor (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OMF-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OMF-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OMF-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Scenario Builder (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Scenario Builder (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the commodity price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Scenario Builder (AIU-OMF-06). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Scenario Builder (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Scenario Builder (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OMF-07 Threshold Alerter (Monitor)

Owner: Category Manager (OMF-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OMF-031 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Threshold Alerter (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Threshold Alerter (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Threshold Alerter (AIU-OMF-07). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Threshold Alerter (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Threshold Alerter (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OMF-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OMF-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniForge. Use case: Insight Narrative Drafter (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniForge. Use case: Insight Narrative Drafter (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight cost model. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniForge. Use case: Insight Narrative Drafter (AIU-OMF-08). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniForge. Use case: Insight Narrative Drafter (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniForge. Use case: Insight Narrative Drafter (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OMF-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OMF-R01). Shows which dashboards are used and which are not.

### PR-OMF-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Dashboard Usage Analyser (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Dashboard Usage Analyser (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the commodity price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Dashboard Usage Analyser (AIU-OMF-09). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Dashboard Usage Analyser (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniForge. Use case: Dashboard Usage Analyser (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OMF-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OMF-A05). Watches model accuracy over time and flags drift.

### PR-OMF-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniForge. Use case: Model Drift Monitor (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniForge. Use case: Model Drift Monitor (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the AI Model Risk Lead at OmniForge. Use case: Model Drift Monitor (AIU-OMF-10). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniForge. Use case: Model Drift Monitor (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniForge. Use case: Model Drift Monitor (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OMF-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OMF-R11). Lists users with access to supplier prices outside their role.

### PR-OMF-051 Explain

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the freight cost model. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OMF-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the commodity price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Check the draft below against commodity index sources, plant-level data access and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Model Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
