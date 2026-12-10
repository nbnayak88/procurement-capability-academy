# OmniForge AI prompt library (PROC08)
Illustrative baseline. Every output is reviewed by a named human. Not tenant-tested.

## AIU-OMF-01 Supplier Name Normaliser (Recommend)

Owner: Procurement Data Steward (OMF-R05). Suggests parent and site matches for supplier names with confidence.

### PR-OMF-001 Explain

```
Role: you assist the Procurement Data Steward at OmniForge. Use case: Supplier Name Normaliser (AIU-OMF-01). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OMF-002 Draft

```
Role: you assist the Procurement Data Steward at OmniForge. Use case: Supplier Name Normaliser (AIU-OMF-01). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight spend. Mark anything you are unsure of.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OMF-003 Check

```
Role: you assist the Procurement Data Steward at OmniForge. Use case: Supplier Name Normaliser (AIU-OMF-01). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OMF-004 Explain a result

```
Role: you assist the Procurement Data Steward at OmniForge. Use case: Supplier Name Normaliser (AIU-OMF-01). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

### PR-OMF-005 Escalate

```
Role: you assist the Procurement Data Steward at OmniForge. Use case: Supplier Name Normaliser (AIU-OMF-01). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: merge suppliers. The data steward decides.

Human check: Procurement Data Steward reviews the output before any use.

## AIU-OMF-02 Spend Line Classifier (Recommend)

Owner: AI Spend Classification Owner (OMF-A01). Classifies spend lines to the category tree with confidence for each line.

### PR-OMF-006 Explain

```
Role: you assist the AI Spend Classification Owner at OmniForge. Use case: Spend Line Classifier (AIU-OMF-02). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OMF-007 Draft

```
Role: you assist the AI Spend Classification Owner at OmniForge. Use case: Spend Line Classifier (AIU-OMF-02). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OMF-008 Check

```
Role: you assist the AI Spend Classification Owner at OmniForge. Use case: Spend Line Classifier (AIU-OMF-02). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OMF-009 Explain a result

```
Role: you assist the AI Spend Classification Owner at OmniForge. Use case: Spend Line Classifier (AIU-OMF-02). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

### PR-OMF-010 Escalate

```
Role: you assist the AI Spend Classification Owner at OmniForge. Use case: Spend Line Classifier (AIU-OMF-02). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: publish low-confidence lines. Low-confidence lines go to a person.

Human check: AI Spend Classification Owner reviews the output before any use.

## AIU-OMF-03 Duplicate Spend Detector (Monitor)

Owner: Data Engineer (OMF-R08). Flags spend lines that appear in more than one source.

### PR-OMF-011 Explain

```
Role: you assist the Data Engineer at OmniForge. Use case: Duplicate Spend Detector (AIU-OMF-03). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-012 Draft

```
Role: you assist the Data Engineer at OmniForge. Use case: Duplicate Spend Detector (AIU-OMF-03). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material spend. Mark anything you are unsure of.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-013 Check

```
Role: you assist the Data Engineer at OmniForge. Use case: Duplicate Spend Detector (AIU-OMF-03). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-014 Explain a result

```
Role: you assist the Data Engineer at OmniForge. Use case: Duplicate Spend Detector (AIU-OMF-03). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

### PR-OMF-015 Escalate

```
Role: you assist the Data Engineer at OmniForge. Use case: Duplicate Spend Detector (AIU-OMF-03). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: delete a line. The engineer decides.

Human check: Data Engineer reviews the output before any use.

## AIU-OMF-04 Consolidation Opportunity Finder (Recommend)

Owner: AI Opportunity Finder Steward (OMF-A02). Finds categories with many suppliers for the same need and estimates value with assumptions.

### PR-OMF-016 Explain

```
Role: you assist the AI Opportunity Finder Steward at OmniForge. Use case: Consolidation Opportunity Finder (AIU-OMF-04). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OMF-017 Draft

```
Role: you assist the AI Opportunity Finder Steward at OmniForge. Use case: Consolidation Opportunity Finder (AIU-OMF-04). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight spend. Mark anything you are unsure of.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OMF-018 Check

```
Role: you assist the AI Opportunity Finder Steward at OmniForge. Use case: Consolidation Opportunity Finder (AIU-OMF-04). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OMF-019 Explain a result

```
Role: you assist the AI Opportunity Finder Steward at OmniForge. Use case: Consolidation Opportunity Finder (AIU-OMF-04). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

### PR-OMF-020 Escalate

```
Role: you assist the AI Opportunity Finder Steward at OmniForge. Use case: Consolidation Opportunity Finder (AIU-OMF-04). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: approve an opportunity. The category manager decides.

Human check: AI Opportunity Finder Steward reviews the output before any use.

## AIU-OMF-05 Price Variance Finder (Recommend)

Owner: Category Manager (OMF-R02). Finds the same item bought at different prices across units.

### PR-OMF-021 Explain

```
Role: you assist the Category Manager at OmniForge. Use case: Price Variance Finder (AIU-OMF-05). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-022 Draft

```
Role: you assist the Category Manager at OmniForge. Use case: Price Variance Finder (AIU-OMF-05). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-023 Check

```
Role: you assist the Category Manager at OmniForge. Use case: Price Variance Finder (AIU-OMF-05). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-024 Explain a result

```
Role: you assist the Category Manager at OmniForge. Use case: Price Variance Finder (AIU-OMF-05). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

### PR-OMF-025 Escalate

```
Role: you assist the Category Manager at OmniForge. Use case: Price Variance Finder (AIU-OMF-05). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a price. The category manager decides.

Human check: Category Manager reviews the output before any use.

## AIU-OMF-06 Savings Validator Assistant (Draft)

Owner: Finance Business Partner (OMF-R03). Drafts a savings validation from actual prices against the agreed baseline.

### PR-OMF-026 Explain

```
Role: you assist the Finance Business Partner at OmniForge. Use case: Savings Validator Assistant (AIU-OMF-06). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OMF-027 Draft

```
Role: you assist the Finance Business Partner at OmniForge. Use case: Savings Validator Assistant (AIU-OMF-06). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material spend. Mark anything you are unsure of.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OMF-028 Check

```
Role: you assist the Finance Business Partner at OmniForge. Use case: Savings Validator Assistant (AIU-OMF-06). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OMF-029 Explain a result

```
Role: you assist the Finance Business Partner at OmniForge. Use case: Savings Validator Assistant (AIU-OMF-06). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

### PR-OMF-030 Escalate

```
Role: you assist the Finance Business Partner at OmniForge. Use case: Savings Validator Assistant (AIU-OMF-06). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: validate a saving. Finance validates.

Human check: Finance Business Partner reviews the output before any use.

## AIU-OMF-07 Contract Leakage Detector (Monitor)

Owner: Contract Manager (OMF-R06). Flags invoices above contract price with the difference and supplier.

### PR-OMF-031 Explain

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Leakage Detector (AIU-OMF-07). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-032 Draft

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Leakage Detector (AIU-OMF-07). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight spend. Mark anything you are unsure of.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-033 Check

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Leakage Detector (AIU-OMF-07). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-034 Explain a result

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Leakage Detector (AIU-OMF-07). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

### PR-OMF-035 Escalate

```
Role: you assist the Contract Manager at OmniForge. Use case: Contract Leakage Detector (AIU-OMF-07). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: recover money. The contract manager and payables decide.

Human check: Contract Manager reviews the output before any use.

## AIU-OMF-08 Tail Spend Grouper (Recommend)

Owner: Spend Analytics Lead (OMF-R01). Groups tail spend and suggests the channel to manage it.

### PR-OMF-036 Explain

```
Role: you assist the Spend Analytics Lead at OmniForge. Use case: Tail Spend Grouper (AIU-OMF-08). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OMF-037 Draft

```
Role: you assist the Spend Analytics Lead at OmniForge. Use case: Tail Spend Grouper (AIU-OMF-08). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OMF-038 Check

```
Role: you assist the Spend Analytics Lead at OmniForge. Use case: Tail Spend Grouper (AIU-OMF-08). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OMF-039 Explain a result

```
Role: you assist the Spend Analytics Lead at OmniForge. Use case: Tail Spend Grouper (AIU-OMF-08). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

### PR-OMF-040 Escalate

```
Role: you assist the Spend Analytics Lead at OmniForge. Use case: Tail Spend Grouper (AIU-OMF-08). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: block a supplier. The lead decides.

Human check: Spend Analytics Lead reviews the output before any use.

## AIU-OMF-09 Budget Overrun Alerter (Monitor)

Owner: Budget Owner (OMF-R04). Alerts when committed plus actual spend nears the budget.

### PR-OMF-041 Explain

```
Role: you assist the Budget Owner at OmniForge. Use case: Budget Overrun Alerter (AIU-OMF-09). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OMF-042 Draft

```
Role: you assist the Budget Owner at OmniForge. Use case: Budget Overrun Alerter (AIU-OMF-09). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material spend. Mark anything you are unsure of.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OMF-043 Check

```
Role: you assist the Budget Owner at OmniForge. Use case: Budget Overrun Alerter (AIU-OMF-09). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OMF-044 Explain a result

```
Role: you assist the Budget Owner at OmniForge. Use case: Budget Overrun Alerter (AIU-OMF-09). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

### PR-OMF-045 Escalate

```
Role: you assist the Budget Owner at OmniForge. Use case: Budget Overrun Alerter (AIU-OMF-09). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: stop orders. The budget owner decides.

Human check: Budget Owner reviews the output before any use.

## AIU-OMF-10 Spend Story Drafter (Draft)

Owner: AI Spend Narrative Reviewer (OMF-A03). Drafts the spend story for leaders, labelling scenario and measured figures.

### PR-OMF-046 Explain

```
Role: you assist the AI Spend Narrative Reviewer at OmniForge. Use case: Spend Story Drafter (AIU-OMF-10). Explain in plain words what this use case does for plant maintenance, spares and engineering services categories, and list what it must never do.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OMF-047 Draft

```
Role: you assist the AI Spend Narrative Reviewer at OmniForge. Use case: Spend Story Drafter (AIU-OMF-10). Using only the approved inputs below, draft the output for packaging, freight and bulk logistics categories for the freight spend. Mark anything you are unsure of.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OMF-048 Check

```
Role: you assist the AI Spend Narrative Reviewer at OmniForge. Use case: Spend Story Drafter (AIU-OMF-10). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OMF-049 Explain a result

```
Role: you assist the AI Spend Narrative Reviewer at OmniForge. Use case: Spend Story Drafter (AIU-OMF-10). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

### PR-OMF-050 Escalate

```
Role: you assist the AI Spend Narrative Reviewer at OmniForge. Use case: Spend Story Drafter (AIU-OMF-10). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: share without review. The lead checks first.

Human check: AI Spend Narrative Reviewer reviews the output before any use.

## AIU-OMF-11 Price Data Access Checker (Monitor)

Owner: Data Protection Officer (OMF-R11). Lists users with access to supplier prices outside their role.

### PR-OMF-051 Explain

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Explain in plain words what this use case does for raw materials, fuels and energy categories, and list what it must never do.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-052 Draft

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Using only the approved inputs below, draft the output for plant maintenance, spares and engineering services categories for the energy spend. Mark anything you are unsure of.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-053 Check

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-054 Explain a result

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

### PR-OMF-055 Escalate

```
Role: you assist the Data Protection Officer at OmniForge. Use case: Price Data Access Checker (AIU-OMF-11). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: remove access. The officer decides.

Human check: Data Protection Officer reviews the output before any use.

## AIU-OMF-12 Supplier Targeting Fairness Auditor (Monitor)

Owner: Responsible AI and Fairness Auditor (OMF-A04). Checks whether consolidation suggestions fall unfairly on small or diverse suppliers.

### PR-OMF-056 Explain

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Targeting Fairness Auditor (AIU-OMF-12). Explain in plain words what this use case does for packaging, freight and bulk logistics categories, and list what it must never do.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-057 Draft

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Targeting Fairness Auditor (AIU-OMF-12). Using only the approved inputs below, draft the output for raw materials, fuels and energy categories for the raw-material spend. Mark anything you are unsure of.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-058 Check

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Targeting Fairness Auditor (AIU-OMF-12). Check the draft below against index-adjusted baselines, plant-level cost allocation and freight audit evidence. List each problem with the line it affects.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-059 Explain a result

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Targeting Fairness Auditor (AIU-OMF-12). Explain this result in two short paragraphs for a procurement leader. Say what is measured and what is estimated.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.

### PR-OMF-060 Escalate

```
Role: you assist the Responsible AI and Fairness Auditor at OmniForge. Use case: Supplier Targeting Fairness Auditor (AIU-OMF-12). List the items in the data below that need a human decision, with the reason for each. Do not decide them.
```

Guardrail: Never: change a rule. Reports to the owner; never edits rules.

Human check: Responsible AI and Fairness Auditor reviews the output before any use.
