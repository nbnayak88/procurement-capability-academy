# OmniCapital AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OCF-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OCF-001 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Relationship Segment Recommender (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Relationship Segment Recommender (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Relationship Segment Recommender (AIU-OCF-01). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Relationship Segment Recommender (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Relationship Segment Recommender (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OCF-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OCF-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniCapital. Use case: Obligation Extractor (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniCapital. Use case: Obligation Extractor (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data services contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniCapital. Use case: Obligation Extractor (AIU-OCF-02). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniCapital. Use case: Obligation Extractor (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniCapital. Use case: Obligation Extractor (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OCF-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OCF-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OCF-011 Explain

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Obligation Due Alerter (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Obligation Due Alerter (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology outsourcing agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Obligation Due Alerter (AIU-OCF-03). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Obligation Due Alerter (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Obligation Due Alerter (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OCF-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OCF-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OCF-016 Explain

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Commitment Evidence Checker (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Commitment Evidence Checker (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services agreement. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Commitment Evidence Checker (AIU-OCF-04). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Commitment Evidence Checker (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the Obligation Owner at OmniCapital. Use case: Commitment Evidence Checker (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OCF-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OCF-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OCF-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniCapital. Use case: Contract Performance Scorer (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniCapital. Use case: Contract Performance Scorer (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data services contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniCapital. Use case: Contract Performance Scorer (AIU-OCF-05). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniCapital. Use case: Contract Performance Scorer (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniCapital. Use case: Contract Performance Scorer (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OCF-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OCF-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OCF-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Price Leakage Detector (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Price Leakage Detector (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology outsourcing agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Price Leakage Detector (AIU-OCF-06). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Price Leakage Detector (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniCapital. Use case: Price Leakage Detector (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OCF-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OCF-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OCF-031 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Rebate Threshold Watcher (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Rebate Threshold Watcher (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Rebate Threshold Watcher (AIU-OCF-07). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Rebate Threshold Watcher (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Rebate Threshold Watcher (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OCF-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OCF-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniCapital. Use case: Clause Deviation Scorer (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniCapital. Use case: Clause Deviation Scorer (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data services contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniCapital. Use case: Clause Deviation Scorer (AIU-OCF-08). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniCapital. Use case: Clause Deviation Scorer (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniCapital. Use case: Clause Deviation Scorer (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OCF-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OCF-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OCF-041 Explain

```
Role: you assist the Contract Manager at OmniCapital. Use case: Amendment Impact Explainer (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Contract Manager at OmniCapital. Use case: Amendment Impact Explainer (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology outsourcing agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Contract Manager at OmniCapital. Use case: Amendment Impact Explainer (AIU-OCF-09). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Contract Manager at OmniCapital. Use case: Amendment Impact Explainer (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Contract Manager at OmniCapital. Use case: Amendment Impact Explainer (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OCF-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OCF-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OCF-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniCapital. Use case: Contract Question Answerer (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniCapital. Use case: Contract Question Answerer (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the facilities services agreement. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniCapital. Use case: Contract Question Answerer (AIU-OCF-10). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniCapital. Use case: Contract Question Answerer (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniCapital. Use case: Contract Question Answerer (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OCF-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OCF-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OCF-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Renewal Pack Drafter (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Renewal Pack Drafter (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the data services contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Renewal Pack Drafter (AIU-OCF-11). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Renewal Pack Drafter (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniCapital. Use case: Renewal Pack Drafter (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OCF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the technology outsourcing agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Check the draft below against regulatory outsourcing clauses, audit and data-protection obligations and service credits applied as the contract states. List each problem with the line it affects.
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
