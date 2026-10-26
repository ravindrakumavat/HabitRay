# HabitForge — Supabase + Vercel setup

This is the existing HabitForge interface wrapped with Supabase password authentication and per-user cloud persistence. **Authentication is not active until you configure Supabase and deploy with the environment variables.** The source intentionally has no real project URL or key.

## 1. Create a Supabase project

1. Create a project at https://supabase.com/dashboard.
2. Open **SQL Editor**, create a new query, paste `supabase/schema.sql`, and run it.
3. In **Project Settings → API** (or the project's Connect dialog), copy the Project URL and the publishable/anon key. The browser must use only the publishable/anon key; **never put a `service_role` or secret key in this app**.
4. In **Authentication → Providers → Email**, enable email/password sign-in.
5. Disable public sign-ups in **Authentication → Settings / User Signups** (the exact menu label can vary). This app has no sign-up form; only accounts created by an administrator should be able to sign in.
6. Under **Authentication → Users**, choose **Add user** / **Invite user** and create each approved user. If using email invitations, configure SMTP / the provider's email settings first. For the simplest small private group, create users with a temporary password and share it securely; users should change it outside this app if you later add a password-change flow.
7. Under **Authentication → URL Configuration**, set the Site URL to your eventual Vercel domain and add that domain to allowed redirect URLs. This password login does not currently use magic-link redirects, but set the URLs correctly for future recovery flows.

## 2. Configure and run locally

Install Node.js 20.19+ or 22.12+.

```bash
npm install
cp .env.example .env.local
```

Edit `.env.local` and set:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_PUBLISHABLE_OR_ANON_KEY
```

On Windows PowerShell, use `Copy-Item .env.example .env.local` instead of `cp` if needed. Then run:

```bash
npm run dev
```

Open the local URL printed by Vite. Sign in with a user created in Supabase. The login screen explicitly states when configuration is missing; do not treat the scaffold as authenticated until you sign in successfully and verify a row is created in `public.user_data`.

## 3. Deploy to Vercel

1. Put this folder in a private GitHub repository, or import the project folder through a supported Vercel deployment workflow.
2. In Vercel, import the repository. Framework preset: **Vite**; build command: `npm run build`; output directory: `dist`.
3. In Vercel **Project → Settings → Environment Variables**, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` for Production (and Preview if you want preview deployments to work). These are browser-visible public values; the database's Row Level Security policies provide the data boundary.
4. Deploy, then set the Vercel production URL in Supabase Authentication URL settings.
5. Test using two separately created users: add a habit/check-in as User A, sign out, sign in as User B, and confirm User B sees only their own data. Check `public.user_data` to confirm rows have distinct `user_id` values. Also test refresh and another device/browser.

## Data isolation and security

- Every cloud row is keyed by the Supabase authenticated user ID.
- Row Level Security allows a user to select, insert, or update only the row where `user_id = auth.uid()`.
- Public/anonymous access is revoked. There is no admin/service key in frontend code.
- Do not remove the RLS policies or expose a service-role key.
- This implementation stores each user's HabitForge document in one JSONB row. It is simple for a small private group; it is not a multi-tenant analytics database and does not include server-side audit history.
- Cloud saves are debounced and local browser cache is kept per user. Export backups occasionally. A failed cloud save shows a toast; reconnect and make another change to retry syncing.

## Existing local data

The browser data from the standalone `HabitForge_Improved.html` file will usually be tied to that file's browser origin and will not automatically move to your deployed domain. In the old app, open **Settings → Backup & restore → Download backup**. After signing into the deployed HabitForge account, use **Settings → Backup & restore → Restore** to import that JSON. Restore replaces the signed-in account's current data, so only import the intended backup into the intended account.

## Known scope / next steps

- Login only; no public registration form.
- User provisioning is performed in the Supabase dashboard.
- Password reset, email verification enforcement, and in-app password change are not implemented yet.
- Before inviting real users, complete the two-account isolation test and review the Supabase project's authentication settings.
