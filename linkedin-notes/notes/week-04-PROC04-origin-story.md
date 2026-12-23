# Supplier Registered Once, Approved Everywhere

**Procurement Thursday · Week 4 · 2027-01-21 · PROC04 Origin Story · Supplier Relationship Excellence**

![Supplier Registered Once, Approved Everywhere](week-04-PROC04-origin-story.png)

## 1. The Story
- A supplier registered for office services showed as qualified for refinery control kit.
- Two legal entities with similar trading names were close to being merged.
- One site's collaboration contact could see far more data than the job needed.

## 2. Who Is in the Room
- OmniVerse Energy: Wei Zhang, Chief Supply Chain and Procurement Officer, leads.
- Omar Haddad, Chief Information Security Officer, is the counterpart.
- Wei asks what approval covers. Omar asks who is authenticated and authorised, and where.

## 3. The Decision
- Separate supplier legal identity from category and site qualification.
- Grant contact access per collaboration, not from one universal approved flag.
- Assign relationship reviews and keep correction actions visible until closed.

## 4. The Smallest Useful Architecture
Identify entity → Register entity → Qualify scope → Authorise access → Review results → Improve/restrict

Registered, qualified, awarded and allowed on site are four states.

## 5. Keep These Distinct
| Idea | Meaning |
|---|---|
| Legal identity | The exact entity, not a trading name |
| Registration | Known to us, not yet approved |
| Qualification | Approved for one category and site |
| Contact access | What one person may see and do |

## 6. Who Owns What
| Owner | Responsibility |
|---|---|
| Data steward | Legal identity and duplicates |
| Category owner | Approve category/site scope |
| IAM team | Access for each contact |
| Relation owner | Reviews and improvement plans |

## Works in Any System. SAP as the Example
| Capability | Any platform | SAP example |
|---|---|---|
| Supplier record | One record per legal entity | SAP S/4HANA: business partner as supplier |
| Scoped qualification | Approval by category and region or site | SAP Ariba SLP: qualification by category |
| Relationship review | Owned reviews with tracked actions | SAP Ariba SLP: supplier performance review |

## 7. Three Tabletop Tests
| Test | What happens | Expected result |
|---|---|---|
| T01 | A registered supplier bids for safety-critical work | Office approval not inherited; category qualification required first |
| T02 | Two similar names refer to different legal entities | Identities kept apart and validated before any merge or shared access |
| T03 | An improvement action passes its due date | Action stays visible, escalation assigned, scope reassessed |

## 8. Key Takeaways
| Idea | Why it matters |
|---|---|
| No single flag | Approval always has a scope |
| Identity first | Similar names, separate firms |
| Visible actions | Overdue fixes must escalate |

**Remember:** Registered is not qualified, and qualified for one category is not qualified for all. Ask: For which category and site is this supplier actually qualified?

**Interview tip:** If asked, "How do you manage supplier approval?", say you keep identity, category/site qualification and access separate, each with its own owner.

## LinkedIn post

```
Registered for office services. Shown as qualified to maintain refinery controls.

• Keep legal identity separate from qualification scope
• Qualify per category and site, never with one approved flag
• Give each relationship an owner and visible actions

SAP is my worked example here. The pattern works in any platform.

Does your supplier master rely on one approved flag, or on scoped qualifications?

Stream hub link in the first comment. Fictional OmniVerse case, not tenant-tested.
```

Scope of the SAP example: SAP Ariba Supplier Lifecycle and Performance with SAP S/4HANA business partner

Fictional OmniVerse Energy case. Illustrative, not tenant-tested. SAP is one example; the pattern is vendor neutral.
