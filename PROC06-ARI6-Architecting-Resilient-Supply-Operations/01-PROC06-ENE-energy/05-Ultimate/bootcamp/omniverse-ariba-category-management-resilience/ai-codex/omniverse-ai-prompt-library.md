# OmniVerse AI prompt library (PROC06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Category Spend Classifier (Recommend)

Owner: Category Manager (OVE-R01). Suggests a category for unclassified spend lines with the reason and confidence.

### PR-OVE-001 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Spend Classifier (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Spend Classifier (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics category. Mark anything you are unsure of.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Spend Classifier (AIU-OVE-01). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Spend Classifier (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Spend Classifier (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-02 Market Brief Drafter (Draft)

Owner: AI Category Strategy Reviewer (OVE-A03). Drafts a supply market brief from cited sources, labelling estimates.

### PR-OVE-006 Explain

```
Role: you assist the AI Category Strategy Reviewer at OmniVerse. Use case: Market Brief Drafter (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Category Strategy Reviewer at OmniVerse. Use case: Market Brief Drafter (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the drilling consumables category. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Category Strategy Reviewer at OmniVerse. Use case: Market Brief Drafter (AIU-OVE-02). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Category Strategy Reviewer at OmniVerse. Use case: Market Brief Drafter (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Category Strategy Reviewer at OmniVerse. Use case: Market Brief Drafter (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

## AIU-OVE-03 Single-Source Exposure Finder (Monitor)

Owner: Supply Risk Analyst (OVE-R03). Lists critical items with one supplier or one region.

### PR-OVE-011 Explain

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Single-Source Exposure Finder (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Single-Source Exposure Finder (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical spares category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Single-Source Exposure Finder (AIU-OVE-03). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Single-Source Exposure Finder (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Single-Source Exposure Finder (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OVE-04 Strategy Option Drafter (Draft)

Owner: Category Manager (OVE-R01). Drafts sourcing options for a category with costs, risks and assumptions.

### PR-OVE-016 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Strategy Option Drafter (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Strategy Option Drafter (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics category. Mark anything you are unsure of.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Strategy Option Drafter (AIU-OVE-04). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Strategy Option Drafter (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Strategy Option Drafter (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-05 Buffer Level Recommender (Recommend)

Owner: Materials Planner (OVE-R04). Suggests buffer levels from lead times, demand and disruption history.

### PR-OVE-021 Explain

```
Role: you assist the Materials Planner at OmniVerse. Use case: Buffer Level Recommender (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Materials Planner at OmniVerse. Use case: Buffer Level Recommender (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the drilling consumables category. Mark anything you are unsure of.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Materials Planner at OmniVerse. Use case: Buffer Level Recommender (AIU-OVE-05). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Materials Planner at OmniVerse. Use case: Buffer Level Recommender (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Materials Planner at OmniVerse. Use case: Buffer Level Recommender (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

## AIU-OVE-06 Supply Signal Scanner (Monitor)

Owner: AI Supply Signal Owner (OVE-A01). Scans news, logistics and trade signals and links them to critical suppliers.

### PR-OVE-026 Explain

```
Role: you assist the AI Supply Signal Owner at OmniVerse. Use case: Supply Signal Scanner (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the AI Supply Signal Owner at OmniVerse. Use case: Supply Signal Scanner (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical spares category. Mark anything you are unsure of.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the AI Supply Signal Owner at OmniVerse. Use case: Supply Signal Scanner (AIU-OVE-06). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the AI Supply Signal Owner at OmniVerse. Use case: Supply Signal Scanner (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the AI Supply Signal Owner at OmniVerse. Use case: Supply Signal Scanner (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

## AIU-OVE-07 Disruption Impact Estimator (Recommend)

Owner: AI Disruption Impact Steward (OVE-A02). Estimates affected orders, plants and dates for a disruption, with confidence.

### PR-OVE-031 Explain

```
Role: you assist the AI Disruption Impact Steward at OmniVerse. Use case: Disruption Impact Estimator (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the AI Disruption Impact Steward at OmniVerse. Use case: Disruption Impact Estimator (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics category. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the AI Disruption Impact Steward at OmniVerse. Use case: Disruption Impact Estimator (AIU-OVE-07). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the AI Disruption Impact Steward at OmniVerse. Use case: Disruption Impact Estimator (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the AI Disruption Impact Steward at OmniVerse. Use case: Disruption Impact Estimator (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

## AIU-OVE-08 Response Playbook Runner (Draft)

Owner: Supply Risk Analyst (OVE-R03). Drafts the response tasks and messages from the playbook for review.

### PR-OVE-036 Explain

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Response Playbook Runner (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Response Playbook Runner (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the drilling consumables category. Mark anything you are unsure of.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Response Playbook Runner (AIU-OVE-08). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Response Playbook Runner (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Supply Risk Analyst at OmniVerse. Use case: Response Playbook Runner (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OVE-09 Category Action Tracker (Monitor)

Owner: Category Manager (OVE-R01). Lists overdue category actions and their owners.

### PR-OVE-041 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Action Tracker (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Action Tracker (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical spares category. Mark anything you are unsure of.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Action Tracker (AIU-OVE-09). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Action Tracker (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Action Tracker (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-10 Category Review Pack Drafter (Draft)

Owner: Category Manager (OVE-R01). Drafts the quarterly review pack, labelling scenario and measured figures.

### PR-OVE-046 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Review Pack Drafter (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Review Pack Drafter (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the offshore logistics category. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Review Pack Drafter (AIU-OVE-10). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Review Pack Drafter (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Category Review Pack Drafter (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-11 Risk Acceptance Checker (Monitor)

Owner: Procurement Controls Analyst (OVE-R11). Flags single-source risks with no recorded acceptance or an expired one.

### PR-OVE-051 Explain

```
Role: you assist the Procurement Controls Analyst at OmniVerse. Use case: Risk Acceptance Checker (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Procurement Controls Analyst at OmniVerse. Use case: Risk Acceptance Checker (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the drilling consumables category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Procurement Controls Analyst at OmniVerse. Use case: Risk Acceptance Checker (AIU-OVE-11). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Procurement Controls Analyst at OmniVerse. Use case: Risk Acceptance Checker (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Procurement Controls Analyst at OmniVerse. Use case: Risk Acceptance Checker (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

## AIU-OVE-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether risk scores penalise suppliers by region or size without evidence.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the critical spares category. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Check the draft below against critical spares held by criticality class, sanctions checks on every alternative and joint-venture approval for strategy changes. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Scoring Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
