# Data inventory (draft)

| Data | Where | Why | Sold or shared for ads |
|---|---|---|---|
| Email address | Supabase sign-in | Passwordless sign-in | No |
| Workout log, check-ins, pain areas, weights | Device; Supabase `progress` if signed in | Choose and scale exercises, show progress | No |
| Health screen result (date, yes-flag, clearance flag) | Same as above | Show you saw safety guidance | No |
| Consent record (date, policy version, updates choice) | Account data and `consent_log` | Proof of agreement | No |
| IP address | Hosting and library providers see it when the page loads | Normal web delivery | No |

Vendors: Supabase (database, sign-in), GitHub Pages (hosting), Google Gmail (sign-in email), jsDelivr and unpkg (software library), Google Fonts, YouTube (only if the user plays a demo).
Not used: analytics, advertising pixels, cookies for tracking.
Retention: until the user deletes the account; inactive accounts may be deleted after 24 months.
