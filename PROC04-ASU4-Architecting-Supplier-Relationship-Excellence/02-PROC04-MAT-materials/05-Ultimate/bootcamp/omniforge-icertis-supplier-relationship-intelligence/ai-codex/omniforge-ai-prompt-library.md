# OmniForge AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OMF-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OMF-001 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Relationship Segment Recommender (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Relationship Segment Recommender (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Relationship Segment Recommender (AIU-OMF-01). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Relationship Segment Recommender (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Relationship Segment Recommender (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OMF-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OMF-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniForge. Use case: Obligation Extractor (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniForge. Use case: Obligation Extractor (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniForge. Use case: Obligation Extractor (AIU-OMF-02). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniForge. Use case: Obligation Extractor (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniForge. Use case: Obligation Extractor (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OMF-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OMF-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OMF-011 Explain

```
Role: you assist the Obligation Owner at OmniForge. Use case: Obligation Due Alerter (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Obligation Owner at OmniForge. Use case: Obligation Due Alerter (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Obligation Owner at OmniForge. Use case: Obligation Due Alerter (AIU-OMF-03). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Obligation Owner at OmniForge. Use case: Obligation Due Alerter (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Obligation Owner at OmniForge. Use case: Obligation Due Alerter (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OMF-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OMF-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OMF-016 Explain

```
Role: you assist the Obligation Owner at OmniForge. Use case: Commitment Evidence Checker (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the Obligation Owner at OmniForge. Use case: Commitment Evidence Checker (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight agreement. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the Obligation Owner at OmniForge. Use case: Commitment Evidence Checker (AIU-OMF-04). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the Obligation Owner at OmniForge. Use case: Commitment Evidence Checker (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the Obligation Owner at OmniForge. Use case: Commitment Evidence Checker (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OMF-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OMF-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OMF-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniForge. Use case: Contract Performance Scorer (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniForge. Use case: Contract Performance Scorer (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniForge. Use case: Contract Performance Scorer (AIU-OMF-05). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniForge. Use case: Contract Performance Scorer (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniForge. Use case: Contract Performance Scorer (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OMF-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OMF-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OMF-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Leakage Detector (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Leakage Detector (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Leakage Detector (AIU-OMF-06). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Leakage Detector (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniForge. Use case: Price Leakage Detector (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OMF-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OMF-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OMF-031 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Rebate Threshold Watcher (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Rebate Threshold Watcher (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Rebate Threshold Watcher (AIU-OMF-07). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Rebate Threshold Watcher (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Rebate Threshold Watcher (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OMF-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OMF-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniForge. Use case: Clause Deviation Scorer (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniForge. Use case: Clause Deviation Scorer (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniForge. Use case: Clause Deviation Scorer (AIU-OMF-08). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniForge. Use case: Clause Deviation Scorer (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniForge. Use case: Clause Deviation Scorer (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OMF-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OMF-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OMF-041 Explain

```
Role: you assist the Contract Manager at OmniForge. Use case: Amendment Impact Explainer (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Contract Manager at OmniForge. Use case: Amendment Impact Explainer (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Contract Manager at OmniForge. Use case: Amendment Impact Explainer (AIU-OMF-09). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Contract Manager at OmniForge. Use case: Amendment Impact Explainer (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Contract Manager at OmniForge. Use case: Amendment Impact Explainer (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OMF-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OMF-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OMF-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniForge. Use case: Contract Question Answerer (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniForge. Use case: Contract Question Answerer (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the bulk freight agreement. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniForge. Use case: Contract Question Answerer (AIU-OMF-10). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniForge. Use case: Contract Question Answerer (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniForge. Use case: Contract Question Answerer (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OMF-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OMF-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OMF-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Renewal Pack Drafter (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Renewal Pack Drafter (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the spares framework contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Renewal Pack Drafter (AIU-OMF-11). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Renewal Pack Drafter (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniForge. Use case: Renewal Pack Drafter (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OMF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Fairness Auditor (AIU-OMF-12). Check the draft below against index-linked pricing clauses, quality certificates as tracked obligations and take-or-pay terms agreed with plants. List each problem with the line it affects.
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
