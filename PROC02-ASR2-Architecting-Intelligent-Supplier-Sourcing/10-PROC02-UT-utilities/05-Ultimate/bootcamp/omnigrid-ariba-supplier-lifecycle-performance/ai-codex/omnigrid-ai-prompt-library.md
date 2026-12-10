# OmniGrid AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OGU-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OGU-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniGrid. Use case: Registration Document Reader (AIU-OGU-01). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniGrid. Use case: Registration Document Reader (AIU-OGU-01). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the field contractor safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniGrid. Use case: Registration Document Reader (AIU-OGU-01). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniGrid. Use case: Registration Document Reader (AIU-OGU-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniGrid. Use case: Registration Document Reader (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OGU-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OGU-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OGU-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-02). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the storm-response contractor list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-02). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Duplicate Supplier Detector (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OGU-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OGU-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OGU-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniGrid. Use case: Qualification Answer Checker (AIU-OGU-03). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniGrid. Use case: Qualification Answer Checker (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniGrid. Use case: Qualification Answer Checker (AIU-OGU-03). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniGrid. Use case: Qualification Answer Checker (AIU-OGU-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniGrid. Use case: Qualification Answer Checker (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OGU-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OGU-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OGU-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Certificate Expiry Watcher (AIU-OGU-04). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Certificate Expiry Watcher (AIU-OGU-04). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the field contractor safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Certificate Expiry Watcher (AIU-OGU-04). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Certificate Expiry Watcher (AIU-OGU-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Certificate Expiry Watcher (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OGU-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OGU-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OGU-021 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Supplier Segmentation Suggester (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Supplier Segmentation Suggester (AIU-OGU-05). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the storm-response contractor list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Supplier Segmentation Suggester (AIU-OGU-05). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Supplier Segmentation Suggester (AIU-OGU-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Supplier Segmentation Suggester (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OGU-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OGU-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniGrid. Use case: Scorecard Summariser (AIU-OGU-06). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniGrid. Use case: Scorecard Summariser (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniGrid. Use case: Scorecard Summariser (AIU-OGU-06). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniGrid. Use case: Scorecard Summariser (AIU-OGU-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniGrid. Use case: Scorecard Summariser (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OGU-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OGU-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OGU-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniGrid. Use case: Corrective Action Drafter (AIU-OGU-07). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniGrid. Use case: Corrective Action Drafter (AIU-OGU-07). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the field contractor safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniGrid. Use case: Corrective Action Drafter (AIU-OGU-07). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniGrid. Use case: Corrective Action Drafter (AIU-OGU-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniGrid. Use case: Corrective Action Drafter (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OGU-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OGU-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OGU-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Supplier Query Answerer (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Supplier Query Answerer (AIU-OGU-08). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the storm-response contractor list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Supplier Query Answerer (AIU-OGU-08). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Supplier Query Answerer (AIU-OGU-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniGrid. Use case: Supplier Query Answerer (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OGU-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OGU-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OGU-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Risk Signal Monitor (AIU-OGU-09). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Risk Signal Monitor (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Risk Signal Monitor (AIU-OGU-09). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Risk Signal Monitor (AIU-OGU-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniGrid. Use case: Risk Signal Monitor (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OGU-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OGU-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OGU-046 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Phase-out Impact Checker (AIU-OGU-10). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Phase-out Impact Checker (AIU-OGU-10). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the field contractor safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Phase-out Impact Checker (AIU-OGU-10). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Phase-out Impact Checker (AIU-OGU-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Phase-out Impact Checker (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OGU-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OGU-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniGrid. Use case: Data Quality Narrator (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniGrid. Use case: Data Quality Narrator (AIU-OGU-11). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the storm-response contractor list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniGrid. Use case: Data Quality Narrator (AIU-OGU-11). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniGrid. Use case: Data Quality Narrator (AIU-OGU-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniGrid. Use case: Data Quality Narrator (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OGU-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Check the draft below against safety prequalification, type-test approval for equipment and public procurement registration rules. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
