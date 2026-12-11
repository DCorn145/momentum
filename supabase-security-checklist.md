# Supabase and account security checklist

I cannot see your dashboards. Go through this list once, tick each item, and note the date. Items marked (SQL) are checked by the audit queries at the bottom of `supabase.sql`.

## Database (run `supabase.sql`, all blocks)
- [ ] `progress` and `consent_log` exist and show `rowsecurity = true` (SQL).
- [ ] Policies exist for select, insert, update and delete own row on `progress`, and select and insert own on `consent_log` (SQL).
- [ ] Signed-out role (`anon`) has no rights on either table (SQL).
- [ ] `delete_my_account()` exists and only signed-in users can run it. Test it with a throwaway email: sign in, delete, confirm the user disappears under Authentication → Users.
- [ ] Any new table you add later has row-level security turned on and a policy before it holds data.

## Sign-in settings (Authentication)
- [ ] Site URL is your live address. Redirect URLs list only that address.
- [ ] Email one-time codes are on. Code lifetime (OTP expiry) is 3600 seconds or less.
- [ ] Rate limits for sign-in emails are on (Authentication → Rate limits). Keep the default or lower.
- [ ] Custom email sender (SMTP) set up with your business domain, so sign-in codes do not come from a shared sender and are not capped by the default low limit.
- [ ] Email template wording says CONSTO and does not promise anything about health.
- [ ] Anonymous sign-ins are off. Email change and secure password settings are not used.

## Keys
- [ ] Only the public "anon" key is in the app. The service role key is not in `index.html`, GitHub, or any chat.
- [ ] If a service role key was ever pasted anywhere public, rotate it now (Project Settings → API).

## Your accounts
- [ ] Two-factor sign-in turned on for Supabase, GitHub, and the email account that receives privacy requests.
- [ ] GitHub repository: only you can push. Branch protection on `main` is optional but useful.
- [ ] Backups: note whether daily backups are on and how long Supabase keeps them. Put that period in the Privacy Policy.
- [ ] Sign the vendors' data processing terms where offered (Supabase has one in the dashboard).

## Every quarter
- [ ] Run the audit queries in `supabase.sql`. Review Authentication → Users for strange sign-ups.
- [ ] Reread `data-inventory.md` and `breach-response-plan.md`. Update names and phone numbers.
