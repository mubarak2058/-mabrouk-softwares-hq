# MABROUK SOFTWARES — Headquarters

Owner-only project command centre.

## Architecture
- **Source:** this GitHub repository (public application source).
- **Identity and cloud records:** the separate Supabase project `mabrouk-softwares`.
- **Isolation:** this headquarters stores its own project register and monitoring history. It does not migrate, overwrite, or administer the databases of registered projects.
- **Authentication:** Supabase Auth; the browser uses only the publishable key. Never commit a service-role or secret key.
- **Data access:** database Row Level Security policies.

## Current dashboard
- Owner sign-in
- Project Vault: list, search, and register projects
- Monitoring history and summary counters
- Security Centre
- Responsive red-and-white layout
- Scheduled refresh every 20 minutes while visible

## Deploy with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then Save.
4. Wait for the Pages deployment to finish.

Expected URL: https://mubarak2058.github.io/-mabrouk-softwares-hq/

## Security note
The Supabase publishable key in `index.html` is intended for browser use. Access is controlled by Auth and RLS. Never add a service-role key, database password, or private GitHub token to this repository.
