# OmniVerse AI prompt library (PROC10)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 KPI Definition Checker (Monitor)

Owner: Data Governance Lead (OVE-R10). Checks that a KPI gives the same value across reports and flags differences.

### PR-OVE-001 Explain

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: KPI Definition Checker (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: KPI Definition Checker (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics delay model. Mark anything you are unsure of.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: KPI Definition Checker (AIU-OVE-01). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: KPI Definition Checker (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Data Governance Lead at OmniVerse. Use case: KPI Definition Checker (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a definition. The governance lead decides.

Human check: Data Governance Lead reviews the output before any use.

## AIU-OVE-02 Pipeline Failure Alerter (Monitor)

Owner: Data Engineer (OVE-R05). Alerts the owner when a pipeline fails or data is late.

### PR-OVE-006 Explain

```
Role: you assist the Data Engineer at OmniVerse. Use case: Pipeline Failure Alerter (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the Data Engineer at OmniVerse. Use case: Pipeline Failure Alerter (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares price forecast. Mark anything you are unsure of.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the Data Engineer at OmniVerse. Use case: Pipeline Failure Alerter (AIU-OVE-02). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the Data Engineer at OmniVerse. Use case: Pipeline Failure Alerter (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the Data Engineer at OmniVerse. Use case: Pipeline Failure Alerter (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: rerun with changed logic. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OVE-03 Natural-Language Data Query (Draft)

Owner: Analytics Architect (OVE-R07). Answers questions about procurement data in plain words, showing the query and data used.

### PR-OVE-011 Explain

```
Role: you assist the Analytics Architect at OmniVerse. Use case: Natural-Language Data Query (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Analytics Architect at OmniVerse. Use case: Natural-Language Data Query (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services dashboard. Mark anything you are unsure of.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Analytics Architect at OmniVerse. Use case: Natural-Language Data Query (AIU-OVE-03). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Analytics Architect at OmniVerse. Use case: Natural-Language Data Query (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Analytics Architect at OmniVerse. Use case: Natural-Language Data Query (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share an answer as official. Users check the shown data.

Human check: Analytics Architect reviews the output before any use.

## AIU-OVE-04 Price Movement Forecaster (Recommend)

Owner: AI Price Forecast Owner (OVE-A01). Forecasts price ranges for key categories with drivers and confidence.

### PR-OVE-016 Explain

```
Role: you assist the AI Price Forecast Owner at OmniVerse. Use case: Price Movement Forecaster (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the AI Price Forecast Owner at OmniVerse. Use case: Price Movement Forecaster (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics delay model. Mark anything you are unsure of.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the AI Price Forecast Owner at OmniVerse. Use case: Price Movement Forecaster (AIU-OVE-04). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the AI Price Forecast Owner at OmniVerse. Use case: Price Movement Forecaster (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the AI Price Forecast Owner at OmniVerse. Use case: Price Movement Forecaster (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a contract. The category manager decides.

Human check: AI Price Forecast Owner reviews the output before any use.

## AIU-OVE-05 Supplier Delay Predictor (Recommend)

Owner: AI Delay Prediction Steward (OVE-A02). Predicts likely late deliveries with drivers and confidence.

### PR-OVE-021 Explain

```
Role: you assist the AI Delay Prediction Steward at OmniVerse. Use case: Supplier Delay Predictor (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the AI Delay Prediction Steward at OmniVerse. Use case: Supplier Delay Predictor (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares price forecast. Mark anything you are unsure of.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the AI Delay Prediction Steward at OmniVerse. Use case: Supplier Delay Predictor (AIU-OVE-05). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the AI Delay Prediction Steward at OmniVerse. Use case: Supplier Delay Predictor (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the AI Delay Prediction Steward at OmniVerse. Use case: Supplier Delay Predictor (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change an order. The buyer decides.

Human check: AI Delay Prediction Steward reviews the output before any use.

## AIU-OVE-06 Scenario Builder (Draft)

Owner: Procurement Analytics Lead (OVE-R01). Builds scenario comparisons for sourcing options with stated assumptions.

### PR-OVE-026 Explain

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Scenario Builder (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Scenario Builder (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services dashboard. Mark anything you are unsure of.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Scenario Builder (AIU-OVE-06). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Scenario Builder (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Scenario Builder (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: present a scenario as a forecast. The lead labels and reviews.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OVE-07 Threshold Alerter (Monitor)

Owner: Category Manager (OVE-R03). Alerts owners when a KPI crosses its threshold, with the data behind it.

### PR-OVE-031 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Threshold Alerter (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Threshold Alerter (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics delay model. Mark anything you are unsure of.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Threshold Alerter (AIU-OVE-07). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Threshold Alerter (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Threshold Alerter (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act automatically. The owner decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-08 Insight Narrative Drafter (Draft)

Owner: AI Insight Narrative Reviewer (OVE-A03). Drafts a plain-words insight summary, labelling scenario and measured figures.

### PR-OVE-036 Explain

```
Role: you assist the AI Insight Narrative Reviewer at OmniVerse. Use case: Insight Narrative Drafter (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the AI Insight Narrative Reviewer at OmniVerse. Use case: Insight Narrative Drafter (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares price forecast. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the AI Insight Narrative Reviewer at OmniVerse. Use case: Insight Narrative Drafter (AIU-OVE-08). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the AI Insight Narrative Reviewer at OmniVerse. Use case: Insight Narrative Drafter (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the AI Insight Narrative Reviewer at OmniVerse. Use case: Insight Narrative Drafter (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Insight Narrative Reviewer reviews the output before any use.

## AIU-OVE-09 Dashboard Usage Analyser (Monitor)

Owner: Procurement Analytics Lead (OVE-R01). Shows which dashboards are used and which are not.

### PR-OVE-041 Explain

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Dashboard Usage Analyser (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Dashboard Usage Analyser (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services dashboard. Mark anything you are unsure of.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Dashboard Usage Analyser (AIU-OVE-09). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Dashboard Usage Analyser (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Procurement Analytics Lead at OmniVerse. Use case: Dashboard Usage Analyser (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a dashboard. The lead decides.

Human check: Procurement Analytics Lead reviews the output before any use.

## AIU-OVE-10 Model Drift Monitor (Monitor)

Owner: AI Model Risk Lead (OVE-A05). Watches model accuracy over time and flags drift.

### PR-OVE-046 Explain

```
Role: you assist the AI Model Risk Lead at OmniVerse. Use case: Model Drift Monitor (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the AI Model Risk Lead at OmniVerse. Use case: Model Drift Monitor (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the logistics delay model. Mark anything you are unsure of.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the AI Model Risk Lead at OmniVerse. Use case: Model Drift Monitor (AIU-OVE-10). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the AI Model Risk Lead at OmniVerse. Use case: Model Drift Monitor (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the AI Model Risk Lead at OmniVerse. Use case: Model Drift Monitor (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: retrain a model. The model owner decides.

Human check: AI Model Risk Lead reviews the output before any use.

## AIU-OVE-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OVE-R11). Lists users with access to supplier prices outside their role.

### PR-OVE-051 Explain

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the spares price forecast. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Data Protection Officer at OmniVerse. Use case: Price Data Access Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OVE-12 Model Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether predictions differ unfairly by supplier region, size or ownership.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the oilfield services dashboard. Mark anything you are unsure of.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Check the draft below against joint-venture data sharing rules, sanctions-screened supplier data and role-based price access. List each problem with the line it affects.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Model Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a model. Reports to the owner; never edits models.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
