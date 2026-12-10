# OmniCapital AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OCF-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OCF-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniCapital. Use case: Registration Document Reader (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniCapital. Use case: Registration Document Reader (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the third-party risk scorecard. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniCapital. Use case: Registration Document Reader (AIU-OCF-01). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniCapital. Use case: Registration Document Reader (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniCapital. Use case: Registration Document Reader (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OCF-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OCF-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OCF-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the technology supplier approved list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-02). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Duplicate Supplier Detector (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OCF-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OCF-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OCF-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniCapital. Use case: Qualification Answer Checker (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniCapital. Use case: Qualification Answer Checker (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the material outsourcing supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniCapital. Use case: Qualification Answer Checker (AIU-OCF-03). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniCapital. Use case: Qualification Answer Checker (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniCapital. Use case: Qualification Answer Checker (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OCF-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OCF-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OCF-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Certificate Expiry Watcher (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Certificate Expiry Watcher (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the third-party risk scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Certificate Expiry Watcher (AIU-OCF-04). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Certificate Expiry Watcher (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Certificate Expiry Watcher (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OCF-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OCF-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OCF-021 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Supplier Segmentation Suggester (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Supplier Segmentation Suggester (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the technology supplier approved list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Supplier Segmentation Suggester (AIU-OCF-05). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Supplier Segmentation Suggester (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Supplier Segmentation Suggester (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OCF-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OCF-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniCapital. Use case: Scorecard Summariser (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniCapital. Use case: Scorecard Summariser (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the material outsourcing supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniCapital. Use case: Scorecard Summariser (AIU-OCF-06). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniCapital. Use case: Scorecard Summariser (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniCapital. Use case: Scorecard Summariser (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OCF-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OCF-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OCF-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniCapital. Use case: Corrective Action Drafter (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniCapital. Use case: Corrective Action Drafter (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the third-party risk scorecard. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniCapital. Use case: Corrective Action Drafter (AIU-OCF-07). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniCapital. Use case: Corrective Action Drafter (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniCapital. Use case: Corrective Action Drafter (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OCF-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OCF-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OCF-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Supplier Query Answerer (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Supplier Query Answerer (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the technology supplier approved list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Supplier Query Answerer (AIU-OCF-08). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Supplier Query Answerer (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniCapital. Use case: Supplier Query Answerer (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OCF-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OCF-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OCF-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Risk Signal Monitor (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Risk Signal Monitor (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the material outsourcing supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Risk Signal Monitor (AIU-OCF-09). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Risk Signal Monitor (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniCapital. Use case: Risk Signal Monitor (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OCF-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OCF-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OCF-046 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Phase-out Impact Checker (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Phase-out Impact Checker (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the third-party risk scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Phase-out Impact Checker (AIU-OCF-10). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Phase-out Impact Checker (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Phase-out Impact Checker (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OCF-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OCF-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniCapital. Use case: Data Quality Narrator (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniCapital. Use case: Data Quality Narrator (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the technology supplier approved list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniCapital. Use case: Data Quality Narrator (AIU-OCF-11). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniCapital. Use case: Data Quality Narrator (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniCapital. Use case: Data Quality Narrator (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OCF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the material outsourcing supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Check the draft below against third-party risk assessment, outsourcing register entries and Chief Risk Officer sign-off for material suppliers. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
