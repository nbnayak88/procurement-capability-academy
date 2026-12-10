# OmniVibe AI prompt library (PROC04)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Relationship Segment Recommender (Recommend)

Owner: Category Manager (OVC-R04). Suggests a relationship segment for each supplier from spend, risk and contract value, with the reason.

### PR-OVC-001 Explain

```
Role: you assist the Category Manager at OmniVibe. Use case: Relationship Segment Recommender (AIU-OVC-01). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Category Manager at OmniVibe. Use case: Relationship Segment Recommender (AIU-OVC-01). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the logistics services contract. Mark anything you are unsure of.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Category Manager at OmniVibe. Use case: Relationship Segment Recommender (AIU-OVC-01). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Category Manager at OmniVibe. Use case: Relationship Segment Recommender (AIU-OVC-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Category Manager at OmniVibe. Use case: Relationship Segment Recommender (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a segment. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVC-02 Obligation Extractor (Draft)

Owner: AI Obligation Extraction Owner (OVC-A01). Extracts obligations, dates and owners from signed contracts with the clause cited.

### PR-OVC-006 Explain

```
Role: you assist the AI Obligation Extraction Owner at OmniVibe. Use case: Obligation Extractor (AIU-OVC-02). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Obligation Extraction Owner at OmniVibe. Use case: Obligation Extractor (AIU-OVC-02). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out framework. Mark anything you are unsure of.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Obligation Extraction Owner at OmniVibe. Use case: Obligation Extractor (AIU-OVC-02). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Obligation Extraction Owner at OmniVibe. Use case: Obligation Extractor (AIU-OVC-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Obligation Extraction Owner at OmniVibe. Use case: Obligation Extractor (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: create a tracked obligation without review. A person confirms each one.

Human check: AI Obligation Extraction Owner reviews the output before any use.

## AIU-OVC-03 Obligation Due Alerter (Monitor)

Owner: Obligation Owner (OVC-R03). Warns owners before obligations fall due and flags missed ones.

### PR-OVC-011 Explain

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Obligation Due Alerter (AIU-OVC-03). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Obligation Due Alerter (AIU-OVC-03). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the season manufacturing agreement. Mark anything you are unsure of.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Obligation Due Alerter (AIU-OVC-03). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Obligation Due Alerter (AIU-OVC-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Obligation Due Alerter (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: mark an obligation met. The owner records the evidence.

Human check: Obligation Owner reviews the output before any use.

## AIU-OVC-04 Commitment Evidence Checker (Recommend)

Owner: Obligation Owner (OVC-R03). Checks uploaded certificates and proofs against the commitment and expiry date.

### PR-OVC-016 Explain

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Commitment Evidence Checker (AIU-OVC-04). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Commitment Evidence Checker (AIU-OVC-04). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the logistics services contract. Mark anything you are unsure of.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Commitment Evidence Checker (AIU-OVC-04). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Commitment Evidence Checker (AIU-OVC-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the Obligation Owner at OmniVibe. Use case: Commitment Evidence Checker (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: accept evidence. The owner accepts or rejects.

Human check: Obligation Owner reviews the output before any use.

## AIU-OVC-05 Contract Performance Scorer (Monitor)

Owner: Supplier Performance Analyst (OVC-R08). Compares SAP delivery and quality facts with contract service levels.

### PR-OVC-021 Explain

```
Role: you assist the Supplier Performance Analyst at OmniVibe. Use case: Contract Performance Scorer (AIU-OVC-05). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Supplier Performance Analyst at OmniVibe. Use case: Contract Performance Scorer (AIU-OVC-05). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out framework. Mark anything you are unsure of.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Supplier Performance Analyst at OmniVibe. Use case: Contract Performance Scorer (AIU-OVC-05). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Supplier Performance Analyst at OmniVibe. Use case: Contract Performance Scorer (AIU-OVC-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Supplier Performance Analyst at OmniVibe. Use case: Contract Performance Scorer (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: apply a service credit. Payables and the relationship manager decide.

Human check: Supplier Performance Analyst reviews the output before any use.

## AIU-OVC-06 Price Leakage Detector (Monitor)

Owner: Accounts Payable Lead (OVC-R07). Flags invoice prices above contract prices or tiers, with the clause shown.

### PR-OVC-026 Explain

```
Role: you assist the Accounts Payable Lead at OmniVibe. Use case: Price Leakage Detector (AIU-OVC-06). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Accounts Payable Lead at OmniVibe. Use case: Price Leakage Detector (AIU-OVC-06). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the season manufacturing agreement. Mark anything you are unsure of.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Accounts Payable Lead at OmniVibe. Use case: Price Leakage Detector (AIU-OVC-06). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Accounts Payable Lead at OmniVibe. Use case: Price Leakage Detector (AIU-OVC-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Accounts Payable Lead at OmniVibe. Use case: Price Leakage Detector (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a payment. Payables decides.

Human check: Accounts Payable Lead reviews the output before any use.

## AIU-OVC-07 Rebate Threshold Watcher (Monitor)

Owner: Category Manager (OVC-R04). Tracks volume against rebate thresholds and prompts a claim.

### PR-OVC-031 Explain

```
Role: you assist the Category Manager at OmniVibe. Use case: Rebate Threshold Watcher (AIU-OVC-07). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Category Manager at OmniVibe. Use case: Rebate Threshold Watcher (AIU-OVC-07). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the logistics services contract. Mark anything you are unsure of.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Category Manager at OmniVibe. Use case: Rebate Threshold Watcher (AIU-OVC-07). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Category Manager at OmniVibe. Use case: Rebate Threshold Watcher (AIU-OVC-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Category Manager at OmniVibe. Use case: Rebate Threshold Watcher (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send a claim to a supplier. The category manager sends.

Human check: Category Manager reviews the output before any use.

## AIU-OVC-08 Clause Deviation Scorer (Recommend)

Owner: AI Contract Risk Steward (OVC-A02). Scores clause deviations against the approved library and lists the risk.

### PR-OVC-036 Explain

```
Role: you assist the AI Contract Risk Steward at OmniVibe. Use case: Clause Deviation Scorer (AIU-OVC-08). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the AI Contract Risk Steward at OmniVibe. Use case: Clause Deviation Scorer (AIU-OVC-08). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out framework. Mark anything you are unsure of.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the AI Contract Risk Steward at OmniVibe. Use case: Clause Deviation Scorer (AIU-OVC-08). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the AI Contract Risk Steward at OmniVibe. Use case: Clause Deviation Scorer (AIU-OVC-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the AI Contract Risk Steward at OmniVibe. Use case: Clause Deviation Scorer (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a deviation. Legal decides.

Human check: AI Contract Risk Steward reviews the output before any use.

## AIU-OVC-09 Amendment Impact Explainer (Draft)

Owner: Contract Manager (OVC-R02). Explains in plain words what an amendment changes in prices, obligations and SAP.

### PR-OVC-041 Explain

```
Role: you assist the Contract Manager at OmniVibe. Use case: Amendment Impact Explainer (AIU-OVC-09). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Contract Manager at OmniVibe. Use case: Amendment Impact Explainer (AIU-OVC-09). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the season manufacturing agreement. Mark anything you are unsure of.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Contract Manager at OmniVibe. Use case: Amendment Impact Explainer (AIU-OVC-09). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Contract Manager at OmniVibe. Use case: Amendment Impact Explainer (AIU-OVC-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Contract Manager at OmniVibe. Use case: Amendment Impact Explainer (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an amendment. The contract manager and approvers decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OVC-10 Contract Question Answerer (Draft)

Owner: AI Contract Answer Reviewer (OVC-A03). Answers questions about contract terms for buyers, citing the clause.

### PR-OVC-046 Explain

```
Role: you assist the AI Contract Answer Reviewer at OmniVibe. Use case: Contract Question Answerer (AIU-OVC-10). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the AI Contract Answer Reviewer at OmniVibe. Use case: Contract Question Answerer (AIU-OVC-10). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the logistics services contract. Mark anything you are unsure of.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the AI Contract Answer Reviewer at OmniVibe. Use case: Contract Question Answerer (AIU-OVC-10). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the AI Contract Answer Reviewer at OmniVibe. Use case: Contract Question Answerer (AIU-OVC-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the AI Contract Answer Reviewer at OmniVibe. Use case: Contract Question Answerer (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: give a legal opinion. A person checks before sharing externally.

Human check: AI Contract Answer Reviewer reviews the output before any use.

## AIU-OVC-11 Renewal Pack Drafter (Draft)

Owner: Supplier Relationship Manager (OVC-R01). Drafts the renewal pack from obligations, performance, risk and leakage, labelling scenario and measured figures.

### PR-OVC-051 Explain

```
Role: you assist the Supplier Relationship Manager at OmniVibe. Use case: Renewal Pack Drafter (AIU-OVC-11). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Supplier Relationship Manager at OmniVibe. Use case: Renewal Pack Drafter (AIU-OVC-11). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the store fit-out framework. Mark anything you are unsure of.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Supplier Relationship Manager at OmniVibe. Use case: Renewal Pack Drafter (AIU-OVC-11). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Supplier Relationship Manager at OmniVibe. Use case: Renewal Pack Drafter (AIU-OVC-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Supplier Relationship Manager at OmniVibe. Use case: Renewal Pack Drafter (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: renew a contract. The relationship manager and category manager decide.

Human check: Supplier Relationship Manager reviews the output before any use.

## AIU-OVC-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether risk scores and alerts burden small suppliers more often.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the season manufacturing agreement. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Fairness Auditor (AIU-OVC-12). Check the draft below against ethical sourcing clauses with audit rights, season delivery penalties and volume rebates claimed on time. List each problem with the line it affects.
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
