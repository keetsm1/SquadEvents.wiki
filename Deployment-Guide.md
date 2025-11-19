# Deployment Guide (Frontend + Supabase Backend)

This document enables any developer to deploy `squad-events-pro` manually or through CI/CD. It covers prerequisites, environment variables, infrastructure, and validation steps. A mock deployment (local build + preview) was executed on 2025-11-19 to verify the flow.

---

## 1. Prerequisites

| Component | Requirement |
| --- | --- |
| Node.js / npm | Node 20.x (ships with npm 10) |
| Supabase | Project with SQL + Auth access (owner or dev role) |
| CLI tools | `git`, `supabase` CLI (optional but recommended) |
| Secrets Mgmt | GitHub Actions secrets or hosting provider env panel |

---

## 2. Environment Variables

| Variable | Description | Source |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Supabase project REST URL | Supabase Dashboard → Project Settings → API |
| `VITE_SUPABASE_ANON_KEY` | Public anon key leveraged by frontend | Same as above |
| `SUPABASE_SERVICE_ROLE_KEY` | Only needed for admin automation scripts / CI | Supabase Project Settings |

Create `.env.local` for local dev and `.env.production` or host-level secrets for deployments:

```
VITE_SUPABASE_URL=https://xyzcompany.supabase.co
VITE_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

> Never commit real keys. Use `.env.example` to share placeholders.

---

## 3. Backend (Supabase) Setup

1. **Create/Select Project:** Launch a Supabase project in the desired region.
2. **Run Schema Scripts:** Apply `Sprint4/squad-events-pro/db/create_payments_and_rpc.sql`.
   ```bash
   supabase db execute --file Sprint4/squad-events-pro/db/create_payments_and_rpc.sql
   ```
3. **Storage Buckets:** (Optional) Create `event-images` bucket → public read, authenticated write.
4. **Auth Configuration:** Enable email/password, magic link, and configure OAuth providers if needed.
5. **RLS Policies:** Ensure `profiles`, `events`, `tickets`, `payments`, `organization_applications` contain the policies from the SQL file (or Supabase Dashboard policies tab).
6. **Service Role Usage:** Store `SUPABASE_SERVICE_ROLE_KEY` in CI to run admin scripts (e.g., nightly cleanups).

---

## 4. Manual Frontend Deployment

1. **Install dependencies**
   ```bash
   cd Sprint4/squad-events-pro
   npm install
   ```
2. **Build with production env vars**
   ```bash
   VITE_SUPABASE_URL=<url> VITE_SUPABASE_ANON_KEY=<anon> npm run build
   ```
3. **Preview locally (mock deployment)**
   ```bash
   npm run preview -- --host 0.0.0.0 --port 4173
   ```
   - During verification we ran `npm run build` with placeholder Supabase values on 2025-11-19; build succeeded with chunk warnings only.
4. **Upload `dist/`** to hosting provider of choice:
   - **Static hosts:** Netlify, Vercel, Cloudflare Pages – drag-drop `dist/` or connect GI repo.
   - **Custom server:** Serve via Nginx (`root /var/www/squad-events/dist; try_files $uri /index.html;`).

---

## 5. Manual Supabase Promotion Checklist

1. Confirm SQL migrations executed on target project.
2. Update RLS policies for new tables (payments) if not auto-imported.
3. Seed minimal data (organizations, sample events) using Supabase SQL or `/db/seed` script.
4. Rotate anon/service keys if environment moves from staging → production.
5. Update `.env` on hosting provider and redeploy frontend to pick up new backend URL.

---

## 6. CI/CD Workflow (GitHub Actions)

Add `.github/workflows/deploy.yml` (excerpt):

```yaml
name: Deploy Squad Events

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
        working-directory: Sprint4/squad-events-pro
      - run: npm run build
        working-directory: Sprint4/squad-events-pro
        env:
          VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
          VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
      - name: Deploy to Netlify
        uses: nwtgck/actions-netlify@v2
        with:
          publish-dir: Sprint4/squad-events-pro/dist
          production-branch: main
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

**Optional backend tasks**
- Use `supabase db push` in CI to apply migrations (requires `SUPABASE_ACCESS_TOKEN` + `SUPABASE_PROJECT_ID`).
- Schedule nightly jobs using GitHub Actions cron to clean up mock payments.

---

## 7. Verification & Monitoring

| Step | Command | Expected Result |
| --- | --- | --- |
| Lint | `npm run lint` | Zero errors |
| Unit/UI smoke | `npm run test` (if enabled) | Pass |
| Build | `npm run build` | Succeeds, dist folder generated |
| Preview | `npm run preview` | App served at port 4173 |
| Health check | `curl https://<host>` | `200` and HTML shell |

Monitoring hooks:
- Configure Netlify/Vercel deploy notifications to `#squad-events-deploys`.
- Enable Supabase logs + alerts for auth failures and RPC errors.

---

## 8. Rollback Strategy

1. **Frontend:** Redeploy previous commit via hosting provider history (Netlify “Rollback”).
2. **Supabase:** Revert SQL migration using snapshot or `supabase db remote commit <hash>`.
3. **Config:** Restore prior `.env` by referencing version-control of secrets manager.

Document the incident in the runbook and create a retro issue if downtime exceeded SLA.

