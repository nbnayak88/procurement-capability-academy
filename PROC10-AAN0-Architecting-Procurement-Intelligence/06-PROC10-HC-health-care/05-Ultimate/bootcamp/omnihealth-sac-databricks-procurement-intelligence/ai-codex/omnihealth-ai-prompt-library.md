# OmniHealth AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OHS-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OHS-001 Explain

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: KPI Definition Checker (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: KPI Definition Checker (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the device price benchmark. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: KPI Definition Checker (AIU-OHS-01). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: KPI Definition Checker (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Data Governance Lead at OmniHealth. Use case: KPI Definition Checker (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OHS-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OHS-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OHS-006 Explain

```
Role: you assist the Data Engineer at OmniHealth. Use case: Pipeline Failure Alerter (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Data Engineer at OmniHealth. Use case: Pipeline Failure Alerter (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the drug shortage model. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Data Engineer at OmniHealth. Use case: Pipeline Failure Alerter (AIU-OHS-02). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Data Engineer at OmniHealth. Use case: Pipeline Failure Alerter (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Data Engineer at OmniHealth. Use case: Pipeline Failure Alerter (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OHS-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OHS-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OHS-011 Explain

```
Role: you assist the Analytics Architect at OmniHealth. Use case: Natural-Language Data Query (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Analytics Architect at OmniHealth. Use case: Natural-Language Data Query (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Analytics Architect at OmniHealth. Use case: Natural-Language Data Query (AIU-OHS-03). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Analytics Architect at OmniHealth. Use case: Natural-Language Data Query (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Analytics Architect at OmniHealth. Use case: Natural-Language Data Query (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OHS-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OHS-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OHS-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniHealth. Use case: Price Movement Forecaster (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniHealth. Use case: Price Movement Forecaster (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the device price benchmark. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniHealth. Use case: Price Movement Forecaster (AIU-OHS-04). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniHealth. Use case: Price Movement Forecaster (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniHealth. Use case: Price Movement Forecaster (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OHS-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OHS-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OHS-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniHealth. Use case: Supplier Delay Predictor (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniHealth. Use case: Supplier Delay Predictor (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the drug shortage model. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniHealth. Use case: Supplier Delay Predictor (AIU-OHS-05). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniHealth. Use case: Supplier Delay Predictor (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniHealth. Use case: Supplier Delay Predictor (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OHS-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OHS-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OHS-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Scenario Builder (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Scenario Builder (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Scenario Builder (AIU-OHS-06). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Scenario Builder (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Scenario Builder (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OHS-07 Threshold Alerter (Monitor)

Owner: Category Manager (OHS-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OHS-031 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Threshold Alerter (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Threshold Alerter (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the device price benchmark. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Threshold Alerter (AIU-OHS-07). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Threshold Alerter (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Threshold Alerter (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OHS-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OHS-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniHealth. Use case: Insight Narrative Drafter (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniHealth. Use case: Insight Narrative Drafter (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the drug shortage model. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniHealth. Use case: Insight Narrative Drafter (AIU-OHS-08). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniHealth. Use case: Insight Narrative Drafter (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniHealth. Use case: Insight Narrative Drafter (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OHS-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OHS-R01). Shows which dashboards are used and which are not.

### PR-OHS-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Dashboard Usage Analyser (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Dashboard Usage Analyser (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Dashboard Usage Analyser (AIU-OHS-09). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Dashboard Usage Analyser (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniHealth. Use case: Dashboard Usage Analyser (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OHS-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OHS-A05). Watches model accuracy over time and flags drift.

### PR-OHS-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniHealth. Use case: Model Drift Monitor (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniHealth. Use case: Model Drift Monitor (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the device price benchmark. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the AI Model Risk Lead at OmniHealth. Use case: Model Drift Monitor (AIU-OHS-10). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniHealth. Use case: Model Drift Monitor (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniHealth. Use case: Model Drift Monitor (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OHS-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OHS-R11). Lists users with access to supplier prices outside their role.

### PR-OHS-051 Explain

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the drug shortage model. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Data Protection Officer at OmniHealth. Use case: Price Data Access Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OHS-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the consumables spend dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Check the draft below against patient data exclusion, group contract benchmarks and clinical data access controls. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Model Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
