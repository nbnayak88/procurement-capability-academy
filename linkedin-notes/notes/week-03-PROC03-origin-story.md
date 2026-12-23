# The Signed Contract Could Not Explain the PO

**Procurement Thursday · Week 3 · 2027-01-14 · PROC03 Origin Story · Contract Excellence**

![The Signed Contract Could Not Explain the PO](week-03-PROC03-origin-story.png)

## 1. The Story
- A refinery services PO used an old rate schedule after the contract was amended.
- The renewal reminder was missing, and nobody knew which obligations moved to operations.
- The contract was signed, yet no record showed which version authorised the order.

## 2. Who Is in the Room
- OmniVerse Energy: Wei Zhang, Chief Supply Chain and Procurement Officer, leads.
- Hannah Fischer, Director of Enterprise Architecture, is the counterpart.
- Wei asks which version authorises the order. Hannah asks who owns rates and acceptance.

## 3. The Decision
- Link every scoped purchase to the approved contract version, not a PDF attachment.
- Name an owner for each obligation and have operations acknowledge the handoff.
- Route amendments through a controlled handoff with a clear effective date.

## 4. The Smallest Useful Architecture
Agree terms → Approve terms → Execute contract → Publish version → Accept handoff → Monitor duties

A signature alone does not prove purchasing has adopted the terms.

## 5. Keep These Distinct
| Idea | Meaning |
|---|---|
| Contract version | The executed text now in force |
| Amendment | A change that needs its own approval |
| Effective date | When the new terms start to apply |
| Obligation | A duty with a named owner and date |

## 6. Who Owns What
| Owner | Responsibility |
|---|---|
| Legal/business | Approve terms and amendments |
| Contract owner | Versions, duties, renewals |
| Purchasing | Apply approved terms on orders |
| Operations | Accept service obligations |

## Works in Any System. SAP as the Example
| Capability | Any platform | SAP example |
|---|---|---|
| Contract record | Versioned contract with approvals | SAP Ariba Contracts: contract workspace |
| Order link | PO cites the contract and its rate | SAP S/4HANA: PO referencing outline agreement |
| Obligation tracking | Owned duties with due dates and reviews | SAP Ariba Contracts: renewal and expiry review |

## 7. Three Tabletop Tests
| Test | What happens | Expected result |
|---|---|---|
| T01 | A PO uses a rate from the superseded version | Version conflict shown; approved correction before commitment |
| T02 | An amendment arrives with no clear effective date | Application held until authorised terms and date are confirmed |
| T03 | A renewal obligation has no owner | Review and escalation assigned; no auto renewal or end assumed |

## 8. Key Takeaways
| Idea | Why it matters |
|---|---|
| Version over PDF | Orders must cite the live terms |
| Owned duties | Obligations fail without owners |
| Dated changes | Amendments need effective dates |

**Remember:** A signed contract is not adopted until purchasing applies the right version and operations accepts it. Ask: Which approved contract version authorises this purchase order?

**Interview tip:** If asked, "How do you link contracts to purchasing?", say each PO cites the approved version and every obligation has a named owner.

## LinkedIn post

```
The contract was signed. The purchase order still used last year's rate.

• Link each PO to the approved contract version, not an attachment
• Give every obligation and renewal a named owner
• Hold amendments until the effective date is clear

SAP is my worked example here. The pattern works in any platform.

Where do contract terms get lost between signing and buying in your projects?

Stream hub link in the first comment. Fictional OmniVerse case, not tenant-tested.
```

Scope of the SAP example: SAP Ariba Contracts with SAP S/4HANA purchasing (outline agreements)

Fictional OmniVerse Energy case. Illustrative, not tenant-tested. SAP is one example; the pattern is vendor neutral.
