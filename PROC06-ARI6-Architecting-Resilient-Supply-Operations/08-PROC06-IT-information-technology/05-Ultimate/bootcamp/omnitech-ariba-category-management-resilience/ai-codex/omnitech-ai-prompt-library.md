# OmniTech AI prompt library (PROC06)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Category Spend Classifier (Recommend)

Owner: Category Manager (OTS-R01). Suggests a category for unclassified spend lines with the reason and confidence.

### PR-OTS-001 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Category Spend Classifier (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Category Spend Classifier (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contract engineering category. Mark anything you are unsure of.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Category Spend Classifier (AIU-OTS-01). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Category Spend Classifier (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Category Spend Classifier (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the category map. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-02 Market Brief Drafter (Draft)

Owner: AI Category Strategy Reviewer (OTS-A03). Drafts a supply market brief from cited sources, labelling estimates.

### PR-OTS-006 Explain

```
Role: you assist the AI Category Strategy Reviewer at OmniTech. Use case: Market Brief Drafter (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Category Strategy Reviewer at OmniTech. Use case: Market Brief Drafter (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services category. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Category Strategy Reviewer at OmniTech. Use case: Market Brief Drafter (AIU-OTS-02). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Category Strategy Reviewer at OmniTech. Use case: Market Brief Drafter (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Category Strategy Reviewer at OmniTech. Use case: Market Brief Drafter (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. The category manager checks sources.

Human check: AI Category Strategy Reviewer reviews the output before any use.

## AIU-OTS-03 Single-Source Exposure Finder (Monitor)

Owner: Supply Risk Analyst (OTS-R03). Lists critical items with one supplier or one region.

### PR-OTS-011 Explain

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Single-Source Exposure Finder (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Single-Source Exposure Finder (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the semiconductor category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Single-Source Exposure Finder (AIU-OTS-03). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Single-Source Exposure Finder (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Single-Source Exposure Finder (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The owner decides.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OTS-04 Strategy Option Drafter (Draft)

Owner: Category Manager (OTS-R01). Drafts sourcing options for a category with costs, risks and assumptions.

### PR-OTS-016 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Strategy Option Drafter (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Strategy Option Drafter (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contract engineering category. Mark anything you are unsure of.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Strategy Option Drafter (AIU-OTS-04). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Strategy Option Drafter (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Strategy Option Drafter (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a strategy. The category manager and business decide.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-05 Buffer Level Recommender (Recommend)

Owner: Materials Planner (OTS-R04). Suggests buffer levels from lead times, demand and disruption history.

### PR-OTS-021 Explain

```
Role: you assist the Materials Planner at OmniTech. Use case: Buffer Level Recommender (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Materials Planner at OmniTech. Use case: Buffer Level Recommender (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services category. Mark anything you are unsure of.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Materials Planner at OmniTech. Use case: Buffer Level Recommender (AIU-OTS-05). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Materials Planner at OmniTech. Use case: Buffer Level Recommender (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Materials Planner at OmniTech. Use case: Buffer Level Recommender (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change stock levels. The planner decides.

Human check: Materials Planner reviews the output before any use.

## AIU-OTS-06 Supply Signal Scanner (Monitor)

Owner: AI Supply Signal Owner (OTS-A01). Scans news, logistics and trade signals and links them to critical suppliers.

### PR-OTS-026 Explain

```
Role: you assist the AI Supply Signal Owner at OmniTech. Use case: Supply Signal Scanner (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the AI Supply Signal Owner at OmniTech. Use case: Supply Signal Scanner (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the semiconductor category. Mark anything you are unsure of.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the AI Supply Signal Owner at OmniTech. Use case: Supply Signal Scanner (AIU-OTS-06). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the AI Supply Signal Owner at OmniTech. Use case: Supply Signal Scanner (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the AI Supply Signal Owner at OmniTech. Use case: Supply Signal Scanner (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: act on a signal. The analyst reviews each alert.

Human check: AI Supply Signal Owner reviews the output before any use.

## AIU-OTS-07 Disruption Impact Estimator (Recommend)

Owner: AI Disruption Impact Steward (OTS-A02). Estimates affected orders, plants and dates for a disruption, with confidence.

### PR-OTS-031 Explain

```
Role: you assist the AI Disruption Impact Steward at OmniTech. Use case: Disruption Impact Estimator (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the AI Disruption Impact Steward at OmniTech. Use case: Disruption Impact Estimator (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contract engineering category. Mark anything you are unsure of.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the AI Disruption Impact Steward at OmniTech. Use case: Disruption Impact Estimator (AIU-OTS-07). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the AI Disruption Impact Steward at OmniTech. Use case: Disruption Impact Estimator (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the AI Disruption Impact Steward at OmniTech. Use case: Disruption Impact Estimator (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: switch a source. The category manager decides.

Human check: AI Disruption Impact Steward reviews the output before any use.

## AIU-OTS-08 Response Playbook Runner (Draft)

Owner: Supply Risk Analyst (OTS-R03). Drafts the response tasks and messages from the playbook for review.

### PR-OTS-036 Explain

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Response Playbook Runner (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Response Playbook Runner (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services category. Mark anything you are unsure of.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Response Playbook Runner (AIU-OTS-08). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Response Playbook Runner (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Supply Risk Analyst at OmniTech. Use case: Response Playbook Runner (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send messages. A person reviews and sends.

Human check: Supply Risk Analyst reviews the output before any use.

## AIU-OTS-09 Category Action Tracker (Monitor)

Owner: Category Manager (OTS-R01). Lists overdue category actions and their owners.

### PR-OTS-041 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Category Action Tracker (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Category Action Tracker (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the semiconductor category. Mark anything you are unsure of.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Category Action Tracker (AIU-OTS-09). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Category Action Tracker (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Category Action Tracker (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: close an action. Owners update status.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-10 Category Review Pack Drafter (Draft)

Owner: Category Manager (OTS-R01). Drafts the quarterly review pack, labelling scenario and measured figures.

### PR-OTS-046 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Category Review Pack Drafter (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Category Review Pack Drafter (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the contract engineering category. Mark anything you are unsure of.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Category Review Pack Drafter (AIU-OTS-10). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Category Review Pack Drafter (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Category Review Pack Drafter (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share figures without review. The manager checks first.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-11 Risk Acceptance Checker (Monitor)

Owner: Procurement Controls Analyst (OTS-R11). Flags single-source risks with no recorded acceptance or an expired one.

### PR-OTS-051 Explain

```
Role: you assist the Procurement Controls Analyst at OmniTech. Use case: Risk Acceptance Checker (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Procurement Controls Analyst at OmniTech. Use case: Risk Acceptance Checker (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the cloud services category. Mark anything you are unsure of.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Procurement Controls Analyst at OmniTech. Use case: Risk Acceptance Checker (AIU-OTS-11). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Procurement Controls Analyst at OmniTech. Use case: Risk Acceptance Checker (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Procurement Controls Analyst at OmniTech. Use case: Risk Acceptance Checker (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept a risk. The controls analyst escalates.

Human check: Procurement Controls Analyst reviews the output before any use.

## AIU-OTS-12 Supplier Scoring Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether risk scores penalise suppliers by region or size without evidence.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the semiconductor category. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Check the draft below against multi-region design for cloud, allocation agreements for chips and knowledge transfer clauses. List each problem with the line it affects.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Scoring Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Reports to the owner; never edits scores.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
