# OmniHealth AI prompt library (PROC01)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OHS-01 Spend Classifier (Recommend)

Owner: AI Spend Classification Owner (OHS-A01). Suggests a category for each spend line from approved rules and history, with a confidence level.

### PR-OHS-001 Explain

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Classifier (AIU-OHS-01). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-002 Draft

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Classifier (AIU-OHS-01). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the three-year category strategy for clinical consumables. Mark anything you are unsure of.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-003 Check

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Classifier (AIU-OHS-01). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-004 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Classifier (AIU-OHS-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OHS-005 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniHealth. Use case: Spend Classifier (AIU-OHS-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change the spend record or budget. The spend analyst confirms low-confidence lines.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OHS-02 Category Strategy Drafter (Draft)

Owner: Category Manager (OHS-R02). Drafts a category strategy from the baseline, market notes and business goals, marking assumptions.

### PR-OHS-006 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Strategy Drafter (AIU-OHS-02). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OHS-007 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Strategy Drafter (AIU-OHS-02). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the laboratory consumables framework award. Mark anything you are unsure of.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OHS-008 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Strategy Drafter (AIU-OHS-02). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OHS-009 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Strategy Drafter (AIU-OHS-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

### PR-OHS-010 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Category Strategy Drafter (AIU-OHS-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve or publish a strategy. The category manager edits and owns the strategy.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-03 Sourcing Request Triage (Recommend)

Owner: Strategic Sourcing Lead (OHS-R03). Suggests the sourcing approach for a request by value and risk, with the rule it applied.

### PR-OHS-011 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Sourcing Request Triage (AIU-OHS-03). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-012 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Sourcing Request Triage (AIU-OHS-03). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the orthopaedic implant sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-013 Check

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Sourcing Request Triage (AIU-OHS-03). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-014 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Sourcing Request Triage (AIU-OHS-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-015 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Sourcing Request Triage (AIU-OHS-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve a sourcing plan. The sourcing lead decides the route.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OHS-04 Supplier Discovery Assistant (Recommend)

Owner: AI Supplier Discovery Reviewer (OHS-A03). Suggests qualified suppliers not yet invited, with the source of each suggestion.

### PR-OHS-016 Explain

```
Role: you assist the AI Supplier Discovery Reviewer at OmniHealth. Use case: Supplier Discovery Assistant (AIU-OHS-04). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OHS-017 Draft

```
Role: you assist the AI Supplier Discovery Reviewer at OmniHealth. Use case: Supplier Discovery Assistant (AIU-OHS-04). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the three-year category strategy for clinical consumables. Mark anything you are unsure of.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OHS-018 Check

```
Role: you assist the AI Supplier Discovery Reviewer at OmniHealth. Use case: Supplier Discovery Assistant (AIU-OHS-04). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OHS-019 Explain a result

```
Role: you assist the AI Supplier Discovery Reviewer at OmniHealth. Use case: Supplier Discovery Assistant (AIU-OHS-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

### PR-OHS-020 Escalate

```
Role: you assist the AI Supplier Discovery Reviewer at OmniHealth. Use case: Supplier Discovery Assistant (AIU-OHS-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: invite a supplier. A person checks and decides each invitation.

Human check: AI Supplier Discovery Reviewer reviews the output before any use.

## AIU-OHS-05 RFx Drafter (Draft)

Owner: Strategic Sourcing Lead (OHS-R03). Drafts RFx sections from approved templates and the agreed specification.

### PR-OHS-021 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: RFx Drafter (AIU-OHS-05). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-022 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: RFx Drafter (AIU-OHS-05). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the laboratory consumables framework award. Mark anything you are unsure of.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-023 Check

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: RFx Drafter (AIU-OHS-05). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-024 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: RFx Drafter (AIU-OHS-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-025 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: RFx Drafter (AIU-OHS-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish an rfx. The business owner and sourcing lead sign off before publishing.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OHS-06 Supplier Question Answer Drafter (Draft)

Owner: Strategic Sourcing Lead (OHS-R03). Drafts answers to bidder questions from the RFx and shares nothing beyond it.

### PR-OHS-026 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Supplier Question Answer Drafter (AIU-OHS-06). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-027 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Supplier Question Answer Drafter (AIU-OHS-06). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the orthopaedic implant sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-028 Check

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Supplier Question Answer Drafter (AIU-OHS-06). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-029 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Supplier Question Answer Drafter (AIU-OHS-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-030 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Supplier Question Answer Drafter (AIU-OHS-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: send an answer to one bidder only. Answers go to all bidders after review.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OHS-07 Bid Comparison Summariser (Draft)

Owner: AI Bid Analysis Steward (OHS-A02). Summarises bids side by side, normalising units and terms, and lists gaps and exceptions.

### PR-OHS-031 Explain

```
Role: you assist the AI Bid Analysis Steward at OmniHealth. Use case: Bid Comparison Summariser (AIU-OHS-07). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OHS-032 Draft

```
Role: you assist the AI Bid Analysis Steward at OmniHealth. Use case: Bid Comparison Summariser (AIU-OHS-07). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the three-year category strategy for clinical consumables. Mark anything you are unsure of.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OHS-033 Check

```
Role: you assist the AI Bid Analysis Steward at OmniHealth. Use case: Bid Comparison Summariser (AIU-OHS-07). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OHS-034 Explain a result

```
Role: you assist the AI Bid Analysis Steward at OmniHealth. Use case: Bid Comparison Summariser (AIU-OHS-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

### PR-OHS-035 Escalate

```
Role: you assist the AI Bid Analysis Steward at OmniHealth. Use case: Bid Comparison Summariser (AIU-OHS-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: score or rank bids. Scorers score; the summary is input only.

Human check: AI Bid Analysis Steward reviews the output before any use.

## AIU-OHS-08 Scoring Gap Detector (Monitor)

Owner: Technical Evaluator (OHS-R06). Flags large differences between scorers and missing comments before moderation.

### PR-OHS-036 Explain

```
Role: you assist the Technical Evaluator at OmniHealth. Use case: Scoring Gap Detector (AIU-OHS-08). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OHS-037 Draft

```
Role: you assist the Technical Evaluator at OmniHealth. Use case: Scoring Gap Detector (AIU-OHS-08). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the laboratory consumables framework award. Mark anything you are unsure of.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OHS-038 Check

```
Role: you assist the Technical Evaluator at OmniHealth. Use case: Scoring Gap Detector (AIU-OHS-08). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OHS-039 Explain a result

```
Role: you assist the Technical Evaluator at OmniHealth. Use case: Scoring Gap Detector (AIU-OHS-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

### PR-OHS-040 Escalate

```
Role: you assist the Technical Evaluator at OmniHealth. Use case: Scoring Gap Detector (AIU-OHS-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a score. Flags only; scorers explain or adjust.

Human check: Technical Evaluator reviews the output before any use.

## AIU-OHS-09 Negotiation Brief Preparer (Draft)

Owner: Category Manager (OHS-R02). Prepares a negotiation brief with targets, walk-away points and bidder positions from the evaluation.

### PR-OHS-041 Explain

```
Role: you assist the Category Manager at OmniHealth. Use case: Negotiation Brief Preparer (AIU-OHS-09). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OHS-042 Draft

```
Role: you assist the Category Manager at OmniHealth. Use case: Negotiation Brief Preparer (AIU-OHS-09). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the orthopaedic implant sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OHS-043 Check

```
Role: you assist the Category Manager at OmniHealth. Use case: Negotiation Brief Preparer (AIU-OHS-09). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OHS-044 Explain a result

```
Role: you assist the Category Manager at OmniHealth. Use case: Negotiation Brief Preparer (AIU-OHS-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

### PR-OHS-045 Escalate

```
Role: you assist the Category Manager at OmniHealth. Use case: Negotiation Brief Preparer (AIU-OHS-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: make an offer to a bidder. The negotiator decides every offer.

Human check: Category Manager reviews the output before any use.

## AIU-OHS-10 Award Recommendation Drafter (Draft)

Owner: Strategic Sourcing Lead (OHS-R03). Drafts the award recommendation with scores, total cost, risks and the reason for the choice.

### PR-OHS-046 Explain

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Award Recommendation Drafter (AIU-OHS-10). Explain in plain words what this use case does for pharmaceuticals and laboratory supplies categories, and list what it must never do.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-047 Draft

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Award Recommendation Drafter (AIU-OHS-10). Using only the approved inputs below, draft the output for facilities, clinical services and research categories for the three-year category strategy for clinical consumables. Mark anything you are unsure of.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-048 Check

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Award Recommendation Drafter (AIU-OHS-10). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-049 Explain a result

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Award Recommendation Drafter (AIU-OHS-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

### PR-OHS-050 Escalate

```
Role: you assist the Strategic Sourcing Lead at OmniHealth. Use case: Award Recommendation Drafter (AIU-OHS-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an award. The sourcing committee approves.

Human check: Strategic Sourcing Lead reviews the output before any use.

## AIU-OHS-11 Savings and Leakage Narrator (Draft)

Owner: Spend Analyst (OHS-R04). Drafts a short reading of savings and leakage, labelling scenario and measured figures.

### PR-OHS-051 Explain

```
Role: you assist the Spend Analyst at OmniHealth. Use case: Savings and Leakage Narrator (AIU-OHS-11). Explain in plain words what this use case does for medical devices, implants and clinical consumables categories, and list what it must never do.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OHS-052 Draft

```
Role: you assist the Spend Analyst at OmniHealth. Use case: Savings and Leakage Narrator (AIU-OHS-11). Using only the approved inputs below, draft the output for pharmaceuticals and laboratory supplies categories for the laboratory consumables framework award. Mark anything you are unsure of.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OHS-053 Check

```
Role: you assist the Spend Analyst at OmniHealth. Use case: Savings and Leakage Narrator (AIU-OHS-11). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OHS-054 Explain a result

```
Role: you assist the Spend Analyst at OmniHealth. Use case: Savings and Leakage Narrator (AIU-OHS-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

### PR-OHS-055 Escalate

```
Role: you assist the Spend Analyst at OmniHealth. Use case: Savings and Leakage Narrator (AIU-OHS-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish figures without review. Uses supplied figures only; a person checks before use.

Human check: Spend Analyst reviews the output before any use.

## AIU-OHS-12 Supplier Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OHS-A04). Checks whether automated suggestions keep favouring incumbent or large suppliers and reports the pattern.

### PR-OHS-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain in plain words what this use case does for facilities, clinical services and research categories, and list what it must never do.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Using only the approved inputs below, draft the output for medical devices, implants and clinical consumables categories for the orthopaedic implant sourcing event. Mark anything you are unsure of.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Check the draft below against clinical evaluation of every product change, regulatory approval checks and award sign-off by the value analysis committee. List each problem with the line it affects.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OHS-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniHealth. Use case: Supplier Fairness Auditor (AIU-OHS-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule or an invitation list. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
