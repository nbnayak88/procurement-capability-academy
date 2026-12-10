# OmniTech AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OTS-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OTS-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OTS-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniTech. Use case: Registration Document Reader (AIU-OTS-01). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OTS-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniTech. Use case: Registration Document Reader (AIU-OTS-01). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the security scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OTS-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniTech. Use case: Registration Document Reader (AIU-OTS-01). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OTS-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniTech. Use case: Registration Document Reader (AIU-OTS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OTS-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniTech. Use case: Registration Document Reader (AIU-OTS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OTS-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OTS-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OTS-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-02). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-02). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contract engineering approved list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-02). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Duplicate Supplier Detector (AIU-OTS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OTS-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OTS-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OTS-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniTech. Use case: Qualification Answer Checker (AIU-OTS-03). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OTS-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniTech. Use case: Qualification Answer Checker (AIU-OTS-03). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud and software supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OTS-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniTech. Use case: Qualification Answer Checker (AIU-OTS-03). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OTS-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniTech. Use case: Qualification Answer Checker (AIU-OTS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OTS-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniTech. Use case: Qualification Answer Checker (AIU-OTS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OTS-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OTS-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OTS-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Certificate Expiry Watcher (AIU-OTS-04). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Certificate Expiry Watcher (AIU-OTS-04). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the security scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Certificate Expiry Watcher (AIU-OTS-04). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Certificate Expiry Watcher (AIU-OTS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Certificate Expiry Watcher (AIU-OTS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OTS-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OTS-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OTS-021 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Supplier Segmentation Suggester (AIU-OTS-05). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OTS-022 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Supplier Segmentation Suggester (AIU-OTS-05). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contract engineering approved list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OTS-023 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Supplier Segmentation Suggester (AIU-OTS-05). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OTS-024 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Supplier Segmentation Suggester (AIU-OTS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OTS-025 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Supplier Segmentation Suggester (AIU-OTS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OTS-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OTS-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniTech. Use case: Scorecard Summariser (AIU-OTS-06). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OTS-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniTech. Use case: Scorecard Summariser (AIU-OTS-06). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud and software supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OTS-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniTech. Use case: Scorecard Summariser (AIU-OTS-06). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OTS-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniTech. Use case: Scorecard Summariser (AIU-OTS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OTS-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniTech. Use case: Scorecard Summariser (AIU-OTS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OTS-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OTS-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OTS-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Corrective Action Drafter (AIU-OTS-07). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Corrective Action Drafter (AIU-OTS-07). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the security scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Corrective Action Drafter (AIU-OTS-07). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Corrective Action Drafter (AIU-OTS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OTS-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniTech. Use case: Corrective Action Drafter (AIU-OTS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OTS-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OTS-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OTS-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Supplier Query Answerer (AIU-OTS-08). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Supplier Query Answerer (AIU-OTS-08). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contract engineering approved list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Supplier Query Answerer (AIU-OTS-08). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Supplier Query Answerer (AIU-OTS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OTS-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniTech. Use case: Supplier Query Answerer (AIU-OTS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OTS-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OTS-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OTS-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Risk Signal Monitor (AIU-OTS-09). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Risk Signal Monitor (AIU-OTS-09). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud and software supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Risk Signal Monitor (AIU-OTS-09). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Risk Signal Monitor (AIU-OTS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OTS-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniTech. Use case: Risk Signal Monitor (AIU-OTS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OTS-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OTS-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OTS-046 Explain

```
Role: you assist the Category Manager at OmniTech. Use case: Phase-out Impact Checker (AIU-OTS-10). Explain in plain words what this use case does for software licences and developer tool categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OTS-047 Draft

```
Role: you assist the Category Manager at OmniTech. Use case: Phase-out Impact Checker (AIU-OTS-10). Using only the approved inputs below, draft the output for contract engineering, hardware and partner categories for the security scorecard for key suppliers. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OTS-048 Check

```
Role: you assist the Category Manager at OmniTech. Use case: Phase-out Impact Checker (AIU-OTS-10). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OTS-049 Explain a result

```
Role: you assist the Category Manager at OmniTech. Use case: Phase-out Impact Checker (AIU-OTS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OTS-050 Escalate

```
Role: you assist the Category Manager at OmniTech. Use case: Phase-out Impact Checker (AIU-OTS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OTS-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OTS-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OTS-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Data Quality Narrator (AIU-OTS-11). Explain in plain words what this use case does for cloud, data centre and network categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Data Quality Narrator (AIU-OTS-11). Using only the approved inputs below, draft the output for software licences and developer tool categories for the contract engineering approved list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Data Quality Narrator (AIU-OTS-11). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Data Quality Narrator (AIU-OTS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OTS-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniTech. Use case: Data Quality Narrator (AIU-OTS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OTS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OTS-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OTS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain in plain words what this use case does for contract engineering, hardware and partner categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Using only the approved inputs below, draft the output for cloud, data centre and network categories for the cloud and software supplier qualification. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Check the draft below against security assessment for every supplier with data access, licence compliance and technology sign-off for preferred status. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OTS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniTech. Use case: Supplier Fairness Auditor (AIU-OTS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
