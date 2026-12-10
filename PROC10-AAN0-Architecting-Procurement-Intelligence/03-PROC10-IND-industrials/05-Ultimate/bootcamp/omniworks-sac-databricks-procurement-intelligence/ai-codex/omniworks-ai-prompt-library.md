# OmniWorks AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OW-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OW-001 Explain

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: KPI Definition Checker (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: KPI Definition Checker (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the should-cost model. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: KPI Definition Checker (AIU-OW-01). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: KPI Definition Checker (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Data Governance Lead at OmniWorks. Use case: KPI Definition Checker (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OW-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OW-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OW-006 Explain

```
Role: you assist the Data Engineer at OmniWorks. Use case: Pipeline Failure Alerter (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the Data Engineer at OmniWorks. Use case: Pipeline Failure Alerter (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the Data Engineer at OmniWorks. Use case: Pipeline Failure Alerter (AIU-OW-02). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the Data Engineer at OmniWorks. Use case: Pipeline Failure Alerter (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the Data Engineer at OmniWorks. Use case: Pipeline Failure Alerter (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OW-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OW-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OW-011 Explain

```
Role: you assist the Analytics Architect at OmniWorks. Use case: Natural-Language Data Query (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Analytics Architect at OmniWorks. Use case: Natural-Language Data Query (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Analytics Architect at OmniWorks. Use case: Natural-Language Data Query (AIU-OW-03). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Analytics Architect at OmniWorks. Use case: Natural-Language Data Query (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Analytics Architect at OmniWorks. Use case: Natural-Language Data Query (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OW-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OW-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OW-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniWorks. Use case: Price Movement Forecaster (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniWorks. Use case: Price Movement Forecaster (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the should-cost model. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniWorks. Use case: Price Movement Forecaster (AIU-OW-04). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniWorks. Use case: Price Movement Forecaster (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniWorks. Use case: Price Movement Forecaster (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OW-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OW-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OW-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniWorks. Use case: Supplier Delay Predictor (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniWorks. Use case: Supplier Delay Predictor (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniWorks. Use case: Supplier Delay Predictor (AIU-OW-05). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniWorks. Use case: Supplier Delay Predictor (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniWorks. Use case: Supplier Delay Predictor (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OW-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OW-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OW-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Scenario Builder (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Scenario Builder (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Scenario Builder (AIU-OW-06). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Scenario Builder (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Scenario Builder (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OW-07 Threshold Alerter (Monitor)

Owner: Category Manager (OW-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OW-031 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Threshold Alerter (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Threshold Alerter (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the should-cost model. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Threshold Alerter (AIU-OW-07). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Threshold Alerter (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Threshold Alerter (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OW-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OW-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OW-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniWorks. Use case: Insight Narrative Drafter (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniWorks. Use case: Insight Narrative Drafter (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniWorks. Use case: Insight Narrative Drafter (AIU-OW-08). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniWorks. Use case: Insight Narrative Drafter (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniWorks. Use case: Insight Narrative Drafter (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OW-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OW-R01). Shows which dashboards are used and which are not.

### PR-OW-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Dashboard Usage Analyser (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Dashboard Usage Analyser (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Dashboard Usage Analyser (AIU-OW-09). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Dashboard Usage Analyser (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniWorks. Use case: Dashboard Usage Analyser (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OW-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OW-A05). Watches model accuracy over time and flags drift.

### PR-OW-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniWorks. Use case: Model Drift Monitor (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniWorks. Use case: Model Drift Monitor (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the should-cost model. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the AI Model Risk Lead at OmniWorks. Use case: Model Drift Monitor (AIU-OW-10). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniWorks. Use case: Model Drift Monitor (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniWorks. Use case: Model Drift Monitor (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OW-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OW-R11). Lists users with access to supplier prices outside their role.

### PR-OW-051 Explain

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the supplier delay model. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Data Protection Officer at OmniWorks. Use case: Price Data Access Checker (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OW-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component price dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Check the draft below against currency-neutral KPIs, engineering data access controls and model validation. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Model Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
