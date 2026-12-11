# Legal and privacy audit (v58)

Method: I read the attorney briefing deck, then checked each item against the app code, the database script and the policy pages, and tested the app features in a phone-sized browser with a stand-in for the Supabase connection. I could not test against your real Supabase project or on a real phone. Draft for your lawyer's review. Not legal advice.

| Deck item | Status | What I checked |
|---|---|---|
| Required, unchecked agreement box at sign-in (18+, Terms, Privacy) | Done | Box starts unchecked, sign-in blocked without it, text includes 18+ |
| Log who agreed, when, which version | Done | Saved in the account and in `consent_log` (needs the SQL run). Version `2026-12-09` |
| 18+ only | Done | Sign-in box and the first-run health screen both require it |
| Terms and Privacy agreed before use, even without an account | Done (new) | First-run health screen box now also says "I agree to the Terms and Privacy Policy" and stores the date and version |
| Re-accept when the Terms change | Done (new) | Banner appears when the saved version differs. "I agree" saves the date and logs `reaccept` |
| Health screening with stop rules, clearance if any "Yes" | Done | Seven questions, "Yes" needs a clearance box, only a yes-flag and date are saved |
| Safety note when choosing pain areas | Done (new) | Check-in pain step now says sharp, sudden or severe pain means see a clinician |
| Risky health claims removed | Done | Searched the app for rehab, heal, cure, treat, prevent, relief, fix, damage, dysfunction. None remain. "Pain-free" replaced with "comfortable range" (3 places) |
| "Not medical advice, no provider relationship" statement | Done | Footer, health screen, policy, terms |
| Delete my account and data | Done, tested | Type DELETE. Removes sign-in, workout record and consent record; erases the device including saved session and consent keys. Clear messages if the server function is missing or the network fails; the user stays signed in so nothing is lost |
| Erase data on a device (also for people without an account) | Done (new), tested | Progress → Your data → Erase data on this device (type ERASE) |
| Download my data | Done | CSV and JSON on the Progress page |
| Optional updates box, separate from Terms, with opt-in time | Done | Unchecked by default; time stored; toggle in Progress; each change logged |
| Unsubscribe link, postal address, proper email tool | Needs you | No marketing emails exist yet. Before sending any, you need an email service with unsubscribe and a mailing address |
| Row-level security on every table | Done in script, verify | `progress` and `consent_log` restricted to the owner; signed-out role has no access; audit queries at the end of `supabase.sql`. Run the file and the queries |
| No analytics or ad tracking | Done | No analytics or pixel code. Outside requests are limited to the software library, fonts, Supabase and (only on tap) YouTube |
| Limit what outside sites can do | Done (new) | Content security policy and a referrer policy added to the page |
| Written breach plan, security program | Draft done | `breach-response-plan.md`, `security-program.md`. Fill in names and numbers |
| Vendor list and data inventory | Done | `data-inventory.md` |
| Handling access, delete and correction requests | Draft done | `data-requests-procedure.md` |
| Inactive accounts removed after 24 months | Ready, off | `purge_inactive_accounts()` in the script. Preview, then run or schedule it yourself |
| Privacy contact on a business domain | Needs you | Policies still use a personal Gmail. Give me the new address |
| Subscription and renewal wording | Draft done | `subscription-terms-draft.md`. Needed before charging |

## Still needs a person
Name clearance and DBA for CONSTO, trademark search, IP assignment, Ethics Commission opinion for your fire captain role, liability and cyber insurance, sales and income tax questions, lawyer review of every policy, and ticking off `supabase-security-checklist.md` in your dashboards.

## Known limits
- Data saved on a device is not encrypted by the app. The policy tells users to use a phone passcode.
- Deleting an account deletes the consent record with it. If counsel wants proof kept, we need a retention design.
- Backups at Supabase may keep deleted data for a short time. The policy says so; confirm the period.
- The software library and fonts load from public networks. Hosting them yourself would remove those outside requests.
