# OmniConnect AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OCN-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OCN-001 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Relationship Segment Recommender (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Relationship Segment Recommender (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services framework. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Relationship Segment Recommender (AIU-OCN-01). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Relationship Segment Recommender (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Relationship Segment Recommender (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OCN-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OCN-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniConnect. Use case: Obligation Extractor (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniConnect. Use case: Obligation Extractor (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniConnect. Use case: Obligation Extractor (AIU-OCN-02). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniConnect. Use case: Obligation Extractor (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniConnect. Use case: Obligation Extractor (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OCN-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OCN-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OCN-011 Explain

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Obligation Due Alerter (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Obligation Due Alerter (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Obligation Due Alerter (AIU-OCN-03). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Obligation Due Alerter (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Obligation Due Alerter (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OCN-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OCN-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OCN-016 Explain

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Commitment Evidence Checker (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Commitment Evidence Checker (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services framework. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Commitment Evidence Checker (AIU-OCN-04). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Commitment Evidence Checker (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the Obligation Owner at OmniConnect. Use case: Commitment Evidence Checker (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OCN-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OCN-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OCN-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniConnect. Use case: Contract Performance Scorer (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniConnect. Use case: Contract Performance Scorer (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniConnect. Use case: Contract Performance Scorer (AIU-OCN-05). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniConnect. Use case: Contract Performance Scorer (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniConnect. Use case: Contract Performance Scorer (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OCN-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OCN-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OCN-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Leakage Detector (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Leakage Detector (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Leakage Detector (AIU-OCN-06). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Leakage Detector (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniConnect. Use case: Price Leakage Detector (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OCN-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OCN-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OCN-031 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Rebate Threshold Watcher (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Rebate Threshold Watcher (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services framework. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Rebate Threshold Watcher (AIU-OCN-07). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Rebate Threshold Watcher (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Rebate Threshold Watcher (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OCN-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OCN-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniConnect. Use case: Clause Deviation Scorer (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniConnect. Use case: Clause Deviation Scorer (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniConnect. Use case: Clause Deviation Scorer (AIU-OCN-08). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniConnect. Use case: Clause Deviation Scorer (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniConnect. Use case: Clause Deviation Scorer (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OCN-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OCN-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OCN-041 Explain

```
Role: you assist the Contract Manager at OmniConnect. Use case: Amendment Impact Explainer (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Contract Manager at OmniConnect. Use case: Amendment Impact Explainer (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Contract Manager at OmniConnect. Use case: Amendment Impact Explainer (AIU-OCN-09). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Contract Manager at OmniConnect. Use case: Amendment Impact Explainer (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Contract Manager at OmniConnect. Use case: Amendment Impact Explainer (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OCN-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OCN-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OCN-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniConnect. Use case: Contract Question Answerer (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniConnect. Use case: Contract Question Answerer (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the field services framework. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniConnect. Use case: Contract Question Answerer (AIU-OCN-10). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniConnect. Use case: Contract Question Answerer (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniConnect. Use case: Contract Question Answerer (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OCN-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OCN-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OCN-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniConnect. Use case: Renewal Pack Drafter (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniConnect. Use case: Renewal Pack Drafter (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the device supply contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniConnect. Use case: Renewal Pack Drafter (AIU-OCN-11). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniConnect. Use case: Renewal Pack Drafter (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniConnect. Use case: Renewal Pack Drafter (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OCN-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the network equipment supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Check the draft below against vendor restriction and replacement clauses, committed volumes as tracked obligations and site completion evidence. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
