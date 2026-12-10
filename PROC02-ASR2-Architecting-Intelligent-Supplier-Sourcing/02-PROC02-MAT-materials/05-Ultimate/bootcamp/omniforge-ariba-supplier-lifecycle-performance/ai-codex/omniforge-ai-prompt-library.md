# OmniForge AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OMF-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OMF-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniForge. Use case: Registration Document Reader (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniForge. Use case: Registration Document Reader (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the logistics carrier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniForge. Use case: Registration Document Reader (AIU-OMF-01). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniForge. Use case: Registration Document Reader (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniForge. Use case: Registration Document Reader (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OMF-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OMF-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OMF-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Duplicate Supplier Detector (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Duplicate Supplier Detector (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the plant spares approved supplier list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Duplicate Supplier Detector (AIU-OMF-02). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Duplicate Supplier Detector (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Duplicate Supplier Detector (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OMF-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OMF-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OMF-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniForge. Use case: Qualification Answer Checker (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniForge. Use case: Qualification Answer Checker (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniForge. Use case: Qualification Answer Checker (AIU-OMF-03). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniForge. Use case: Qualification Answer Checker (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniForge. Use case: Qualification Answer Checker (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OMF-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OMF-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OMF-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Certificate Expiry Watcher (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Certificate Expiry Watcher (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the logistics carrier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Certificate Expiry Watcher (AIU-OMF-04). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Certificate Expiry Watcher (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Certificate Expiry Watcher (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OMF-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OMF-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OMF-021 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Supplier Segmentation Suggester (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Supplier Segmentation Suggester (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the plant spares approved supplier list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Supplier Segmentation Suggester (AIU-OMF-05). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Supplier Segmentation Suggester (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Supplier Segmentation Suggester (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OMF-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OMF-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniForge. Use case: Scorecard Summariser (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniForge. Use case: Scorecard Summariser (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniForge. Use case: Scorecard Summariser (AIU-OMF-06). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniForge. Use case: Scorecard Summariser (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniForge. Use case: Scorecard Summariser (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OMF-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OMF-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OMF-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniForge. Use case: Corrective Action Drafter (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniForge. Use case: Corrective Action Drafter (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the logistics carrier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniForge. Use case: Corrective Action Drafter (AIU-OMF-07). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniForge. Use case: Corrective Action Drafter (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniForge. Use case: Corrective Action Drafter (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OMF-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OMF-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OMF-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Supplier Query Answerer (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Supplier Query Answerer (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the plant spares approved supplier list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Supplier Query Answerer (AIU-OMF-08). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Supplier Query Answerer (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniForge. Use case: Supplier Query Answerer (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OMF-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OMF-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OMF-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Risk Signal Monitor (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Risk Signal Monitor (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Risk Signal Monitor (AIU-OMF-09). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Risk Signal Monitor (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniForge. Use case: Risk Signal Monitor (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OMF-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OMF-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OMF-046 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Phase-out Impact Checker (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Phase-out Impact Checker (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the logistics carrier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Phase-out Impact Checker (AIU-OMF-10). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Phase-out Impact Checker (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Phase-out Impact Checker (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OMF-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OMF-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Data Quality Narrator (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Data Quality Narrator (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the plant spares approved supplier list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Data Quality Narrator (AIU-OMF-11). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Data Quality Narrator (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniForge. Use case: Data Quality Narrator (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OMF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Check the draft below against laboratory approval of every material source, environmental permits for carriers and plant sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
