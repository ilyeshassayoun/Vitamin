# Vitamin

Vitamin is a mentorship pilot for finding mentors and requesting help. Users can sign in without a password, browse mentors, and send structured help requests.

## Architecture

- **Application:** TypeScript and React on Vinext. Railway runs the Node deployment.
- **Identity:** Supabase Auth handles passwordless sign-in and the authentication callback.
- **Data:** Server routes handle application authorization and access PostgreSQL. Railway applies migrations at startup under an advisory lock, then checks database connectivity through `/api/health`.

## Trace a request

Start with the [passwordless sign-in route](app/api/auth/sign-in/route.ts) and [authentication callback](app/auth/callback/route.ts). The [mentor discovery endpoint](app/api/mentors/route.ts) lists available mentors. The [help request endpoint](app/api/requests/route.ts) handles request creation and listing. The [PostgreSQL migration](postgres/migrations/0001_vitamin.sql) defines the tables used by the Railway deployment.

## Railway deployment

1. Create a Supabase project and copy its session-pooler connection string.
2. In Supabase Auth URL Configuration, set the Railway public domain as the Site URL and add `https://<your-domain>/auth/callback` as a redirect URL.
3. Create a Railway service from this repository. Keep the repository root as the Railway root directory; Railway will detect the root `Dockerfile`. Set these variables before deploying:

   - `DATABASE_URL` — the Supabase session-pooler connection string.
   - `DATABASE_SSL=require`
   - `DATABASE_POOL_SIZE=10`
   - `SUPABASE_URL` — the project URL.
   - `SUPABASE_PUBLISHABLE_KEY` — the project publishable key, never a service-role key.
   - `SITE_URL` — optional on Railway because `RAILWAY_PUBLIC_DOMAIN` is detected automatically; otherwise use the exact HTTPS origin without a trailing slash.

4. Generate a Railway domain and deploy. `railway.toml` uses the pinned Node Docker image and sets `DEPLOY_TARGET=railway` while building so the server uses Node networking rather than Cloudflare bindings. It then applies pending PostgreSQL migrations under an advisory lock, starts on Railway's `PORT`, and checks `/api/health` before marking the deployment healthy.

If Railway reports a deploy failure after a successful image build, first check the five database and Supabase variables above. The process prints the exact missing variable names and stops before booting, and the health check intentionally returns `503` when PostgreSQL cannot be reached.

The application connects to PostgreSQL only from server routes. Public and authenticated Data API roles are denied direct table access; authorization remains in the server API.

## Local development

Use Node.js 22.13 or newer and a Supabase development project. Install dependencies, copy `.env.example` to `.env.local`, and fill in the development database and Supabase settings. Then run `npm run dev`. The example sets `SITE_URL` to `http://localhost:3000`. If you omit `DATABASE_URL`, the local application uses the existing Cloudflare D1 binding.

Run `npm run check` for lint and TypeScript checks, and `npm run build` to build the application.

Before a production release, review the pilot privacy and terms text with qualified counsel.