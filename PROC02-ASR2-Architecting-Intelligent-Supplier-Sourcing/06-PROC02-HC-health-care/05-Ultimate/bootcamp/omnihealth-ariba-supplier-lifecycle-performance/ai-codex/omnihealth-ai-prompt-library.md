# OmniHealth AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OHS-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OHS-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniHealth. Use case: Registration Document Reader (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniHealth. Use case: Registration Document Reader (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the critical supplier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniHealth. Use case: Registration Document Reader (AIU-OHS-01). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniHealth. Use case: Registration Document Reader (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniHealth. Use case: Registration Document Reader (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OHS-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OHS-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OHS-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical wholesaler approved list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-02). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Duplicate Supplier Detector (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OHS-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OHS-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OHS-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniHealth. Use case: Qualification Answer Checker (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniHealth. Use case: Qualification Answer Checker (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the medical device supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniHealth. Use case: Qualification Answer Checker (AIU-OHS-03). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniHealth. Use case: Qualification Answer Checker (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniHealth. Use case: Qualification Answer Checker (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OHS-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OHS-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OHS-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Certificate Expiry Watcher (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Certificate Expiry Watcher (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the critical supplier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Certificate Expiry Watcher (AIU-OHS-04). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Certificate Expiry Watcher (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Certificate Expiry Watcher (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OHS-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OHS-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OHS-021 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Supplier Segmentation Suggester (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Supplier Segmentation Suggester (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical wholesaler approved list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Supplier Segmentation Suggester (AIU-OHS-05). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Supplier Segmentation Suggester (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Supplier Segmentation Suggester (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OHS-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OHS-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniHealth. Use case: Scorecard Summariser (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniHealth. Use case: Scorecard Summariser (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the medical device supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniHealth. Use case: Scorecard Summariser (AIU-OHS-06). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniHealth. Use case: Scorecard Summariser (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniHealth. Use case: Scorecard Summariser (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OHS-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OHS-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OHS-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniHealth. Use case: Corrective Action Drafter (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniHealth. Use case: Corrective Action Drafter (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the critical supplier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniHealth. Use case: Corrective Action Drafter (AIU-OHS-07). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniHealth. Use case: Corrective Action Drafter (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniHealth. Use case: Corrective Action Drafter (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OHS-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OHS-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OHS-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Supplier Query Answerer (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Supplier Query Answerer (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical wholesaler approved list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Supplier Query Answerer (AIU-OHS-08). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Supplier Query Answerer (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniHealth. Use case: Supplier Query Answerer (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OHS-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OHS-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OHS-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Risk Signal Monitor (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Risk Signal Monitor (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the medical device supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Risk Signal Monitor (AIU-OHS-09). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Risk Signal Monitor (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniHealth. Use case: Risk Signal Monitor (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OHS-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OHS-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OHS-046 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Phase-out Impact Checker (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Phase-out Impact Checker (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the critical supplier scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Phase-out Impact Checker (AIU-OHS-10). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Phase-out Impact Checker (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Phase-out Impact Checker (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OHS-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OHS-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Data Quality Narrator (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Data Quality Narrator (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the pharmaceutical wholesaler approved list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Data Quality Narrator (AIU-OHS-11). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Data Quality Narrator (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniHealth. Use case: Data Quality Narrator (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OHS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the medical device supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Check the draft below against regulatory licence checks, clinical evaluation of products and quality sign-off for preferred suppliers. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
