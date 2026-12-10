# OmniSpace AI prompt library (PROC06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Category Spend Classifier (Recommend)

Owner: Category Manager (OSP-R01). Suggests a category for unclassified spend lines with the reason and confidence.

### PR-OSP-001 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Spend Classifier (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Spend Classifier (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy supply category. Mark anything you are unsure of.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Spend Classifier (AIU-OSP-01). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Spend Classifier (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Spend Classifier (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-02 Market Brief Drafter (Draft)

Owner: AI Category Strategy Reviewer (OSP-A03). Drafts a supply market brief from cited sources, labelling estimates.

### PR-OSP-006 Explain

```
Role: you assist the AI Category Strategy Reviewer at OmniSpace. Use case: Market Brief Drafter (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Category Strategy Reviewer at OmniSpace. Use case: Market Brief Drafter (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities services category. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Category Strategy Reviewer at OmniSpace. Use case: Market Brief Drafter (AIU-OSP-02). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Category Strategy Reviewer at OmniSpace. Use case: Market Brief Drafter (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Category Strategy Reviewer at OmniSpace. Use case: Market Brief Drafter (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

## AIU-OSP-03 Single-Source Exposure Finder (Monitor)

Owner: Supply Risk Analyst (OSP-R03). Lists critical items with one supplier or one region.

### PR-OSP-011 Explain

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Single-Source Exposure Finder (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Single-Source Exposure Finder (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Single-Source Exposure Finder (AIU-OSP-03). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Single-Source Exposure Finder (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Single-Source Exposure Finder (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OSP-04 Strategy Option Drafter (Draft)

Owner: Category Manager (OSP-R01). Drafts sourcing options for a category with costs, risks and assumptions.

### PR-OSP-016 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Strategy Option Drafter (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Strategy Option Drafter (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy supply category. Mark anything you are unsure of.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Strategy Option Drafter (AIU-OSP-04). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Strategy Option Drafter (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Strategy Option Drafter (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-05 Buffer Level Recommender (Recommend)

Owner: Materials Planner (OSP-R04). Suggests buffer levels from lead times, demand and disruption history.

### PR-OSP-021 Explain

```
Role: you assist the Materials Planner at OmniSpace. Use case: Buffer Level Recommender (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Materials Planner at OmniSpace. Use case: Buffer Level Recommender (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities services category. Mark anything you are unsure of.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Materials Planner at OmniSpace. Use case: Buffer Level Recommender (AIU-OSP-05). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Materials Planner at OmniSpace. Use case: Buffer Level Recommender (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Materials Planner at OmniSpace. Use case: Buffer Level Recommender (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

## AIU-OSP-06 Supply Signal Scanner (Monitor)

Owner: AI Supply Signal Owner (OSP-A01). Scans news, logistics and trade signals and links them to critical suppliers.

### PR-OSP-026 Explain

```
Role: you assist the AI Supply Signal Owner at OmniSpace. Use case: Supply Signal Scanner (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Supply Signal Owner at OmniSpace. Use case: Supply Signal Scanner (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials category. Mark anything you are unsure of.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Supply Signal Owner at OmniSpace. Use case: Supply Signal Scanner (AIU-OSP-06). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Supply Signal Owner at OmniSpace. Use case: Supply Signal Scanner (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Supply Signal Owner at OmniSpace. Use case: Supply Signal Scanner (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

## AIU-OSP-07 Disruption Impact Estimator (Recommend)

Owner: AI Disruption Impact Steward (OSP-A02). Estimates affected orders, plants and dates for a disruption, with confidence.

### PR-OSP-031 Explain

```
Role: you assist the AI Disruption Impact Steward at OmniSpace. Use case: Disruption Impact Estimator (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the AI Disruption Impact Steward at OmniSpace. Use case: Disruption Impact Estimator (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy supply category. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the AI Disruption Impact Steward at OmniSpace. Use case: Disruption Impact Estimator (AIU-OSP-07). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the AI Disruption Impact Steward at OmniSpace. Use case: Disruption Impact Estimator (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the AI Disruption Impact Steward at OmniSpace. Use case: Disruption Impact Estimator (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

## AIU-OSP-08 Response Playbook Runner (Draft)

Owner: Supply Risk Analyst (OSP-R03). Drafts the response tasks and messages from the playbook for review.

### PR-OSP-036 Explain

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Response Playbook Runner (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Response Playbook Runner (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities services category. Mark anything you are unsure of.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Response Playbook Runner (AIU-OSP-08). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Response Playbook Runner (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Supply Risk Analyst at OmniSpace. Use case: Response Playbook Runner (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OSP-09 Category Action Tracker (Monitor)

Owner: Category Manager (OSP-R01). Lists overdue category actions and their owners.

### PR-OSP-041 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Action Tracker (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Action Tracker (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials category. Mark anything you are unsure of.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Action Tracker (AIU-OSP-09). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Action Tracker (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Action Tracker (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-10 Category Review Pack Drafter (Draft)

Owner: Category Manager (OSP-R01). Drafts the quarterly review pack, labelling scenario and measured figures.

### PR-OSP-046 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Review Pack Drafter (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Review Pack Drafter (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy supply category. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Review Pack Drafter (AIU-OSP-10). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Review Pack Drafter (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Category Review Pack Drafter (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-11 Risk Acceptance Checker (Monitor)

Owner: Procurement Controls Analyst (OSP-R11). Flags single-source risks with no recorded acceptance or an expired one.

### PR-OSP-051 Explain

```
Role: you assist the Procurement Controls Analyst at OmniSpace. Use case: Risk Acceptance Checker (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Procurement Controls Analyst at OmniSpace. Use case: Risk Acceptance Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities services category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Procurement Controls Analyst at OmniSpace. Use case: Risk Acceptance Checker (AIU-OSP-11). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Procurement Controls Analyst at OmniSpace. Use case: Risk Acceptance Checker (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Procurement Controls Analyst at OmniSpace. Use case: Risk Acceptance Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

## AIU-OSP-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether risk scores penalise suppliers by region or size without evidence.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction materials category. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Check the draft below against price adjustment clauses, contractor financial checks and certified alternatives for materials. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Scoring Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
