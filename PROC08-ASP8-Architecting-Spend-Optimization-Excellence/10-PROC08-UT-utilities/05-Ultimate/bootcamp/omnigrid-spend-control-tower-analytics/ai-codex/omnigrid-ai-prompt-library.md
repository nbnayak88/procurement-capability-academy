# OmniGrid AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OGU-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OGU-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OGU-001 Explain

```
Role: you assist the Procurement Data Steward at OmniGrid. Use case: Supplier Name Normaliser (AIU-OGU-01). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OGU-002 Draft

```
Role: you assist the Procurement Data Steward at OmniGrid. Use case: Supplier Name Normaliser (AIU-OGU-01). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OGU-003 Check

```
Role: you assist the Procurement Data Steward at OmniGrid. Use case: Supplier Name Normaliser (AIU-OGU-01). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OGU-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniGrid. Use case: Supplier Name Normaliser (AIU-OGU-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OGU-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniGrid. Use case: Supplier Name Normaliser (AIU-OGU-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OGU-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OGU-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OGU-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniGrid. Use case: Spend Line Classifier (AIU-OGU-02). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OGU-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniGrid. Use case: Spend Line Classifier (AIU-OGU-02). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field services spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OGU-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniGrid. Use case: Spend Line Classifier (AIU-OGU-02). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OGU-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniGrid. Use case: Spend Line Classifier (AIU-OGU-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OGU-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniGrid. Use case: Spend Line Classifier (AIU-OGU-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OGU-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OGU-R08). Flags spend lines that appear in more than one source.

### PR-OGU-011 Explain

```
Role: you assist the Data Engineer at OmniGrid. Use case: Duplicate Spend Detector (AIU-OGU-03). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-012 Draft

```
Role: you assist the Data Engineer at OmniGrid. Use case: Duplicate Spend Detector (AIU-OGU-03). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-013 Check

```
Role: you assist the Data Engineer at OmniGrid. Use case: Duplicate Spend Detector (AIU-OGU-03). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-014 Explain a result

```
Role: you assist the Data Engineer at OmniGrid. Use case: Duplicate Spend Detector (AIU-OGU-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OGU-015 Escalate

```
Role: you assist the Data Engineer at OmniGrid. Use case: Duplicate Spend Detector (AIU-OGU-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OGU-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OGU-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OGU-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniGrid. Use case: Consolidation Opportunity Finder (AIU-OGU-04). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OGU-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniGrid. Use case: Consolidation Opportunity Finder (AIU-OGU-04). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OGU-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniGrid. Use case: Consolidation Opportunity Finder (AIU-OGU-04). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OGU-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniGrid. Use case: Consolidation Opportunity Finder (AIU-OGU-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OGU-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniGrid. Use case: Consolidation Opportunity Finder (AIU-OGU-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OGU-05 Price Variance Finder (Recommend)

Owner: Category Manager (OGU-R02). Finds the same item bought at different prices across units.

### PR-OGU-021 Explain

```
Role: you assist the Category Manager at OmniGrid. Use case: Price Variance Finder (AIU-OGU-05). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-022 Draft

```
Role: you assist the Category Manager at OmniGrid. Use case: Price Variance Finder (AIU-OGU-05). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field services spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-023 Check

```
Role: you assist the Category Manager at OmniGrid. Use case: Price Variance Finder (AIU-OGU-05). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-024 Explain a result

```
Role: you assist the Category Manager at OmniGrid. Use case: Price Variance Finder (AIU-OGU-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OGU-025 Escalate

```
Role: you assist the Category Manager at OmniGrid. Use case: Price Variance Finder (AIU-OGU-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OGU-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OGU-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OGU-026 Explain

```
Role: you assist the Finance Business Partner at OmniGrid. Use case: Savings Validator Assistant (AIU-OGU-06). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OGU-027 Draft

```
Role: you assist the Finance Business Partner at OmniGrid. Use case: Savings Validator Assistant (AIU-OGU-06). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OGU-028 Check

```
Role: you assist the Finance Business Partner at OmniGrid. Use case: Savings Validator Assistant (AIU-OGU-06). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OGU-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniGrid. Use case: Savings Validator Assistant (AIU-OGU-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OGU-030 Escalate

```
Role: you assist the Finance Business Partner at OmniGrid. Use case: Savings Validator Assistant (AIU-OGU-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OGU-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OGU-R06). Flags invoices above contract price with the difference and supplier.

### PR-OGU-031 Explain

```
Role: you assist the Contract Manager at OmniGrid. Use case: Contract Leakage Detector (AIU-OGU-07). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-032 Draft

```
Role: you assist the Contract Manager at OmniGrid. Use case: Contract Leakage Detector (AIU-OGU-07). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-033 Check

```
Role: you assist the Contract Manager at OmniGrid. Use case: Contract Leakage Detector (AIU-OGU-07). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-034 Explain a result

```
Role: you assist the Contract Manager at OmniGrid. Use case: Contract Leakage Detector (AIU-OGU-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OGU-035 Escalate

```
Role: you assist the Contract Manager at OmniGrid. Use case: Contract Leakage Detector (AIU-OGU-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OGU-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OGU-R01). Groups tail spend and suggests the channel to manage it.

### PR-OGU-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniGrid. Use case: Tail Spend Grouper (AIU-OGU-08). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OGU-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniGrid. Use case: Tail Spend Grouper (AIU-OGU-08). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field services spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OGU-038 Check

```
Role: you assist the Spend Analytics Lead at OmniGrid. Use case: Tail Spend Grouper (AIU-OGU-08). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OGU-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniGrid. Use case: Tail Spend Grouper (AIU-OGU-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OGU-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniGrid. Use case: Tail Spend Grouper (AIU-OGU-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OGU-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OGU-R04). Alerts when committed plus actual spend nears the budget.

### PR-OGU-041 Explain

```
Role: you assist the Budget Owner at OmniGrid. Use case: Budget Overrun Alerter (AIU-OGU-09). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OGU-042 Draft

```
Role: you assist the Budget Owner at OmniGrid. Use case: Budget Overrun Alerter (AIU-OGU-09). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OGU-043 Check

```
Role: you assist the Budget Owner at OmniGrid. Use case: Budget Overrun Alerter (AIU-OGU-09). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OGU-044 Explain a result

```
Role: you assist the Budget Owner at OmniGrid. Use case: Budget Overrun Alerter (AIU-OGU-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OGU-045 Escalate

```
Role: you assist the Budget Owner at OmniGrid. Use case: Budget Overrun Alerter (AIU-OGU-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OGU-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OGU-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OGU-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniGrid. Use case: Spend Story Drafter (AIU-OGU-10). Explain in plain words what this use case does for civil works, field services and storm-response categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OGU-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniGrid. Use case: Spend Story Drafter (AIU-OGU-10). Using only the approved inputs below, draft the output for meters, renewables and water treatment categories for the fuel spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OGU-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniGrid. Use case: Spend Story Drafter (AIU-OGU-10). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OGU-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniGrid. Use case: Spend Story Drafter (AIU-OGU-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OGU-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniGrid. Use case: Spend Story Drafter (AIU-OGU-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OGU-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OGU-R11). Lists users with access to supplier prices outside their role.

### PR-OGU-051 Explain

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Explain in plain words what this use case does for transformers, cables and grid equipment categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-052 Draft

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Using only the approved inputs below, draft the output for civil works, field services and storm-response categories for the field services spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-053 Check

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OGU-055 Escalate

```
Role: you assist the Data Protection Officer at OmniGrid. Use case: Price Data Access Checker (AIU-OGU-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OGU-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OGU-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OGU-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Targeting Fairness Auditor (AIU-OGU-12). Explain in plain words what this use case does for meters, renewables and water treatment categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Targeting Fairness Auditor (AIU-OGU-12). Using only the approved inputs below, draft the output for transformers, cables and grid equipment categories for the grid capex spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Targeting Fairness Auditor (AIU-OGU-12). Check the draft below against regulated cost categories, efficiency evidence for the regulator and storm cost tracking. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Targeting Fairness Auditor (AIU-OGU-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OGU-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniGrid. Use case: Supplier Targeting Fairness Auditor (AIU-OGU-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
