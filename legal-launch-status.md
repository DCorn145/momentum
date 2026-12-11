# CONSTO legal and tax launch status

> Rebrand note (Dec 10, 2026): the product name changed from MOBENTUM to NO-NEGO to SORTIE and then to CONSTO. Name clearance, the DBA filing and any trademark search now need to be done for CONSTO, not the old name.

Source: CONSTO Legal & Tax Briefing deck. Draft for review by your attorney and CPA. Not legal or tax advice.
Paid launch deadline: Jan 31, 2027.

## Done in the app (beta v43)
| Deck item | What shipped |
|---|---|
| Required, unchecked clickwrap; 18+ only | Sign-in box is unchecked and required (18+, Terms, Privacy). |
| Log who agreed, when, which version | Stored in the account (`consent.terms`, `consent.ver`) and in the new `consent_log` table. |
| Optional "send me updates" box, separate from Terms | Unchecked by default. Opt-in time stored. Toggle in Progress → Account → Email updates; each change logged. |
| PAR-Q+-style health screen with stop rules | Seven yes/no questions. Any "Yes" requires a doctor or professional clearance box. Stop rules shown. Only date and a yes-flag are saved, never the answers. |
| Plain "not medical advice, no provider relationship" statement | Footer and screen now say so and tell users to stop and see a clinician for pain that does not settle. |
| Reframe risky claims | "Undo the damage of sitting", "Relief" and "Rescue" and "pain-free" wording removed. |
| Delete-my-data | Progress → Account → Delete my account (already built). |
| Row-level security on every table | `progress` and `consent_log` both restrict rows to their owner. |
| No ad or analytics pixels | None in the app. Vendors listed in the privacy policy. |
| Privacy policy and terms | Updated; marked draft pending legal review. |

## Needs you, your lawyer or your CPA
| Item | Owner | Notes |
|---|---|---|
| Privacy contact on a business-domain email | You | Policies still use a personal Gmail address. Give me the new address and I will swap it in. |
| Run `supabase.sql` consent section | You | Paste the "Added v43" block in the Supabase SQL editor. Until then, consent is still saved in the account record, only the log table is missing. |
| LLC name change to Corny Consulting LLC, DBA CONSTO | Lawyer | Name clearance, amendment, DBA filing. Then update the name in privacy, terms and footer (see rename checklist below). |
| Trademark search and filing for CONSTO (a short, common-sounding phrase; ask counsel how strong it is and whether similar marks exist in fitness) | Lawyer | Clearance search before spending on branding. |
| IP assignment, copyright registration | Lawyer | Workout content and app code owned by the LLC. |
| Public-employee outside-activity review | Lawyer | Ask the state Ethics Commission for an opinion, given your fire captain role. |
| Liability insurance | Insurance broker | Professional and general liability for a fitness product. |
| Review all policy wording | Lawyer | Including limit of liability and governing law. |
| Subscription terms and auto-renew disclosures | Lawyer | Draft in `subscription-terms-draft.md`. |
| Sales tax on digital subscriptions | CPA | Registration decision before charging. |
| Income tax and entity structure | CPA | Questions in the deck. |
| Email-sending tool with unsubscribe and postal address | You | Needed before any marketing email. |
| Written breach plan, security program | You and lawyer | Templates in `breach-response-plan.md` and `security-program.md`. |

## Rename checklist (after the amendment is approved)
1. Search the repo for "Corny Collectibles & Consulting LLC" and replace in `index.html`, `privacy.html`, `terms.html`, `README.md`, `LICENSE`.
2. Update the contact email in `privacy.html` and `terms.html`.
3. Raise the policy version (`POLICY_VER` in `index.html`) and the effective dates.
4. Update the Supabase sign-in email template sender name.
