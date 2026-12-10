# OmniWorks AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OW-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OW-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OW-001 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Relationship Segment Recommender (AIU-OW-01). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-002 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Relationship Segment Recommender (AIU-OW-01). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-003 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Relationship Segment Recommender (AIU-OW-01). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-004 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Relationship Segment Recommender (AIU-OW-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OW-005 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Relationship Segment Recommender (AIU-OW-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OW-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OW-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OW-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniWorks. Use case: Obligation Extractor (AIU-OW-02). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OW-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniWorks. Use case: Obligation Extractor (AIU-OW-02). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract manufacturing contract. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OW-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniWorks. Use case: Obligation Extractor (AIU-OW-02). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OW-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniWorks. Use case: Obligation Extractor (AIU-OW-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OW-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniWorks. Use case: Obligation Extractor (AIU-OW-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OW-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OW-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OW-011 Explain

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Obligation Due Alerter (AIU-OW-03). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-012 Draft

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Obligation Due Alerter (AIU-OW-03). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the critical component supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-013 Check

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Obligation Due Alerter (AIU-OW-03). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-014 Explain a result

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Obligation Due Alerter (AIU-OW-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-015 Escalate

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Obligation Due Alerter (AIU-OW-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OW-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OW-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OW-016 Explain

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Commitment Evidence Checker (AIU-OW-04). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-017 Draft

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Commitment Evidence Checker (AIU-OW-04). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts agreement. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-018 Check

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Commitment Evidence Checker (AIU-OW-04). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-019 Explain a result

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Commitment Evidence Checker (AIU-OW-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OW-020 Escalate

```
Role: you assist the Obligation Owner at OmniWorks. Use case: Commitment Evidence Checker (AIU-OW-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OW-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OW-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OW-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniWorks. Use case: Contract Performance Scorer (AIU-OW-05). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OW-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniWorks. Use case: Contract Performance Scorer (AIU-OW-05). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract manufacturing contract. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OW-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniWorks. Use case: Contract Performance Scorer (AIU-OW-05). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OW-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniWorks. Use case: Contract Performance Scorer (AIU-OW-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OW-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniWorks. Use case: Contract Performance Scorer (AIU-OW-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OW-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OW-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OW-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Leakage Detector (AIU-OW-06). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Leakage Detector (AIU-OW-06). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the critical component supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-028 Check

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Leakage Detector (AIU-OW-06). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Leakage Detector (AIU-OW-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OW-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniWorks. Use case: Price Leakage Detector (AIU-OW-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OW-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OW-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OW-031 Explain

```
Role: you assist the Category Manager at OmniWorks. Use case: Rebate Threshold Watcher (AIU-OW-07). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OW-032 Draft

```
Role: you assist the Category Manager at OmniWorks. Use case: Rebate Threshold Watcher (AIU-OW-07). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts agreement. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OW-033 Check

```
Role: you assist the Category Manager at OmniWorks. Use case: Rebate Threshold Watcher (AIU-OW-07). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OW-034 Explain a result

```
Role: you assist the Category Manager at OmniWorks. Use case: Rebate Threshold Watcher (AIU-OW-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OW-035 Escalate

```
Role: you assist the Category Manager at OmniWorks. Use case: Rebate Threshold Watcher (AIU-OW-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OW-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OW-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OW-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniWorks. Use case: Clause Deviation Scorer (AIU-OW-08). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OW-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniWorks. Use case: Clause Deviation Scorer (AIU-OW-08). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract manufacturing contract. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OW-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniWorks. Use case: Clause Deviation Scorer (AIU-OW-08). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OW-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniWorks. Use case: Clause Deviation Scorer (AIU-OW-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OW-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniWorks. Use case: Clause Deviation Scorer (AIU-OW-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OW-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OW-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OW-041 Explain

```
Role: you assist the Contract Manager at OmniWorks. Use case: Amendment Impact Explainer (AIU-OW-09). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-042 Draft

```
Role: you assist the Contract Manager at OmniWorks. Use case: Amendment Impact Explainer (AIU-OW-09). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the critical component supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-043 Check

```
Role: you assist the Contract Manager at OmniWorks. Use case: Amendment Impact Explainer (AIU-OW-09). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-044 Explain a result

```
Role: you assist the Contract Manager at OmniWorks. Use case: Amendment Impact Explainer (AIU-OW-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OW-045 Escalate

```
Role: you assist the Contract Manager at OmniWorks. Use case: Amendment Impact Explainer (AIU-OW-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OW-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OW-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OW-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniWorks. Use case: Contract Question Answerer (AIU-OW-10). Explain in plain words what this use case does for electronics, drives and controls categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OW-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniWorks. Use case: Contract Question Answerer (AIU-OW-10). Using only the approved inputs below, draft the output for project subcontracting and field service categories for the aftermarket parts agreement. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OW-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniWorks. Use case: Contract Question Answerer (AIU-OW-10). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OW-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniWorks. Use case: Contract Question Answerer (AIU-OW-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OW-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniWorks. Use case: Contract Question Answerer (AIU-OW-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OW-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OW-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OW-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Renewal Pack Drafter (AIU-OW-11). Explain in plain words what this use case does for castings, forgings and machined component categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Renewal Pack Drafter (AIU-OW-11). Using only the approved inputs below, draft the output for electronics, drives and controls categories for the subcontract manufacturing contract. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Renewal Pack Drafter (AIU-OW-11). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Renewal Pack Drafter (AIU-OW-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OW-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniWorks. Use case: Renewal Pack Drafter (AIU-OW-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OW-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OW-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OW-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain in plain words what this use case does for project subcontracting and field service categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Using only the approved inputs below, draft the output for castings, forgings and machined component categories for the critical component supply agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Check the draft below against capacity commitments as tracked obligations, engineering revision clauses and warranty terms linked to SAP quality notifications. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OW-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniWorks. Use case: Supplier Fairness Auditor (AIU-OW-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
