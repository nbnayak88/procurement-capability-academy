# OmniVerse AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVE-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OVE-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OVE-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniVerse. Use case: Registration Document Reader (AIU-OVE-01). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVE-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniVerse. Use case: Registration Document Reader (AIU-OVE-01). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the strategic supplier scorecard for oilfield services. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVE-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniVerse. Use case: Registration Document Reader (AIU-OVE-01). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVE-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniVerse. Use case: Registration Document Reader (AIU-OVE-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVE-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniVerse. Use case: Registration Document Reader (AIU-OVE-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OVE-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OVE-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OVE-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-02). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-02). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround contractor approved list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-02). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Duplicate Supplier Detector (AIU-OVE-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OVE-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OVE-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OVE-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniVerse. Use case: Qualification Answer Checker (AIU-OVE-03). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVE-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniVerse. Use case: Qualification Answer Checker (AIU-OVE-03). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVE-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniVerse. Use case: Qualification Answer Checker (AIU-OVE-03). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVE-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniVerse. Use case: Qualification Answer Checker (AIU-OVE-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVE-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniVerse. Use case: Qualification Answer Checker (AIU-OVE-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OVE-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OVE-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OVE-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Certificate Expiry Watcher (AIU-OVE-04). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Certificate Expiry Watcher (AIU-OVE-04). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the strategic supplier scorecard for oilfield services. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Certificate Expiry Watcher (AIU-OVE-04). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Certificate Expiry Watcher (AIU-OVE-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Certificate Expiry Watcher (AIU-OVE-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OVE-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OVE-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OVE-021 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Supplier Segmentation Suggester (AIU-OVE-05). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVE-022 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Supplier Segmentation Suggester (AIU-OVE-05). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround contractor approved list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVE-023 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Supplier Segmentation Suggester (AIU-OVE-05). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVE-024 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Supplier Segmentation Suggester (AIU-OVE-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVE-025 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Supplier Segmentation Suggester (AIU-OVE-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OVE-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OVE-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniVerse. Use case: Scorecard Summariser (AIU-OVE-06). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVE-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniVerse. Use case: Scorecard Summariser (AIU-OVE-06). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVE-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniVerse. Use case: Scorecard Summariser (AIU-OVE-06). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVE-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniVerse. Use case: Scorecard Summariser (AIU-OVE-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVE-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniVerse. Use case: Scorecard Summariser (AIU-OVE-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OVE-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OVE-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OVE-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Corrective Action Drafter (AIU-OVE-07). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Corrective Action Drafter (AIU-OVE-07). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the strategic supplier scorecard for oilfield services. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Corrective Action Drafter (AIU-OVE-07). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Corrective Action Drafter (AIU-OVE-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVE-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVerse. Use case: Corrective Action Drafter (AIU-OVE-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVE-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OVE-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OVE-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Supplier Query Answerer (AIU-OVE-08). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Supplier Query Answerer (AIU-OVE-08). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround contractor approved list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Supplier Query Answerer (AIU-OVE-08). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Supplier Query Answerer (AIU-OVE-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVE-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniVerse. Use case: Supplier Query Answerer (AIU-OVE-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OVE-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OVE-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OVE-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Risk Signal Monitor (AIU-OVE-09). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Risk Signal Monitor (AIU-OVE-09). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Risk Signal Monitor (AIU-OVE-09). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Risk Signal Monitor (AIU-OVE-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVE-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVerse. Use case: Risk Signal Monitor (AIU-OVE-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OVE-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OVE-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OVE-046 Explain

```
Role: you assist the Category Manager at OmniVerse. Use case: Phase-out Impact Checker (AIU-OVE-10). Explain in plain words what this use case does for refinery maintenance, turnaround and chemicals categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVE-047 Draft

```
Role: you assist the Category Manager at OmniVerse. Use case: Phase-out Impact Checker (AIU-OVE-10). Using only the approved inputs below, draft the output for logistics, marine and fuel-retail service categories for the strategic supplier scorecard for oilfield services. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVE-048 Check

```
Role: you assist the Category Manager at OmniVerse. Use case: Phase-out Impact Checker (AIU-OVE-10). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVE-049 Explain a result

```
Role: you assist the Category Manager at OmniVerse. Use case: Phase-out Impact Checker (AIU-OVE-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVE-050 Escalate

```
Role: you assist the Category Manager at OmniVerse. Use case: Phase-out Impact Checker (AIU-OVE-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OVE-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OVE-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OVE-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Data Quality Narrator (AIU-OVE-11). Explain in plain words what this use case does for drilling, well services and oilfield equipment categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Data Quality Narrator (AIU-OVE-11). Using only the approved inputs below, draft the output for refinery maintenance, turnaround and chemicals categories for the turnaround contractor approved list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Data Quality Narrator (AIU-OVE-11). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Data Quality Narrator (AIU-OVE-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVE-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniVerse. Use case: Data Quality Narrator (AIU-OVE-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OVE-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVE-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OVE-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Explain in plain words what this use case does for logistics, marine and fuel-retail service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Using only the approved inputs below, draft the output for drilling, well services and oilfield equipment categories for the drilling contractor qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Check the draft below against contractor safety prequalification, sanctions screening and local-content registration under the joint-operating agreement. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVE-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVerse. Use case: Supplier Fairness Auditor (AIU-OVE-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
