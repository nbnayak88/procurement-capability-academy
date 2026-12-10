# OmniSpace AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OSP-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OSP-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OSP-001 Explain

```
Role: you assist the Procurement Data Steward at OmniSpace. Use case: Supplier Name Normaliser (AIU-OSP-01). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OSP-002 Draft

```
Role: you assist the Procurement Data Steward at OmniSpace. Use case: Supplier Name Normaliser (AIU-OSP-01). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OSP-003 Check

```
Role: you assist the Procurement Data Steward at OmniSpace. Use case: Supplier Name Normaliser (AIU-OSP-01). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OSP-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniSpace. Use case: Supplier Name Normaliser (AIU-OSP-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OSP-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniSpace. Use case: Supplier Name Normaliser (AIU-OSP-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OSP-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OSP-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OSP-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniSpace. Use case: Spend Line Classifier (AIU-OSP-02). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OSP-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniSpace. Use case: Spend Line Classifier (AIU-OSP-02). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OSP-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniSpace. Use case: Spend Line Classifier (AIU-OSP-02). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OSP-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniSpace. Use case: Spend Line Classifier (AIU-OSP-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OSP-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniSpace. Use case: Spend Line Classifier (AIU-OSP-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OSP-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OSP-R08). Flags spend lines that appear in more than one source.

### PR-OSP-011 Explain

```
Role: you assist the Data Engineer at OmniSpace. Use case: Duplicate Spend Detector (AIU-OSP-03). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-012 Draft

```
Role: you assist the Data Engineer at OmniSpace. Use case: Duplicate Spend Detector (AIU-OSP-03). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-013 Check

```
Role: you assist the Data Engineer at OmniSpace. Use case: Duplicate Spend Detector (AIU-OSP-03). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-014 Explain a result

```
Role: you assist the Data Engineer at OmniSpace. Use case: Duplicate Spend Detector (AIU-OSP-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OSP-015 Escalate

```
Role: you assist the Data Engineer at OmniSpace. Use case: Duplicate Spend Detector (AIU-OSP-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OSP-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OSP-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OSP-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniSpace. Use case: Consolidation Opportunity Finder (AIU-OSP-04). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OSP-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniSpace. Use case: Consolidation Opportunity Finder (AIU-OSP-04). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OSP-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniSpace. Use case: Consolidation Opportunity Finder (AIU-OSP-04). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OSP-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniSpace. Use case: Consolidation Opportunity Finder (AIU-OSP-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OSP-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniSpace. Use case: Consolidation Opportunity Finder (AIU-OSP-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OSP-05 Price Variance Finder (Recommend)

Owner: Category Manager (OSP-R02). Finds the same item bought at different prices across units.

### PR-OSP-021 Explain

```
Role: you assist the Category Manager at OmniSpace. Use case: Price Variance Finder (AIU-OSP-05). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-022 Draft

```
Role: you assist the Category Manager at OmniSpace. Use case: Price Variance Finder (AIU-OSP-05). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-023 Check

```
Role: you assist the Category Manager at OmniSpace. Use case: Price Variance Finder (AIU-OSP-05). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-024 Explain a result

```
Role: you assist the Category Manager at OmniSpace. Use case: Price Variance Finder (AIU-OSP-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OSP-025 Escalate

```
Role: you assist the Category Manager at OmniSpace. Use case: Price Variance Finder (AIU-OSP-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OSP-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OSP-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OSP-026 Explain

```
Role: you assist the Finance Business Partner at OmniSpace. Use case: Savings Validator Assistant (AIU-OSP-06). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OSP-027 Draft

```
Role: you assist the Finance Business Partner at OmniSpace. Use case: Savings Validator Assistant (AIU-OSP-06). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OSP-028 Check

```
Role: you assist the Finance Business Partner at OmniSpace. Use case: Savings Validator Assistant (AIU-OSP-06). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OSP-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniSpace. Use case: Savings Validator Assistant (AIU-OSP-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OSP-030 Escalate

```
Role: you assist the Finance Business Partner at OmniSpace. Use case: Savings Validator Assistant (AIU-OSP-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OSP-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OSP-R06). Flags invoices above contract price with the difference and supplier.

### PR-OSP-031 Explain

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Leakage Detector (AIU-OSP-07). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-032 Draft

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Leakage Detector (AIU-OSP-07). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-033 Check

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Leakage Detector (AIU-OSP-07). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-034 Explain a result

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Leakage Detector (AIU-OSP-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OSP-035 Escalate

```
Role: you assist the Contract Manager at OmniSpace. Use case: Contract Leakage Detector (AIU-OSP-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OSP-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OSP-R01). Groups tail spend and suggests the channel to manage it.

### PR-OSP-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniSpace. Use case: Tail Spend Grouper (AIU-OSP-08). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OSP-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniSpace. Use case: Tail Spend Grouper (AIU-OSP-08). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OSP-038 Check

```
Role: you assist the Spend Analytics Lead at OmniSpace. Use case: Tail Spend Grouper (AIU-OSP-08). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OSP-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniSpace. Use case: Tail Spend Grouper (AIU-OSP-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OSP-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniSpace. Use case: Tail Spend Grouper (AIU-OSP-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OSP-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OSP-R04). Alerts when committed plus actual spend nears the budget.

### PR-OSP-041 Explain

```
Role: you assist the Budget Owner at OmniSpace. Use case: Budget Overrun Alerter (AIU-OSP-09). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OSP-042 Draft

```
Role: you assist the Budget Owner at OmniSpace. Use case: Budget Overrun Alerter (AIU-OSP-09). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OSP-043 Check

```
Role: you assist the Budget Owner at OmniSpace. Use case: Budget Overrun Alerter (AIU-OSP-09). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OSP-044 Explain a result

```
Role: you assist the Budget Owner at OmniSpace. Use case: Budget Overrun Alerter (AIU-OSP-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OSP-045 Escalate

```
Role: you assist the Budget Owner at OmniSpace. Use case: Budget Overrun Alerter (AIU-OSP-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OSP-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OSP-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OSP-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniSpace. Use case: Spend Story Drafter (AIU-OSP-10). Explain in plain words what this use case does for facilities management, cleaning and security categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OSP-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniSpace. Use case: Spend Story Drafter (AIU-OSP-10). Using only the approved inputs below, draft the output for energy, utilities and building technology categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OSP-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniSpace. Use case: Spend Story Drafter (AIU-OSP-10). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OSP-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniSpace. Use case: Spend Story Drafter (AIU-OSP-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OSP-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniSpace. Use case: Spend Story Drafter (AIU-OSP-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OSP-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OSP-R11). Lists users with access to supplier prices outside their role.

### PR-OSP-051 Explain

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Explain in plain words what this use case does for construction, main-contractor and design categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-052 Draft

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Using only the approved inputs below, draft the output for facilities management, cleaning and security categories for the facilities spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-053 Check

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OSP-055 Escalate

```
Role: you assist the Data Protection Officer at OmniSpace. Use case: Price Data Access Checker (AIU-OSP-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OSP-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OSP-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OSP-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Targeting Fairness Auditor (AIU-OSP-12). Explain in plain words what this use case does for energy, utilities and building technology categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Targeting Fairness Auditor (AIU-OSP-12). Using only the approved inputs below, draft the output for construction, main-contractor and design categories for the construction spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Targeting Fairness Auditor (AIU-OSP-12). Check the draft below against property-level allocation, certified construction costs and tenant recharge rules. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Targeting Fairness Auditor (AIU-OSP-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OSP-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniSpace. Use case: Supplier Targeting Fairness Auditor (AIU-OSP-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
