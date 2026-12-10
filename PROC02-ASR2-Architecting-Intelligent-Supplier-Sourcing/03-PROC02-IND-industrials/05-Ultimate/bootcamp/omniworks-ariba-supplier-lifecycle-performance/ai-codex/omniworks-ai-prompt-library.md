# OmniWorks AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OW-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OW-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniWorks. Use case: Registration Document Reader (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniWorks. Use case: Registration Document Reader (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the strategic supplier scorecard for castings. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniWorks. Use case: Registration Document Reader (AIU-OW-01). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniWorks. Use case: Registration Document Reader (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniWorks. Use case: Registration Document Reader (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OW-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OW-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OW-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Duplicate Supplier Detector (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Duplicate Supplier Detector (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontractor approved list for projects. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Duplicate Supplier Detector (AIU-OW-02). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Duplicate Supplier Detector (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Duplicate Supplier Detector (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OW-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OW-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OW-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniWorks. Use case: Qualification Answer Checker (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniWorks. Use case: Qualification Answer Checker (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniWorks. Use case: Qualification Answer Checker (AIU-OW-03). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniWorks. Use case: Qualification Answer Checker (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniWorks. Use case: Qualification Answer Checker (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OW-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OW-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OW-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Certificate Expiry Watcher (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Certificate Expiry Watcher (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the strategic supplier scorecard for castings. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Certificate Expiry Watcher (AIU-OW-04). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Certificate Expiry Watcher (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Certificate Expiry Watcher (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OW-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OW-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OW-021 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Supplier Segmentation Suggester (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Supplier Segmentation Suggester (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontractor approved list for projects. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Supplier Segmentation Suggester (AIU-OW-05). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Supplier Segmentation Suggester (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Supplier Segmentation Suggester (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OW-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OW-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OW-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniWorks. Use case: Scorecard Summariser (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniWorks. Use case: Scorecard Summariser (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniWorks. Use case: Scorecard Summariser (AIU-OW-06). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniWorks. Use case: Scorecard Summariser (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniWorks. Use case: Scorecard Summariser (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OW-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OW-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OW-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Corrective Action Drafter (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Corrective Action Drafter (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the strategic supplier scorecard for castings. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Corrective Action Drafter (AIU-OW-07). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Corrective Action Drafter (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniWorks. Use case: Corrective Action Drafter (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OW-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OW-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OW-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Supplier Query Answerer (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Supplier Query Answerer (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontractor approved list for projects. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Supplier Query Answerer (AIU-OW-08). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Supplier Query Answerer (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniWorks. Use case: Supplier Query Answerer (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OW-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OW-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OW-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Risk Signal Monitor (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Risk Signal Monitor (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Risk Signal Monitor (AIU-OW-09). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Risk Signal Monitor (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniWorks. Use case: Risk Signal Monitor (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OW-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OW-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OW-046 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Phase-out Impact Checker (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Phase-out Impact Checker (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the strategic supplier scorecard for castings. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Phase-out Impact Checker (AIU-OW-10). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Phase-out Impact Checker (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Phase-out Impact Checker (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OW-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OW-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OW-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniWorks. Use case: Data Quality Narrator (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniWorks. Use case: Data Quality Narrator (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontractor approved list for projects. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniWorks. Use case: Data Quality Narrator (AIU-OW-11). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniWorks. Use case: Data Quality Narrator (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniWorks. Use case: Data Quality Narrator (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OW-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the component supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Check the draft below against first-article inspection, quality certification and engineering approval of every part source. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
