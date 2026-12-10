# OmniVibe AI prompt library (PROC02)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Registration Document Reader (Draft)

Owner: AI Registration Assistant Owner (OVC-A01). Reads uploaded certificates and forms and proposes field values with a confidence level.

### PR-OVC-001 Explain

```
Role: you assist the AI Registration Assistant Owner at OmniVibe. Use case: Registration Document Reader (AIU-OVC-01). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the AI Registration Assistant Owner at OmniVibe. Use case: Registration Document Reader (AIU-OVC-01). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the ethical sourcing scorecard. Mark anything you are unsure of.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the AI Registration Assistant Owner at OmniVibe. Use case: Registration Document Reader (AIU-OVC-01). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the AI Registration Assistant Owner at OmniVibe. Use case: Registration Document Reader (AIU-OVC-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the AI Registration Assistant Owner at OmniVibe. Use case: Registration Document Reader (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a registration. Every low-confidence field is confirmed by a person.

Human check: AI Registration Assistant Owner reviews the output before any use.

## AIU-OVC-02 Duplicate Supplier Detector (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OVC-A02). Flags likely duplicate suppliers by name, tax ID, address and bank details.

### PR-OVC-006 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-02). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-02). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out contractor list. Mark anything you are unsure of.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-02). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Duplicate Supplier Detector (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge or block a supplier. Alerts only; the steward decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OVC-03 Qualification Answer Checker (Recommend)

Owner: Supplier Qualification Reviewer (OVC-R04). Checks questionnaire answers against attached evidence and lists gaps.

### PR-OVC-011 Explain

```
Role: you assist the Supplier Qualification Reviewer at OmniVibe. Use case: Qualification Answer Checker (AIU-OVC-03). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Supplier Qualification Reviewer at OmniVibe. Use case: Qualification Answer Checker (AIU-OVC-03). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the factory qualification for private label. Mark anything you are unsure of.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Supplier Qualification Reviewer at OmniVibe. Use case: Qualification Answer Checker (AIU-OVC-03). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Supplier Qualification Reviewer at OmniVibe. Use case: Qualification Answer Checker (AIU-OVC-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Supplier Qualification Reviewer at OmniVibe. Use case: Qualification Answer Checker (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or reject a qualification. The reviewer decides each qualification.

Human check: Supplier Qualification Reviewer reviews the output before any use.

## AIU-OVC-04 Certificate Expiry Watcher (Monitor)

Owner: Supplier Lifecycle Manager (OVC-R02). Watches certificate expiry dates and suggests requalification requests.

### PR-OVC-016 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Certificate Expiry Watcher (AIU-OVC-04). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Certificate Expiry Watcher (AIU-OVC-04). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the ethical sourcing scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Certificate Expiry Watcher (AIU-OVC-04). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Certificate Expiry Watcher (AIU-OVC-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Certificate Expiry Watcher (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. Reminders only; a person acts.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OVC-05 Supplier Segmentation Suggester (Recommend)

Owner: Category Manager (OVC-R05). Suggests a segment for each supplier from spend, risk and criticality, with the rule used.

### PR-OVC-021 Explain

```
Role: you assist the Category Manager at OmniVibe. Use case: Supplier Segmentation Suggester (AIU-OVC-05). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Category Manager at OmniVibe. Use case: Supplier Segmentation Suggester (AIU-OVC-05). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out contractor list. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Category Manager at OmniVibe. Use case: Supplier Segmentation Suggester (AIU-OVC-05). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Category Manager at OmniVibe. Use case: Supplier Segmentation Suggester (AIU-OVC-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Category Manager at OmniVibe. Use case: Supplier Segmentation Suggester (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. The category manager decides segments.

Human check: Category Manager reviews the output before any use.

## AIU-OVC-06 Scorecard Summariser (Draft)

Owner: AI Performance Insight Steward (OVC-A03). Drafts a short scorecard summary with trend and top issues, labelling measured and survey figures.

### PR-OVC-026 Explain

```
Role: you assist the AI Performance Insight Steward at OmniVibe. Use case: Scorecard Summariser (AIU-OVC-06). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the AI Performance Insight Steward at OmniVibe. Use case: Scorecard Summariser (AIU-OVC-06). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the factory qualification for private label. Mark anything you are unsure of.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the AI Performance Insight Steward at OmniVibe. Use case: Scorecard Summariser (AIU-OVC-06). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the AI Performance Insight Steward at OmniVibe. Use case: Scorecard Summariser (AIU-OVC-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the AI Performance Insight Steward at OmniVibe. Use case: Scorecard Summariser (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish a scorecard. The analyst checks before it is shared.

Human check: AI Performance Insight Steward reviews the output before any use.

## AIU-OVC-07 Corrective Action Drafter (Draft)

Owner: Supplier Quality Engineer (OVC-R06). Drafts a corrective action request with the issue, evidence and proposed due date.

### PR-OVC-031 Explain

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Corrective Action Drafter (AIU-OVC-07). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Corrective Action Drafter (AIU-OVC-07). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the ethical sourcing scorecard. Mark anything you are unsure of.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Corrective Action Drafter (AIU-OVC-07). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Corrective Action Drafter (AIU-OVC-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Supplier Quality Engineer at OmniVibe. Use case: Corrective Action Drafter (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a request to a supplier. The engineer edits and sends.

Human check: Supplier Quality Engineer reviews the output before any use.

## AIU-OVC-08 Supplier Query Answerer (Draft)

Owner: Supplier Lifecycle Manager (OVC-R02). Drafts answers to supplier questions about registration and qualification status.

### PR-OVC-036 Explain

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Supplier Query Answerer (AIU-OVC-08). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Supplier Query Answerer (AIU-OVC-08). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out contractor list. Mark anything you are unsure of.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Supplier Query Answerer (AIU-OVC-08). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Supplier Query Answerer (AIU-OVC-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Supplier Lifecycle Manager at OmniVibe. Use case: Supplier Query Answerer (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: promise approval. Uses system status only; a person sends.

Human check: Supplier Lifecycle Manager reviews the output before any use.

## AIU-OVC-09 Risk Signal Monitor (Monitor)

Owner: AI Duplicate and Risk Signal Reviewer (OVC-A02). Watches news and data feeds for events that affect key suppliers and flags them with the source.

### PR-OVC-041 Explain

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Risk Signal Monitor (AIU-OVC-09). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Risk Signal Monitor (AIU-OVC-09). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the factory qualification for private label. Mark anything you are unsure of.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Risk Signal Monitor (AIU-OVC-09). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Risk Signal Monitor (AIU-OVC-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the AI Duplicate and Risk Signal Reviewer at OmniVibe. Use case: Risk Signal Monitor (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a supplier's status. Flags only; the owner decides.

Human check: AI Duplicate and Risk Signal Reviewer reviews the output before any use.

## AIU-OVC-10 Phase-out Impact Checker (Recommend)

Owner: Category Manager (OVC-R05). Lists open orders, contracts and stock tied to a supplier proposed for phase-out.

### PR-OVC-046 Explain

```
Role: you assist the Category Manager at OmniVibe. Use case: Phase-out Impact Checker (AIU-OVC-10). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the Category Manager at OmniVibe. Use case: Phase-out Impact Checker (AIU-OVC-10). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the ethical sourcing scorecard. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the Category Manager at OmniVibe. Use case: Phase-out Impact Checker (AIU-OVC-10). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the Category Manager at OmniVibe. Use case: Phase-out Impact Checker (AIU-OVC-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the Category Manager at OmniVibe. Use case: Phase-out Impact Checker (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The category manager approves the plan.

Human check: Category Manager reviews the output before any use.

## AIU-OVC-11 Data Quality Narrator (Draft)

Owner: Supplier Master Data Steward (OVC-R03). Drafts a monthly reading of duplicate, incomplete and expired records with owners.

### PR-OVC-051 Explain

```
Role: you assist the Supplier Master Data Steward at OmniVibe. Use case: Data Quality Narrator (AIU-OVC-11). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Supplier Master Data Steward at OmniVibe. Use case: Data Quality Narrator (AIU-OVC-11). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out contractor list. Mark anything you are unsure of.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Supplier Master Data Steward at OmniVibe. Use case: Data Quality Narrator (AIU-OVC-11). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Supplier Master Data Steward at OmniVibe. Use case: Data Quality Narrator (AIU-OVC-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Supplier Master Data Steward at OmniVibe. Use case: Data Quality Narrator (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change records. Uses supplied data only; a person checks.

Human check: Supplier Master Data Steward reviews the output before any use.

## AIU-OVC-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether automation delays or rejects small or local suppliers more often than others.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the factory qualification for private label. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Check the draft below against ethical audit before approval, no unapproved subcontracting and brand sign-off for preferred factories. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
