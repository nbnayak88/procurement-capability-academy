# OmniDaily AI prompt library (PROC06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Category Spend Classifier (Recommend)

Owner: Category Manager (ODG-R01). Suggests a category for unclassified spend lines with the reason and confidence.

### PR-ODG-001 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Spend Classifier (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Spend Classifier (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packing category. Mark anything you are unsure of.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Spend Classifier (AIU-ODG-01). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Spend Classifier (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Spend Classifier (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-02 Market Brief Drafter (Draft)

Owner: AI Category Strategy Reviewer (ODG-A03). Drafts a supply market brief from cited sources, labelling estimates.

### PR-ODG-006 Explain

```
Role: you assist the AI Category Strategy Reviewer at OmniDaily. Use case: Market Brief Drafter (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Category Strategy Reviewer at OmniDaily. Use case: Market Brief Drafter (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging materials category. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Category Strategy Reviewer at OmniDaily. Use case: Market Brief Drafter (AIU-ODG-02). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Category Strategy Reviewer at OmniDaily. Use case: Market Brief Drafter (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Category Strategy Reviewer at OmniDaily. Use case: Market Brief Drafter (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

## AIU-ODG-03 Single-Source Exposure Finder (Monitor)

Owner: Supply Risk Analyst (ODG-R03). Lists critical items with one supplier or one region.

### PR-ODG-011 Explain

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Single-Source Exposure Finder (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Single-Source Exposure Finder (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Single-Source Exposure Finder (AIU-ODG-03). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Single-Source Exposure Finder (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Single-Source Exposure Finder (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-ODG-04 Strategy Option Drafter (Draft)

Owner: Category Manager (ODG-R01). Drafts sourcing options for a category with costs, risks and assumptions.

### PR-ODG-016 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Strategy Option Drafter (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Strategy Option Drafter (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packing category. Mark anything you are unsure of.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Strategy Option Drafter (AIU-ODG-04). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Strategy Option Drafter (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Strategy Option Drafter (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-05 Buffer Level Recommender (Recommend)

Owner: Materials Planner (ODG-R04). Suggests buffer levels from lead times, demand and disruption history.

### PR-ODG-021 Explain

```
Role: you assist the Materials Planner at OmniDaily. Use case: Buffer Level Recommender (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Materials Planner at OmniDaily. Use case: Buffer Level Recommender (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging materials category. Mark anything you are unsure of.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Materials Planner at OmniDaily. Use case: Buffer Level Recommender (AIU-ODG-05). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Materials Planner at OmniDaily. Use case: Buffer Level Recommender (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Materials Planner at OmniDaily. Use case: Buffer Level Recommender (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

## AIU-ODG-06 Supply Signal Scanner (Monitor)

Owner: AI Supply Signal Owner (ODG-A01). Scans news, logistics and trade signals and links them to critical suppliers.

### PR-ODG-026 Explain

```
Role: you assist the AI Supply Signal Owner at OmniDaily. Use case: Supply Signal Scanner (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the AI Supply Signal Owner at OmniDaily. Use case: Supply Signal Scanner (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients category. Mark anything you are unsure of.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the AI Supply Signal Owner at OmniDaily. Use case: Supply Signal Scanner (AIU-ODG-06). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the AI Supply Signal Owner at OmniDaily. Use case: Supply Signal Scanner (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the AI Supply Signal Owner at OmniDaily. Use case: Supply Signal Scanner (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

## AIU-ODG-07 Disruption Impact Estimator (Recommend)

Owner: AI Disruption Impact Steward (ODG-A02). Estimates affected orders, plants and dates for a disruption, with confidence.

### PR-ODG-031 Explain

```
Role: you assist the AI Disruption Impact Steward at OmniDaily. Use case: Disruption Impact Estimator (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the AI Disruption Impact Steward at OmniDaily. Use case: Disruption Impact Estimator (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packing category. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the AI Disruption Impact Steward at OmniDaily. Use case: Disruption Impact Estimator (AIU-ODG-07). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the AI Disruption Impact Steward at OmniDaily. Use case: Disruption Impact Estimator (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the AI Disruption Impact Steward at OmniDaily. Use case: Disruption Impact Estimator (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

## AIU-ODG-08 Response Playbook Runner (Draft)

Owner: Supply Risk Analyst (ODG-R03). Drafts the response tasks and messages from the playbook for review.

### PR-ODG-036 Explain

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Response Playbook Runner (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Response Playbook Runner (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging materials category. Mark anything you are unsure of.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Response Playbook Runner (AIU-ODG-08). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Response Playbook Runner (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Supply Risk Analyst at OmniDaily. Use case: Response Playbook Runner (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-ODG-09 Category Action Tracker (Monitor)

Owner: Category Manager (ODG-R01). Lists overdue category actions and their owners.

### PR-ODG-041 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Action Tracker (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Action Tracker (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients category. Mark anything you are unsure of.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Action Tracker (AIU-ODG-09). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Action Tracker (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Action Tracker (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-10 Category Review Pack Drafter (Draft)

Owner: Category Manager (ODG-R01). Drafts the quarterly review pack, labelling scenario and measured figures.

### PR-ODG-046 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Review Pack Drafter (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Review Pack Drafter (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the co-packing category. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Review Pack Drafter (AIU-ODG-10). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Review Pack Drafter (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Category Review Pack Drafter (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-11 Risk Acceptance Checker (Monitor)

Owner: Procurement Controls Analyst (ODG-R11). Flags single-source risks with no recorded acceptance or an expired one.

### PR-ODG-051 Explain

```
Role: you assist the Procurement Controls Analyst at OmniDaily. Use case: Risk Acceptance Checker (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Procurement Controls Analyst at OmniDaily. Use case: Risk Acceptance Checker (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the packaging materials category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Procurement Controls Analyst at OmniDaily. Use case: Risk Acceptance Checker (AIU-ODG-11). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Procurement Controls Analyst at OmniDaily. Use case: Risk Acceptance Checker (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Procurement Controls Analyst at OmniDaily. Use case: Risk Acceptance Checker (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

## AIU-ODG-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether risk scores penalise suppliers by region or size without evidence.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredients category. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Check the draft below against food-safety certification for every source, recipe approval for alternative ingredients and batch traceability. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Scoring Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
