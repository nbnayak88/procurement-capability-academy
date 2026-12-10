# OmniGrid AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OGU-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OGU-001 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Relationship Segment Recommender (AIU-OGU-01). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Relationship Segment Recommender (AIU-OGU-01). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the meter rollout contract. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Relationship Segment Recommender (AIU-OGU-01). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Relationship Segment Recommender (AIU-OGU-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Relationship Segment Recommender (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OGU-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OGU-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniGrid. Use case: Obligation Extractor (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniGrid. Use case: Obligation Extractor (AIU-OGU-02). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractor framework. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniGrid. Use case: Obligation Extractor (AIU-OGU-02). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniGrid. Use case: Obligation Extractor (AIU-OGU-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniGrid. Use case: Obligation Extractor (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OGU-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OGU-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OGU-011 Explain

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Obligation Due Alerter (AIU-OGU-03). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Obligation Due Alerter (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Obligation Due Alerter (AIU-OGU-03). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Obligation Due Alerter (AIU-OGU-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Obligation Due Alerter (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OGU-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OGU-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OGU-016 Explain

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Commitment Evidence Checker (AIU-OGU-04). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Commitment Evidence Checker (AIU-OGU-04). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the meter rollout contract. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Commitment Evidence Checker (AIU-OGU-04). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Commitment Evidence Checker (AIU-OGU-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the Obligation Owner at OmniGrid. Use case: Commitment Evidence Checker (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OGU-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OGU-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OGU-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniGrid. Use case: Contract Performance Scorer (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniGrid. Use case: Contract Performance Scorer (AIU-OGU-05). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractor framework. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniGrid. Use case: Contract Performance Scorer (AIU-OGU-05). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniGrid. Use case: Contract Performance Scorer (AIU-OGU-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniGrid. Use case: Contract Performance Scorer (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OGU-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OGU-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OGU-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniGrid. Use case: Price Leakage Detector (AIU-OGU-06). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniGrid. Use case: Price Leakage Detector (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Accounts Payable Lead at OmniGrid. Use case: Price Leakage Detector (AIU-OGU-06). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniGrid. Use case: Price Leakage Detector (AIU-OGU-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniGrid. Use case: Price Leakage Detector (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OGU-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OGU-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OGU-031 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Rebate Threshold Watcher (AIU-OGU-07). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Rebate Threshold Watcher (AIU-OGU-07). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the meter rollout contract. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Rebate Threshold Watcher (AIU-OGU-07). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Rebate Threshold Watcher (AIU-OGU-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Rebate Threshold Watcher (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OGU-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OGU-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniGrid. Use case: Clause Deviation Scorer (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniGrid. Use case: Clause Deviation Scorer (AIU-OGU-08). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractor framework. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniGrid. Use case: Clause Deviation Scorer (AIU-OGU-08). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniGrid. Use case: Clause Deviation Scorer (AIU-OGU-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniGrid. Use case: Clause Deviation Scorer (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OGU-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OGU-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OGU-041 Explain

```
Role: you assist the Contract Manager at OmniGrid. Use case: Amendment Impact Explainer (AIU-OGU-09). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Contract Manager at OmniGrid. Use case: Amendment Impact Explainer (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Contract Manager at OmniGrid. Use case: Amendment Impact Explainer (AIU-OGU-09). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Contract Manager at OmniGrid. Use case: Amendment Impact Explainer (AIU-OGU-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Contract Manager at OmniGrid. Use case: Amendment Impact Explainer (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OGU-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OGU-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OGU-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniGrid. Use case: Contract Question Answerer (AIU-OGU-10). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniGrid. Use case: Contract Question Answerer (AIU-OGU-10). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the meter rollout contract. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniGrid. Use case: Contract Question Answerer (AIU-OGU-10). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniGrid. Use case: Contract Question Answerer (AIU-OGU-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniGrid. Use case: Contract Question Answerer (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OGU-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OGU-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OGU-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniGrid. Use case: Renewal Pack Drafter (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniGrid. Use case: Renewal Pack Drafter (AIU-OGU-11). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field contractor framework. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniGrid. Use case: Renewal Pack Drafter (AIU-OGU-11). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniGrid. Use case: Renewal Pack Drafter (AIU-OGU-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniGrid. Use case: Renewal Pack Drafter (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OGU-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Fairness Auditor (AIU-OGU-12). Check the draft below against delivery-date commitments with liquidated damages, emergency supply clauses and type-test acceptance terms. List each problem with the line it affects.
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
