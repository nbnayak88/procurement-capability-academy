# OmniSpace AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OSP-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OSP-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniSpace. Use case: Registration Document Reader (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniSpace. Use case: Registration Document Reader (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the contractor health and safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniSpace. Use case: Registration Document Reader (AIU-OSP-01). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniSpace. Use case: Registration Document Reader (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniSpace. Use case: Registration Document Reader (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OSP-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OSP-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OSP-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management supplier list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-02). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Duplicate Supplier Detector (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OSP-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OSP-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OSP-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniSpace. Use case: Qualification Answer Checker (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniSpace. Use case: Qualification Answer Checker (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniSpace. Use case: Qualification Answer Checker (AIU-OSP-03). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniSpace. Use case: Qualification Answer Checker (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniSpace. Use case: Qualification Answer Checker (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OSP-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OSP-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OSP-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Certificate Expiry Watcher (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Certificate Expiry Watcher (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the contractor health and safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Certificate Expiry Watcher (AIU-OSP-04). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Certificate Expiry Watcher (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Certificate Expiry Watcher (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OSP-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OSP-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OSP-021 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Supplier Segmentation Suggester (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Supplier Segmentation Suggester (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management supplier list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Supplier Segmentation Suggester (AIU-OSP-05). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Supplier Segmentation Suggester (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Supplier Segmentation Suggester (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OSP-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OSP-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniSpace. Use case: Scorecard Summariser (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniSpace. Use case: Scorecard Summariser (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniSpace. Use case: Scorecard Summariser (AIU-OSP-06). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniSpace. Use case: Scorecard Summariser (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniSpace. Use case: Scorecard Summariser (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OSP-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OSP-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OSP-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Corrective Action Drafter (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Corrective Action Drafter (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the contractor health and safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Corrective Action Drafter (AIU-OSP-07). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Corrective Action Drafter (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniSpace. Use case: Corrective Action Drafter (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OSP-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OSP-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OSP-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Supplier Query Answerer (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Supplier Query Answerer (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management supplier list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Supplier Query Answerer (AIU-OSP-08). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Supplier Query Answerer (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniSpace. Use case: Supplier Query Answerer (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OSP-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OSP-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OSP-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Risk Signal Monitor (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Risk Signal Monitor (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Risk Signal Monitor (AIU-OSP-09). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Risk Signal Monitor (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniSpace. Use case: Risk Signal Monitor (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OSP-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OSP-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OSP-046 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Phase-out Impact Checker (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Phase-out Impact Checker (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the contractor health and safety scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Phase-out Impact Checker (AIU-OSP-10). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Phase-out Impact Checker (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Phase-out Impact Checker (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OSP-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OSP-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Data Quality Narrator (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Data Quality Narrator (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities management supplier list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Data Quality Narrator (AIU-OSP-11). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Data Quality Narrator (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniSpace. Use case: Data Quality Narrator (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OSP-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the main-contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Check the draft below against financial health checks, insurance and bond verification and safety prequalification for contractors. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
