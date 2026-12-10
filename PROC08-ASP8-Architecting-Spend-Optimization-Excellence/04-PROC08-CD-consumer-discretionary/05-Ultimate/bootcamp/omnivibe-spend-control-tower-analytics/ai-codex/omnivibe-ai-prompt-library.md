# OmniVibe AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OVC-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OVC-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OVC-001 Explain

```
Role: you assist the Procurement Data Steward at OmniVibe. Use case: Supplier Name Normaliser (AIU-OVC-01). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVC-002 Draft

```
Role: you assist the Procurement Data Steward at OmniVibe. Use case: Supplier Name Normaliser (AIU-OVC-01). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the store operations spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVC-003 Check

```
Role: you assist the Procurement Data Steward at OmniVibe. Use case: Supplier Name Normaliser (AIU-OVC-01). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVC-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniVibe. Use case: Supplier Name Normaliser (AIU-OVC-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OVC-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniVibe. Use case: Supplier Name Normaliser (AIU-OVC-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OVC-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OVC-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OVC-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniVibe. Use case: Spend Line Classifier (AIU-OVC-02). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVC-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniVibe. Use case: Spend Line Classifier (AIU-OVC-02). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the marketing spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVC-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniVibe. Use case: Spend Line Classifier (AIU-OVC-02). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVC-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniVibe. Use case: Spend Line Classifier (AIU-OVC-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OVC-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniVibe. Use case: Spend Line Classifier (AIU-OVC-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OVC-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OVC-R08). Flags spend lines that appear in more than one source.

### PR-OVC-011 Explain

```
Role: you assist the Data Engineer at OmniVibe. Use case: Duplicate Spend Detector (AIU-OVC-03). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-012 Draft

```
Role: you assist the Data Engineer at OmniVibe. Use case: Duplicate Spend Detector (AIU-OVC-03). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the merchandise spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-013 Check

```
Role: you assist the Data Engineer at OmniVibe. Use case: Duplicate Spend Detector (AIU-OVC-03). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-014 Explain a result

```
Role: you assist the Data Engineer at OmniVibe. Use case: Duplicate Spend Detector (AIU-OVC-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OVC-015 Escalate

```
Role: you assist the Data Engineer at OmniVibe. Use case: Duplicate Spend Detector (AIU-OVC-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OVC-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OVC-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OVC-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniVibe. Use case: Consolidation Opportunity Finder (AIU-OVC-04). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVC-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniVibe. Use case: Consolidation Opportunity Finder (AIU-OVC-04). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the store operations spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVC-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniVibe. Use case: Consolidation Opportunity Finder (AIU-OVC-04). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVC-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniVibe. Use case: Consolidation Opportunity Finder (AIU-OVC-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OVC-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniVibe. Use case: Consolidation Opportunity Finder (AIU-OVC-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OVC-05 Price Variance Finder (Recommend)

Owner: Category Manager (OVC-R02). Finds the same item bought at different prices across units.

### PR-OVC-021 Explain

```
Role: you assist the Category Manager at OmniVibe. Use case: Price Variance Finder (AIU-OVC-05). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-022 Draft

```
Role: you assist the Category Manager at OmniVibe. Use case: Price Variance Finder (AIU-OVC-05). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the marketing spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-023 Check

```
Role: you assist the Category Manager at OmniVibe. Use case: Price Variance Finder (AIU-OVC-05). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-024 Explain a result

```
Role: you assist the Category Manager at OmniVibe. Use case: Price Variance Finder (AIU-OVC-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OVC-025 Escalate

```
Role: you assist the Category Manager at OmniVibe. Use case: Price Variance Finder (AIU-OVC-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OVC-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OVC-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OVC-026 Explain

```
Role: you assist the Finance Business Partner at OmniVibe. Use case: Savings Validator Assistant (AIU-OVC-06). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVC-027 Draft

```
Role: you assist the Finance Business Partner at OmniVibe. Use case: Savings Validator Assistant (AIU-OVC-06). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the merchandise spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVC-028 Check

```
Role: you assist the Finance Business Partner at OmniVibe. Use case: Savings Validator Assistant (AIU-OVC-06). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVC-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniVibe. Use case: Savings Validator Assistant (AIU-OVC-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OVC-030 Escalate

```
Role: you assist the Finance Business Partner at OmniVibe. Use case: Savings Validator Assistant (AIU-OVC-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OVC-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OVC-R06). Flags invoices above contract price with the difference and supplier.

### PR-OVC-031 Explain

```
Role: you assist the Contract Manager at OmniVibe. Use case: Contract Leakage Detector (AIU-OVC-07). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-032 Draft

```
Role: you assist the Contract Manager at OmniVibe. Use case: Contract Leakage Detector (AIU-OVC-07). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the store operations spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-033 Check

```
Role: you assist the Contract Manager at OmniVibe. Use case: Contract Leakage Detector (AIU-OVC-07). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-034 Explain a result

```
Role: you assist the Contract Manager at OmniVibe. Use case: Contract Leakage Detector (AIU-OVC-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OVC-035 Escalate

```
Role: you assist the Contract Manager at OmniVibe. Use case: Contract Leakage Detector (AIU-OVC-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OVC-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OVC-R01). Groups tail spend and suggests the channel to manage it.

### PR-OVC-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniVibe. Use case: Tail Spend Grouper (AIU-OVC-08). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVC-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniVibe. Use case: Tail Spend Grouper (AIU-OVC-08). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the marketing spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVC-038 Check

```
Role: you assist the Spend Analytics Lead at OmniVibe. Use case: Tail Spend Grouper (AIU-OVC-08). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVC-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniVibe. Use case: Tail Spend Grouper (AIU-OVC-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OVC-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniVibe. Use case: Tail Spend Grouper (AIU-OVC-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OVC-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OVC-R04). Alerts when committed plus actual spend nears the budget.

### PR-OVC-041 Explain

```
Role: you assist the Budget Owner at OmniVibe. Use case: Budget Overrun Alerter (AIU-OVC-09). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVC-042 Draft

```
Role: you assist the Budget Owner at OmniVibe. Use case: Budget Overrun Alerter (AIU-OVC-09). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the merchandise spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVC-043 Check

```
Role: you assist the Budget Owner at OmniVibe. Use case: Budget Overrun Alerter (AIU-OVC-09). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVC-044 Explain a result

```
Role: you assist the Budget Owner at OmniVibe. Use case: Budget Overrun Alerter (AIU-OVC-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OVC-045 Escalate

```
Role: you assist the Budget Owner at OmniVibe. Use case: Budget Overrun Alerter (AIU-OVC-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OVC-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OVC-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OVC-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniVibe. Use case: Spend Story Drafter (AIU-OVC-10). Explain in plain words what this use case does for store fit-out, fixtures and facilities categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVC-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniVibe. Use case: Spend Story Drafter (AIU-OVC-10). Using only the approved inputs below, draft the output for marketing, packaging and e-commerce logistics categories for the store operations spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVC-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniVibe. Use case: Spend Story Drafter (AIU-OVC-10). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVC-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniVibe. Use case: Spend Story Drafter (AIU-OVC-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OVC-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniVibe. Use case: Spend Story Drafter (AIU-OVC-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OVC-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OVC-R11). Lists users with access to supplier prices outside their role.

### PR-OVC-051 Explain

```
Role: you assist the Data Protection Officer at OmniVibe. Use case: Price Data Access Checker (AIU-OVC-11). Explain in plain words what this use case does for apparel, footwear and private-label categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVC-052 Draft

```
Role: you assist the Data Protection Officer at OmniVibe. Use case: Price Data Access Checker (AIU-OVC-11). Using only the approved inputs below, draft the output for store fit-out, fixtures and facilities categories for the marketing spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVC-053 Check

```
Role: you assist the Data Protection Officer at OmniVibe. Use case: Price Data Access Checker (AIU-OVC-11). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVC-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniVibe. Use case: Price Data Access Checker (AIU-OVC-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OVC-055 Escalate

```
Role: you assist the Data Protection Officer at OmniVibe. Use case: Price Data Access Checker (AIU-OVC-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OVC-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OVC-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OVC-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Targeting Fairness Auditor (AIU-OVC-12). Explain in plain words what this use case does for marketing, packaging and e-commerce logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Targeting Fairness Auditor (AIU-OVC-12). Using only the approved inputs below, draft the output for apparel, footwear and private-label categories for the merchandise spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Targeting Fairness Auditor (AIU-OVC-12). Check the draft below against season budgets, marketing fee caps and store-level cost allocation. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Targeting Fairness Auditor (AIU-OVC-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OVC-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniVibe. Use case: Supplier Targeting Fairness Auditor (AIU-OVC-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
