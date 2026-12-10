# OmniConnect AI prompt library (PROC01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCN-01 Spend Classifier (Recommend)

Owner: AI Spend Classification Owner (OCN-A01). Suggests a category for each spend line from approved rules and history, with a confidence level.

### PR-OCN-001 Explain

```
Role: you assist the AI Spend Classification Owner at OmniConnect. Use case: Spend Classifier (AIU-OCN-01). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCN-002 Draft

```
Role: you assist the AI Spend Classification Owner at OmniConnect. Use case: Spend Classifier (AIU-OCN-01). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the three-year category strategy for handsets and devices. Mark anything you are unsure of.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCN-003 Check

```
Role: you assist the AI Spend Classification Owner at OmniConnect. Use case: Spend Classifier (AIU-OCN-01). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCN-004 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniConnect. Use case: Spend Classifier (AIU-OCN-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCN-005 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniConnect. Use case: Spend Classifier (AIU-OCN-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OCN-02 Category Strategy Drafter (Draft)

Owner: Category Manager (OCN-R02). Drafts a category strategy from the baseline, market notes and business goals, marking assumptions.

### PR-OCN-006 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Category Strategy Drafter (AIU-OCN-02). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCN-007 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Category Strategy Drafter (AIU-OCN-02). Using only the approved inputs below, draft the output for content, media rights and production categories for the content production framework award. Mark anything you are unsure of.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCN-008 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Category Strategy Drafter (AIU-OCN-02). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCN-009 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Category Strategy Drafter (AIU-OCN-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCN-010 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Category Strategy Drafter (AIU-OCN-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-03 Sourcing Request Triage (Recommend)

Owner: Strategic Sourcing Lead (OCN-R03). Suggests the sourcing approach for a request by value and risk, with the rule it applied.

### PR-OCN-011 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Sourcing Request Triage (AIU-OCN-03). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-012 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Sourcing Request Triage (AIU-OCN-03). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the 5G radio equipment sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-013 Check

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Sourcing Request Triage (AIU-OCN-03). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-014 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Sourcing Request Triage (AIU-OCN-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-015 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Sourcing Request Triage (AIU-OCN-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCN-04 Supplier Discovery Assistant (Recommend)

Owner: AI Supplier Discovery Reviewer (OCN-A03). Suggests qualified suppliers not yet invited, with the source of each suggestion.

### PR-OCN-016 Explain

```
Role: you assist the AI Supplier Discovery Reviewer at OmniConnect. Use case: Supplier Discovery Assistant (AIU-OCN-04). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCN-017 Draft

```
Role: you assist the AI Supplier Discovery Reviewer at OmniConnect. Use case: Supplier Discovery Assistant (AIU-OCN-04). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the three-year category strategy for handsets and devices. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCN-018 Check

```
Role: you assist the AI Supplier Discovery Reviewer at OmniConnect. Use case: Supplier Discovery Assistant (AIU-OCN-04). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCN-019 Explain a result

```
Role: you assist the AI Supplier Discovery Reviewer at OmniConnect. Use case: Supplier Discovery Assistant (AIU-OCN-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCN-020 Escalate

```
Role: you assist the AI Supplier Discovery Reviewer at OmniConnect. Use case: Supplier Discovery Assistant (AIU-OCN-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

## AIU-OCN-05 RFx Drafter (Draft)

Owner: Strategic Sourcing Lead (OCN-R03). Drafts RFx sections from approved templates and the agreed specification.

### PR-OCN-021 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: RFx Drafter (AIU-OCN-05). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-022 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: RFx Drafter (AIU-OCN-05). Using only the approved inputs below, draft the output for content, media rights and production categories for the content production framework award. Mark anything you are unsure of.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-023 Check

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: RFx Drafter (AIU-OCN-05). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-024 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: RFx Drafter (AIU-OCN-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-025 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: RFx Drafter (AIU-OCN-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCN-06 Supplier Question Answer Drafter (Draft)

Owner: Strategic Sourcing Lead (OCN-R03). Drafts answers to bidder questions from the RFx and shares nothing beyond it.

### PR-OCN-026 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Supplier Question Answer Drafter (AIU-OCN-06). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-027 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Supplier Question Answer Drafter (AIU-OCN-06). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the 5G radio equipment sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-028 Check

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Supplier Question Answer Drafter (AIU-OCN-06). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-029 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Supplier Question Answer Drafter (AIU-OCN-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-030 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Supplier Question Answer Drafter (AIU-OCN-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCN-07 Bid Comparison Summariser (Draft)

Owner: AI Bid Analysis Steward (OCN-A02). Summarises bids side by side, normalising units and terms, and lists gaps and exceptions.

### PR-OCN-031 Explain

```
Role: you assist the AI Bid Analysis Steward at OmniConnect. Use case: Bid Comparison Summariser (AIU-OCN-07). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCN-032 Draft

```
Role: you assist the AI Bid Analysis Steward at OmniConnect. Use case: Bid Comparison Summariser (AIU-OCN-07). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the three-year category strategy for handsets and devices. Mark anything you are unsure of.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCN-033 Check

```
Role: you assist the AI Bid Analysis Steward at OmniConnect. Use case: Bid Comparison Summariser (AIU-OCN-07). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCN-034 Explain a result

```
Role: you assist the AI Bid Analysis Steward at OmniConnect. Use case: Bid Comparison Summariser (AIU-OCN-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCN-035 Escalate

```
Role: you assist the AI Bid Analysis Steward at OmniConnect. Use case: Bid Comparison Summariser (AIU-OCN-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

## AIU-OCN-08 Scoring Gap Detector (Monitor)

Owner: Technical Evaluator (OCN-R06). Flags large differences between scorers and missing comments before moderation.

### PR-OCN-036 Explain

```
Role: you assist the Technical Evaluator at OmniConnect. Use case: Scoring Gap Detector (AIU-OCN-08). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCN-037 Draft

```
Role: you assist the Technical Evaluator at OmniConnect. Use case: Scoring Gap Detector (AIU-OCN-08). Using only the approved inputs below, draft the output for content, media rights and production categories for the content production framework award. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCN-038 Check

```
Role: you assist the Technical Evaluator at OmniConnect. Use case: Scoring Gap Detector (AIU-OCN-08). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCN-039 Explain a result

```
Role: you assist the Technical Evaluator at OmniConnect. Use case: Scoring Gap Detector (AIU-OCN-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCN-040 Escalate

```
Role: you assist the Technical Evaluator at OmniConnect. Use case: Scoring Gap Detector (AIU-OCN-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

## AIU-OCN-09 Negotiation Brief Preparer (Draft)

Owner: Category Manager (OCN-R02). Prepares a negotiation brief with targets, walk-away points and bidder positions from the evaluation.

### PR-OCN-041 Explain

```
Role: you assist the Category Manager at OmniConnect. Use case: Negotiation Brief Preparer (AIU-OCN-09). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCN-042 Draft

```
Role: you assist the Category Manager at OmniConnect. Use case: Negotiation Brief Preparer (AIU-OCN-09). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the 5G radio equipment sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCN-043 Check

```
Role: you assist the Category Manager at OmniConnect. Use case: Negotiation Brief Preparer (AIU-OCN-09). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCN-044 Explain a result

```
Role: you assist the Category Manager at OmniConnect. Use case: Negotiation Brief Preparer (AIU-OCN-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCN-045 Escalate

```
Role: you assist the Category Manager at OmniConnect. Use case: Negotiation Brief Preparer (AIU-OCN-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

## AIU-OCN-10 Award Recommendation Drafter (Draft)

Owner: Strategic Sourcing Lead (OCN-R03). Drafts the award recommendation with scores, total cost, risks and the reason for the choice.

### PR-OCN-046 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Award Recommendation Drafter (AIU-OCN-10). Explain in plain words what this use case does for content, media rights and production categories, and list what it must never do.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-047 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Award Recommendation Drafter (AIU-OCN-10). Using only the approved inputs below, draft the output for handsets, devices and customer-service outsourcing categories for the three-year category strategy for handsets and devices. Mark anything you are unsure of.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-048 Check

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Award Recommendation Drafter (AIU-OCN-10). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-049 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Award Recommendation Drafter (AIU-OCN-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCN-050 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniConnect. Use case: Award Recommendation Drafter (AIU-OCN-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCN-11 Savings and Leakage Narrator (Draft)

Owner: Spend Analyst (OCN-R04). Drafts a short reading of savings and leakage, labelling scenario and measured figures.

### PR-OCN-051 Explain

```
Role: you assist the Spend Analyst at OmniConnect. Use case: Savings and Leakage Narrator (AIU-OCN-11). Explain in plain words what this use case does for network equipment, towers and fibre categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCN-052 Draft

```
Role: you assist the Spend Analyst at OmniConnect. Use case: Savings and Leakage Narrator (AIU-OCN-11). Using only the approved inputs below, draft the output for content, media rights and production categories for the content production framework award. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCN-053 Check

```
Role: you assist the Spend Analyst at OmniConnect. Use case: Savings and Leakage Narrator (AIU-OCN-11). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCN-054 Explain a result

```
Role: you assist the Spend Analyst at OmniConnect. Use case: Savings and Leakage Narrator (AIU-OCN-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCN-055 Escalate

```
Role: you assist the Spend Analyst at OmniConnect. Use case: Savings and Leakage Narrator (AIU-OCN-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

## AIU-OCN-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCN-A04). Checks whether automated suggestions keep favouring incumbent or large suppliers and reports the pattern.

### PR-OCN-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Explain in plain words what this use case does for handsets, devices and customer-service outsourcing categories, and list what it must never do.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Using only the approved inputs below, draft the output for network equipment, towers and fibre categories for the 5G radio equipment sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Check the draft below against network security and vendor restriction rules, rights-cost approval limits and award sign-off by the network and content leads. List each problem with the line it affects.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCN-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniConnect. Use case: Supplier Fairness Auditor (AIU-OCN-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
