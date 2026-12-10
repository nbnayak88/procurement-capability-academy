# OmniCapital AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OCF-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OCF-001 Explain

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: KPI Definition Checker (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: KPI Definition Checker (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourcing cost scenario. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: KPI Definition Checker (AIU-OCF-01). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: KPI Definition Checker (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Data Governance Lead at OmniCapital. Use case: KPI Definition Checker (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OCF-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OCF-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OCF-006 Explain

```
Role: you assist the Data Engineer at OmniCapital. Use case: Pipeline Failure Alerter (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the Data Engineer at OmniCapital. Use case: Pipeline Failure Alerter (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the provider risk model. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the Data Engineer at OmniCapital. Use case: Pipeline Failure Alerter (AIU-OCF-02). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the Data Engineer at OmniCapital. Use case: Pipeline Failure Alerter (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the Data Engineer at OmniCapital. Use case: Pipeline Failure Alerter (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OCF-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OCF-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OCF-011 Explain

```
Role: you assist the Analytics Architect at OmniCapital. Use case: Natural-Language Data Query (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Analytics Architect at OmniCapital. Use case: Natural-Language Data Query (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Analytics Architect at OmniCapital. Use case: Natural-Language Data Query (AIU-OCF-03). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Analytics Architect at OmniCapital. Use case: Natural-Language Data Query (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Analytics Architect at OmniCapital. Use case: Natural-Language Data Query (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OCF-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OCF-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OCF-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniCapital. Use case: Price Movement Forecaster (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniCapital. Use case: Price Movement Forecaster (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourcing cost scenario. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniCapital. Use case: Price Movement Forecaster (AIU-OCF-04). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniCapital. Use case: Price Movement Forecaster (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniCapital. Use case: Price Movement Forecaster (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OCF-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OCF-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OCF-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniCapital. Use case: Supplier Delay Predictor (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniCapital. Use case: Supplier Delay Predictor (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the provider risk model. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniCapital. Use case: Supplier Delay Predictor (AIU-OCF-05). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniCapital. Use case: Supplier Delay Predictor (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniCapital. Use case: Supplier Delay Predictor (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OCF-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OCF-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OCF-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Scenario Builder (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Scenario Builder (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Scenario Builder (AIU-OCF-06). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Scenario Builder (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Scenario Builder (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OCF-07 Threshold Alerter (Monitor)

Owner: Category Manager (OCF-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OCF-031 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Threshold Alerter (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Threshold Alerter (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourcing cost scenario. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Threshold Alerter (AIU-OCF-07). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Threshold Alerter (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Threshold Alerter (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OCF-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OCF-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniCapital. Use case: Insight Narrative Drafter (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniCapital. Use case: Insight Narrative Drafter (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the provider risk model. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniCapital. Use case: Insight Narrative Drafter (AIU-OCF-08). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniCapital. Use case: Insight Narrative Drafter (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniCapital. Use case: Insight Narrative Drafter (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OCF-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OCF-R01). Shows which dashboards are used and which are not.

### PR-OCF-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Dashboard Usage Analyser (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Dashboard Usage Analyser (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Dashboard Usage Analyser (AIU-OCF-09). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Dashboard Usage Analyser (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniCapital. Use case: Dashboard Usage Analyser (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OCF-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OCF-A05). Watches model accuracy over time and flags drift.

### PR-OCF-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniCapital. Use case: Model Drift Monitor (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniCapital. Use case: Model Drift Monitor (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourcing cost scenario. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the AI Model Risk Lead at OmniCapital. Use case: Model Drift Monitor (AIU-OCF-10). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniCapital. Use case: Model Drift Monitor (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniCapital. Use case: Model Drift Monitor (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OCF-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OCF-R11). Lists users with access to supplier prices outside their role.

### PR-OCF-051 Explain

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the provider risk model. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Data Protection Officer at OmniCapital. Use case: Price Data Access Checker (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OCF-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Check the draft below against regulator-ready lineage, need-to-know access and model risk management. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Model Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
