# OmniDaily AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-ODG-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (ODG-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-ODG-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniDaily. Use case: Registration Document Reader (AIU-ODG-01). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-ODG-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniDaily. Use case: Registration Document Reader (AIU-ODG-01). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the food-safety scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-ODG-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniDaily. Use case: Registration Document Reader (AIU-ODG-01). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-ODG-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniDaily. Use case: Registration Document Reader (AIU-ODG-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-ODG-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniDaily. Use case: Registration Document Reader (AIU-ODG-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-ODG-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (ODG-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-ODG-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-02). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-02). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer approved list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-02). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Duplicate Supplier Detector (AIU-ODG-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-ODG-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (ODG-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-ODG-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniDaily. Use case: Qualification Answer Checker (AIU-ODG-03). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-ODG-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniDaily. Use case: Qualification Answer Checker (AIU-ODG-03). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-ODG-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniDaily. Use case: Qualification Answer Checker (AIU-ODG-03). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-ODG-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniDaily. Use case: Qualification Answer Checker (AIU-ODG-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-ODG-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniDaily. Use case: Qualification Answer Checker (AIU-ODG-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-ODG-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (ODG-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-ODG-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Certificate Expiry Watcher (AIU-ODG-04). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Certificate Expiry Watcher (AIU-ODG-04). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the food-safety scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Certificate Expiry Watcher (AIU-ODG-04). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Certificate Expiry Watcher (AIU-ODG-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Certificate Expiry Watcher (AIU-ODG-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-ODG-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (ODG-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-ODG-021 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Supplier Segmentation Suggester (AIU-ODG-05). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-ODG-022 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Supplier Segmentation Suggester (AIU-ODG-05). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer approved list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-ODG-023 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Supplier Segmentation Suggester (AIU-ODG-05). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-ODG-024 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Supplier Segmentation Suggester (AIU-ODG-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-ODG-025 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Supplier Segmentation Suggester (AIU-ODG-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (ODG-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-ODG-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniDaily. Use case: Scorecard Summariser (AIU-ODG-06). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-ODG-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniDaily. Use case: Scorecard Summariser (AIU-ODG-06). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-ODG-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniDaily. Use case: Scorecard Summariser (AIU-ODG-06). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-ODG-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniDaily. Use case: Scorecard Summariser (AIU-ODG-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-ODG-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniDaily. Use case: Scorecard Summariser (AIU-ODG-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-ODG-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (ODG-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-ODG-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Corrective Action Drafter (AIU-ODG-07). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Corrective Action Drafter (AIU-ODG-07). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the food-safety scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Corrective Action Drafter (AIU-ODG-07). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Corrective Action Drafter (AIU-ODG-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-ODG-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniDaily. Use case: Corrective Action Drafter (AIU-ODG-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-ODG-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (ODG-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-ODG-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Supplier Query Answerer (AIU-ODG-08). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Supplier Query Answerer (AIU-ODG-08). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer approved list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Supplier Query Answerer (AIU-ODG-08). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Supplier Query Answerer (AIU-ODG-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-ODG-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniDaily. Use case: Supplier Query Answerer (AIU-ODG-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-ODG-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (ODG-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-ODG-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Risk Signal Monitor (AIU-ODG-09). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Risk Signal Monitor (AIU-ODG-09). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Risk Signal Monitor (AIU-ODG-09). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Risk Signal Monitor (AIU-ODG-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-ODG-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniDaily. Use case: Risk Signal Monitor (AIU-ODG-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-ODG-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (ODG-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-ODG-046 Explain

```
Role: you assist the Category Manager at OmniDaily. Use case: Phase-out Impact Checker (AIU-ODG-10). Explain in plain words what this use case does for packaging, labels and co-packing categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-ODG-047 Draft

```
Role: you assist the Category Manager at OmniDaily. Use case: Phase-out Impact Checker (AIU-ODG-10). Using only the approved inputs below, draft the output for distribution, warehousing and route-to-market service categories for the food-safety scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-ODG-048 Check

```
Role: you assist the Category Manager at OmniDaily. Use case: Phase-out Impact Checker (AIU-ODG-10). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-ODG-049 Explain a result

```
Role: you assist the Category Manager at OmniDaily. Use case: Phase-out Impact Checker (AIU-ODG-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-ODG-050 Escalate

```
Role: you assist the Category Manager at OmniDaily. Use case: Phase-out Impact Checker (AIU-ODG-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-ODG-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (ODG-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-ODG-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Data Quality Narrator (AIU-ODG-11). Explain in plain words what this use case does for agricultural ingredients and commodity categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Data Quality Narrator (AIU-ODG-11). Using only the approved inputs below, draft the output for packaging, labels and co-packing categories for the co-packer approved list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Data Quality Narrator (AIU-ODG-11). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Data Quality Narrator (AIU-ODG-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-ODG-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniDaily. Use case: Data Quality Narrator (AIU-ODG-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-ODG-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (ODG-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-ODG-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Explain in plain words what this use case does for distribution, warehousing and route-to-market service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Using only the approved inputs below, draft the output for agricultural ingredients and commodity categories for the ingredient supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Check the draft below against food-safety certification, sustainable sourcing standards and quality sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-ODG-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniDaily. Use case: Supplier Fairness Auditor (AIU-ODG-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
