# OmniCapital AI prompt library (PROC01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OCF-01 Spend Classifier (Recommend)

Owner: AI Spend Classification Owner (OCF-A01). Suggests a category for each spend line from approved rules and history, with a confidence level.

### PR-OCF-001 Explain

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Classifier (AIU-OCF-01). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-002 Draft

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Classifier (AIU-OCF-01). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the three-year category strategy for professional services. Mark anything you are unsure of.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-003 Check

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Classifier (AIU-OCF-01). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-004 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Classifier (AIU-OCF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OCF-005 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniCapital. Use case: Spend Classifier (AIU-OCF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OCF-02 Category Strategy Drafter (Draft)

Owner: Category Manager (OCF-R02). Drafts a category strategy from the baseline, market notes and business goals, marking assumptions.

### PR-OCF-006 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Strategy Drafter (AIU-OCF-02). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCF-007 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Strategy Drafter (AIU-OCF-02). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the claims-handling outsourcing award. Mark anything you are unsure of.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCF-008 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Strategy Drafter (AIU-OCF-02). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCF-009 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Strategy Drafter (AIU-OCF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OCF-010 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Category Strategy Drafter (AIU-OCF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-03 Sourcing Request Triage (Recommend)

Owner: Strategic Sourcing Lead (OCF-R03). Suggests the sourcing approach for a request by value and risk, with the rule it applied.

### PR-OCF-011 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Sourcing Request Triage (AIU-OCF-03). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-012 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Sourcing Request Triage (AIU-OCF-03). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the core-banking software renewal sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-013 Check

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Sourcing Request Triage (AIU-OCF-03). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-014 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Sourcing Request Triage (AIU-OCF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-015 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Sourcing Request Triage (AIU-OCF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCF-04 Supplier Discovery Assistant (Recommend)

Owner: AI Supplier Discovery Reviewer (OCF-A03). Suggests qualified suppliers not yet invited, with the source of each suggestion.

### PR-OCF-016 Explain

```
Role: you assist the AI Supplier Discovery Reviewer at OmniCapital. Use case: Supplier Discovery Assistant (AIU-OCF-04). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCF-017 Draft

```
Role: you assist the AI Supplier Discovery Reviewer at OmniCapital. Use case: Supplier Discovery Assistant (AIU-OCF-04). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the three-year category strategy for professional services. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCF-018 Check

```
Role: you assist the AI Supplier Discovery Reviewer at OmniCapital. Use case: Supplier Discovery Assistant (AIU-OCF-04). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCF-019 Explain a result

```
Role: you assist the AI Supplier Discovery Reviewer at OmniCapital. Use case: Supplier Discovery Assistant (AIU-OCF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OCF-020 Escalate

```
Role: you assist the AI Supplier Discovery Reviewer at OmniCapital. Use case: Supplier Discovery Assistant (AIU-OCF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

## AIU-OCF-05 RFx Drafter (Draft)

Owner: Strategic Sourcing Lead (OCF-R03). Drafts RFx sections from approved templates and the agreed specification.

### PR-OCF-021 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: RFx Drafter (AIU-OCF-05). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-022 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: RFx Drafter (AIU-OCF-05). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the claims-handling outsourcing award. Mark anything you are unsure of.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-023 Check

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: RFx Drafter (AIU-OCF-05). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-024 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: RFx Drafter (AIU-OCF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-025 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: RFx Drafter (AIU-OCF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCF-06 Supplier Question Answer Drafter (Draft)

Owner: Strategic Sourcing Lead (OCF-R03). Drafts answers to bidder questions from the RFx and shares nothing beyond it.

### PR-OCF-026 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Supplier Question Answer Drafter (AIU-OCF-06). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-027 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Supplier Question Answer Drafter (AIU-OCF-06). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the core-banking software renewal sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-028 Check

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Supplier Question Answer Drafter (AIU-OCF-06). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-029 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Supplier Question Answer Drafter (AIU-OCF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-030 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Supplier Question Answer Drafter (AIU-OCF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCF-07 Bid Comparison Summariser (Draft)

Owner: AI Bid Analysis Steward (OCF-A02). Summarises bids side by side, normalising units and terms, and lists gaps and exceptions.

### PR-OCF-031 Explain

```
Role: you assist the AI Bid Analysis Steward at OmniCapital. Use case: Bid Comparison Summariser (AIU-OCF-07). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCF-032 Draft

```
Role: you assist the AI Bid Analysis Steward at OmniCapital. Use case: Bid Comparison Summariser (AIU-OCF-07). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the three-year category strategy for professional services. Mark anything you are unsure of.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCF-033 Check

```
Role: you assist the AI Bid Analysis Steward at OmniCapital. Use case: Bid Comparison Summariser (AIU-OCF-07). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCF-034 Explain a result

```
Role: you assist the AI Bid Analysis Steward at OmniCapital. Use case: Bid Comparison Summariser (AIU-OCF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OCF-035 Escalate

```
Role: you assist the AI Bid Analysis Steward at OmniCapital. Use case: Bid Comparison Summariser (AIU-OCF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

## AIU-OCF-08 Scoring Gap Detector (Monitor)

Owner: Technical Evaluator (OCF-R06). Flags large differences between scorers and missing comments before moderation.

### PR-OCF-036 Explain

```
Role: you assist the Technical Evaluator at OmniCapital. Use case: Scoring Gap Detector (AIU-OCF-08). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCF-037 Draft

```
Role: you assist the Technical Evaluator at OmniCapital. Use case: Scoring Gap Detector (AIU-OCF-08). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the claims-handling outsourcing award. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCF-038 Check

```
Role: you assist the Technical Evaluator at OmniCapital. Use case: Scoring Gap Detector (AIU-OCF-08). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCF-039 Explain a result

```
Role: you assist the Technical Evaluator at OmniCapital. Use case: Scoring Gap Detector (AIU-OCF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OCF-040 Escalate

```
Role: you assist the Technical Evaluator at OmniCapital. Use case: Scoring Gap Detector (AIU-OCF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

## AIU-OCF-09 Negotiation Brief Preparer (Draft)

Owner: Category Manager (OCF-R02). Prepares a negotiation brief with targets, walk-away points and bidder positions from the evaluation.

### PR-OCF-041 Explain

```
Role: you assist the Category Manager at OmniCapital. Use case: Negotiation Brief Preparer (AIU-OCF-09). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCF-042 Draft

```
Role: you assist the Category Manager at OmniCapital. Use case: Negotiation Brief Preparer (AIU-OCF-09). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the core-banking software renewal sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCF-043 Check

```
Role: you assist the Category Manager at OmniCapital. Use case: Negotiation Brief Preparer (AIU-OCF-09). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCF-044 Explain a result

```
Role: you assist the Category Manager at OmniCapital. Use case: Negotiation Brief Preparer (AIU-OCF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OCF-045 Escalate

```
Role: you assist the Category Manager at OmniCapital. Use case: Negotiation Brief Preparer (AIU-OCF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

## AIU-OCF-10 Award Recommendation Drafter (Draft)

Owner: Strategic Sourcing Lead (OCF-R03). Drafts the award recommendation with scores, total cost, risks and the reason for the choice.

### PR-OCF-046 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Award Recommendation Drafter (AIU-OCF-10). Explain in plain words what this use case does for outsourcing, operations and claims service categories, and list what it must never do.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-047 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Award Recommendation Drafter (AIU-OCF-10). Using only the approved inputs below, draft the output for professional services, marketing and facilities categories for the three-year category strategy for professional services. Mark anything you are unsure of.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-048 Check

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Award Recommendation Drafter (AIU-OCF-10). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-049 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Award Recommendation Drafter (AIU-OCF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OCF-050 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniCapital. Use case: Award Recommendation Drafter (AIU-OCF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OCF-11 Savings and Leakage Narrator (Draft)

Owner: Spend Analyst (OCF-R04). Drafts a short reading of savings and leakage, labelling scenario and measured figures.

### PR-OCF-051 Explain

```
Role: you assist the Spend Analyst at OmniCapital. Use case: Savings and Leakage Narrator (AIU-OCF-11). Explain in plain words what this use case does for technology, software and cloud service categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCF-052 Draft

```
Role: you assist the Spend Analyst at OmniCapital. Use case: Savings and Leakage Narrator (AIU-OCF-11). Using only the approved inputs below, draft the output for outsourcing, operations and claims service categories for the claims-handling outsourcing award. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCF-053 Check

```
Role: you assist the Spend Analyst at OmniCapital. Use case: Savings and Leakage Narrator (AIU-OCF-11). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCF-054 Explain a result

```
Role: you assist the Spend Analyst at OmniCapital. Use case: Savings and Leakage Narrator (AIU-OCF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OCF-055 Escalate

```
Role: you assist the Spend Analyst at OmniCapital. Use case: Savings and Leakage Narrator (AIU-OCF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

## AIU-OCF-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OCF-A04). Checks whether automated suggestions keep favouring incumbent or large suppliers and reports the pattern.

### PR-OCF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain in plain words what this use case does for professional services, marketing and facilities categories, and list what it must never do.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Using only the approved inputs below, draft the output for technology, software and cloud service categories for the core-banking software renewal sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Check the draft below against outsourcing and third-party risk rules, data-location requirements and award sign-off by the procurement committee and the Chief Risk Officer. List each problem with the line it affects.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OCF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniCapital. Use case: Supplier Fairness Auditor (AIU-OCF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
