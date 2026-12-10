# OmniCapital AI prompt library (PROC06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Category Spend Classifier (Recommend)

Owner: Category Manager (OCF-R01). Suggests a category for unclassified spend lines with the reason and confidence.

### PR-OCF-001 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Spend Classifier (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Spend Classifier (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourced operations category. Mark anything you are unsure of.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Spend Classifier (AIU-OCF-01). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Spend Classifier (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Spend Classifier (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-02 Market Brief Drafter (Draft)

Owner: AI Category Strategy Reviewer (OCF-A03). Drafts a supply market brief from cited sources, labelling estimates.

### PR-OCF-006 Explain

```
Role: you assist the AI Category Strategy Reviewer at OmniCapital. Use case: Market Brief Drafter (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Category Strategy Reviewer at OmniCapital. Use case: Market Brief Drafter (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data centre category. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Category Strategy Reviewer at OmniCapital. Use case: Market Brief Drafter (AIU-OCF-02). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Category Strategy Reviewer at OmniCapital. Use case: Market Brief Drafter (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Category Strategy Reviewer at OmniCapital. Use case: Market Brief Drafter (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

## AIU-OCF-03 Single-Source Exposure Finder (Monitor)

Owner: Supply Risk Analyst (OCF-R03). Lists critical items with one supplier or one region.

### PR-OCF-011 Explain

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Single-Source Exposure Finder (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Single-Source Exposure Finder (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the critical technology services category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Single-Source Exposure Finder (AIU-OCF-03). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Single-Source Exposure Finder (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Single-Source Exposure Finder (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OCF-04 Strategy Option Drafter (Draft)

Owner: Category Manager (OCF-R01). Drafts sourcing options for a category with costs, risks and assumptions.

### PR-OCF-016 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Strategy Option Drafter (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Strategy Option Drafter (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourced operations category. Mark anything you are unsure of.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Strategy Option Drafter (AIU-OCF-04). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Strategy Option Drafter (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Strategy Option Drafter (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-05 Buffer Level Recommender (Recommend)

Owner: Materials Planner (OCF-R04). Suggests buffer levels from lead times, demand and disruption history.

### PR-OCF-021 Explain

```
Role: you assist the Materials Planner at OmniCapital. Use case: Buffer Level Recommender (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Materials Planner at OmniCapital. Use case: Buffer Level Recommender (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data centre category. Mark anything you are unsure of.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Materials Planner at OmniCapital. Use case: Buffer Level Recommender (AIU-OCF-05). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Materials Planner at OmniCapital. Use case: Buffer Level Recommender (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Materials Planner at OmniCapital. Use case: Buffer Level Recommender (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

## AIU-OCF-06 Supply Signal Scanner (Monitor)

Owner: AI Supply Signal Owner (OCF-A01). Scans news, logistics and trade signals and links them to critical suppliers.

### PR-OCF-026 Explain

```
Role: you assist the AI Supply Signal Owner at OmniCapital. Use case: Supply Signal Scanner (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the AI Supply Signal Owner at OmniCapital. Use case: Supply Signal Scanner (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the critical technology services category. Mark anything you are unsure of.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the AI Supply Signal Owner at OmniCapital. Use case: Supply Signal Scanner (AIU-OCF-06). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the AI Supply Signal Owner at OmniCapital. Use case: Supply Signal Scanner (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the AI Supply Signal Owner at OmniCapital. Use case: Supply Signal Scanner (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

## AIU-OCF-07 Disruption Impact Estimator (Recommend)

Owner: AI Disruption Impact Steward (OCF-A02). Estimates affected orders, plants and dates for a disruption, with confidence.

### PR-OCF-031 Explain

```
Role: you assist the AI Disruption Impact Steward at OmniCapital. Use case: Disruption Impact Estimator (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the AI Disruption Impact Steward at OmniCapital. Use case: Disruption Impact Estimator (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourced operations category. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the AI Disruption Impact Steward at OmniCapital. Use case: Disruption Impact Estimator (AIU-OCF-07). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the AI Disruption Impact Steward at OmniCapital. Use case: Disruption Impact Estimator (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the AI Disruption Impact Steward at OmniCapital. Use case: Disruption Impact Estimator (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

## AIU-OCF-08 Response Playbook Runner (Draft)

Owner: Supply Risk Analyst (OCF-R03). Drafts the response tasks and messages from the playbook for review.

### PR-OCF-036 Explain

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Response Playbook Runner (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Response Playbook Runner (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data centre category. Mark anything you are unsure of.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Response Playbook Runner (AIU-OCF-08). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Response Playbook Runner (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Supply Risk Analyst at OmniCapital. Use case: Response Playbook Runner (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OCF-09 Category Action Tracker (Monitor)

Owner: Category Manager (OCF-R01). Lists overdue category actions and their owners.

### PR-OCF-041 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Action Tracker (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Action Tracker (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the critical technology services category. Mark anything you are unsure of.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Action Tracker (AIU-OCF-09). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Action Tracker (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Action Tracker (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-10 Category Review Pack Drafter (Draft)

Owner: Category Manager (OCF-R01). Drafts the quarterly review pack, labelling scenario and measured figures.

### PR-OCF-046 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Review Pack Drafter (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Review Pack Drafter (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the outsourced operations category. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Review Pack Drafter (AIU-OCF-10). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Review Pack Drafter (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Review Pack Drafter (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-11 Risk Acceptance Checker (Monitor)

Owner: Procurement Controls Analyst (OCF-R11). Flags single-source risks with no recorded acceptance or an expired one.

### PR-OCF-051 Explain

```
Role: you assist the Procurement Controls Analyst at OmniCapital. Use case: Risk Acceptance Checker (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Procurement Controls Analyst at OmniCapital. Use case: Risk Acceptance Checker (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data centre category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Procurement Controls Analyst at OmniCapital. Use case: Risk Acceptance Checker (AIU-OCF-11). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Procurement Controls Analyst at OmniCapital. Use case: Risk Acceptance Checker (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Procurement Controls Analyst at OmniCapital. Use case: Risk Acceptance Checker (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

## AIU-OCF-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether risk scores penalise suppliers by region or size without evidence.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Scoring Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Scoring Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the critical technology services category. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Scoring Fairness Auditor (AIU-OCF-12). Check the draft below against exit plans for critical outsourcing, regulator notification rules and concentration limits. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Scoring Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Scoring Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
