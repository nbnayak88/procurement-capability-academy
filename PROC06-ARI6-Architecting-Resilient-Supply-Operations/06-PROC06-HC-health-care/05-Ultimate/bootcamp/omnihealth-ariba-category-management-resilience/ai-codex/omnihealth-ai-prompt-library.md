# OmniHealth AI prompt library (PROC06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Category Spend Classifier (Recommend)

Owner: Category Manager (OHS-R01). Suggests a category for unclassified spend lines with the reason and confidence.

### PR-OHS-001 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Spend Classifier (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Spend Classifier (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the sterile consumables category. Mark anything you are unsure of.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Spend Classifier (AIU-OHS-01). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Spend Classifier (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Spend Classifier (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-02 Market Brief Drafter (Draft)

Owner: AI Category Strategy Reviewer (OHS-A03). Drafts a supply market brief from cited sources, labelling estimates.

### PR-OHS-006 Explain

```
Role: you assist the AI Category Strategy Reviewer at OmniHealth. Use case: Market Brief Drafter (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Category Strategy Reviewer at OmniHealth. Use case: Market Brief Drafter (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices category. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Category Strategy Reviewer at OmniHealth. Use case: Market Brief Drafter (AIU-OHS-02). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Category Strategy Reviewer at OmniHealth. Use case: Market Brief Drafter (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Category Strategy Reviewer at OmniHealth. Use case: Market Brief Drafter (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

## AIU-OHS-03 Single-Source Exposure Finder (Monitor)

Owner: Supply Risk Analyst (OHS-R03). Lists critical items with one supplier or one region.

### PR-OHS-011 Explain

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Single-Source Exposure Finder (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Single-Source Exposure Finder (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the critical drugs category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Single-Source Exposure Finder (AIU-OHS-03). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Single-Source Exposure Finder (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Single-Source Exposure Finder (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OHS-04 Strategy Option Drafter (Draft)

Owner: Category Manager (OHS-R01). Drafts sourcing options for a category with costs, risks and assumptions.

### PR-OHS-016 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Strategy Option Drafter (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Strategy Option Drafter (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the sterile consumables category. Mark anything you are unsure of.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Strategy Option Drafter (AIU-OHS-04). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Strategy Option Drafter (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Strategy Option Drafter (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-05 Buffer Level Recommender (Recommend)

Owner: Materials Planner (OHS-R04). Suggests buffer levels from lead times, demand and disruption history.

### PR-OHS-021 Explain

```
Role: you assist the Materials Planner at OmniHealth. Use case: Buffer Level Recommender (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Materials Planner at OmniHealth. Use case: Buffer Level Recommender (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices category. Mark anything you are unsure of.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Materials Planner at OmniHealth. Use case: Buffer Level Recommender (AIU-OHS-05). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Materials Planner at OmniHealth. Use case: Buffer Level Recommender (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Materials Planner at OmniHealth. Use case: Buffer Level Recommender (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

## AIU-OHS-06 Supply Signal Scanner (Monitor)

Owner: AI Supply Signal Owner (OHS-A01). Scans news, logistics and trade signals and links them to critical suppliers.

### PR-OHS-026 Explain

```
Role: you assist the AI Supply Signal Owner at OmniHealth. Use case: Supply Signal Scanner (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the AI Supply Signal Owner at OmniHealth. Use case: Supply Signal Scanner (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the critical drugs category. Mark anything you are unsure of.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the AI Supply Signal Owner at OmniHealth. Use case: Supply Signal Scanner (AIU-OHS-06). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the AI Supply Signal Owner at OmniHealth. Use case: Supply Signal Scanner (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the AI Supply Signal Owner at OmniHealth. Use case: Supply Signal Scanner (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

## AIU-OHS-07 Disruption Impact Estimator (Recommend)

Owner: AI Disruption Impact Steward (OHS-A02). Estimates affected orders, plants and dates for a disruption, with confidence.

### PR-OHS-031 Explain

```
Role: you assist the AI Disruption Impact Steward at OmniHealth. Use case: Disruption Impact Estimator (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the AI Disruption Impact Steward at OmniHealth. Use case: Disruption Impact Estimator (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the sterile consumables category. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the AI Disruption Impact Steward at OmniHealth. Use case: Disruption Impact Estimator (AIU-OHS-07). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the AI Disruption Impact Steward at OmniHealth. Use case: Disruption Impact Estimator (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the AI Disruption Impact Steward at OmniHealth. Use case: Disruption Impact Estimator (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

## AIU-OHS-08 Response Playbook Runner (Draft)

Owner: Supply Risk Analyst (OHS-R03). Drafts the response tasks and messages from the playbook for review.

### PR-OHS-036 Explain

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Response Playbook Runner (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Response Playbook Runner (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices category. Mark anything you are unsure of.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Response Playbook Runner (AIU-OHS-08). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Response Playbook Runner (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Supply Risk Analyst at OmniHealth. Use case: Response Playbook Runner (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OHS-09 Category Action Tracker (Monitor)

Owner: Category Manager (OHS-R01). Lists overdue category actions and their owners.

### PR-OHS-041 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Action Tracker (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Action Tracker (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the critical drugs category. Mark anything you are unsure of.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Action Tracker (AIU-OHS-09). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Action Tracker (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Action Tracker (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-10 Category Review Pack Drafter (Draft)

Owner: Category Manager (OHS-R01). Drafts the quarterly review pack, labelling scenario and measured figures.

### PR-OHS-046 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Review Pack Drafter (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Review Pack Drafter (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the sterile consumables category. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Review Pack Drafter (AIU-OHS-10). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Review Pack Drafter (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Review Pack Drafter (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-11 Risk Acceptance Checker (Monitor)

Owner: Procurement Controls Analyst (OHS-R11). Flags single-source risks with no recorded acceptance or an expired one.

### PR-OHS-051 Explain

```
Role: you assist the Procurement Controls Analyst at OmniHealth. Use case: Risk Acceptance Checker (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Procurement Controls Analyst at OmniHealth. Use case: Risk Acceptance Checker (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the medical devices category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Procurement Controls Analyst at OmniHealth. Use case: Risk Acceptance Checker (AIU-OHS-11). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Procurement Controls Analyst at OmniHealth. Use case: Risk Acceptance Checker (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Procurement Controls Analyst at OmniHealth. Use case: Risk Acceptance Checker (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

## AIU-OHS-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether risk scores penalise suppliers by region or size without evidence.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Scoring Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Scoring Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the critical drugs category. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Scoring Fairness Auditor (AIU-OHS-12). Check the draft below against regulatory approval for alternative products, clinical sign-off for substitutes and lot traceability. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Scoring Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Scoring Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
