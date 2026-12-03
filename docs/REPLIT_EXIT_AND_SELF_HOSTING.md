# Replit exit and self-hosting handover

This document describes what is in Git, what remains in Replit, and the work
required to continue Product Manager Copilot Assist on another platform.

## 1. Source snapshot and correct branch

This handover branch is based on the latest security code branch at the time
of preparation:

- Source branch: `security/csrf-headers-monitoring-2026-11-08`
- Source commit: `9d504f1c8208955a2e330041142f7ed4d2a9849b`
- Handover branch: `chore/replit-exit-readiness-2026-12-03`

The latest code is not on `main` yet. PR #30 (CORS, shared rate limits and
bounded Public Demo hardening) and PR #31 (CSRF and response security headers)
were both open Draft PRs when this guide was prepared. PR #31 is stacked on
PR #30. This handover branch includes their current code by branching from
PR #31's head. Do not download `main` if you need that latest security work.

- PR #30: https://github.com/Vasil-Petkov/product-manager-copilot-assist/pull/30
- PR #31: https://github.com/Vasil-Petkov/product-manager-copilot-assist/pull/31

The latest code tree includes the React/Vite frontend, Express API, PostgreSQL
Drizzle schema and SQL migrations, OpenAPI definition, generated API/Zod
clients, tests, documentation, package manifests and the pnpm lockfile.

## 2. What GitHub does and does not contain

### Present in Git

- Application source: `artifacts/pm-copilot/` and `artifacts/api-server/`
- Database schema, migrations and scripts: `lib/db/`
- OpenAPI source and generated clients: `lib/api-spec/`,
  `lib/api-client-react/`, and `lib/api-zod/`
- Shared and integration source under `lib/`
- Project documentation, tests, `package.json`, `pnpm-workspace.yaml`,
  and `pnpm-lock.yaml`
- Replit project metadata such as `.replit`; that metadata is not a
  cross-platform deployment definition.

### Not stored in GitHub

- Production PostgreSQL records. The logical PostgreSQL dump must be kept
  separately and securely.
- Replit Secrets/environment values (database credentials, session secret,
  AI API key, etc.).
- Replit-managed deployment state, deployment history, hostnames, TLS and
  provider-side settings.
- Any files stored outside the repository in Replit App/Object Storage or
  other external services, if such storage was used.
- External provider configuration and credentials.

Never commit the Production `.dump`, a real `.env`, connection strings,
API keys, session secrets, OAuth tokens, or user data to this repository.
The repository is currently public; a database dump must not be put into it.

## 3. Environment variables

A safe placeholder template is provided in the repository root as
`.env.example`. It contains no real credentials. The variables used by the
current code include:

| Variable | Purpose | Migration note |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection for Drizzle and application queries | Replace with the new managed PostgreSQL URL after restoring and testing the DB. |
| `SESSION_SECRET` | Session signing and HMAC protection for security rate-limit keys | Generate a new unique value (32+ characters) for each environment. |
| `AI_INTEGRATIONS_OPENAI_API_KEY` | OpenAI SDK API key | Supply your own provider key in the new host's secret manager. |
| `AI_INTEGRATIONS_OPENAI_BASE_URL` | OpenAI SDK base URL | The current code expects this variable; validate a direct provider endpoint or refactor to neutral names. |
| `PORT` | Runtime port; consumed separately by API and frontend processes | Set separately for each service/process. |
| `BASE_PATH` | Required by the Vite frontend config | Set to the mounted frontend base path, usually `/`. |
| `NODE_ENV` | Development/production security behavior | Use `production` only after all production security settings are configured. |
| `CORS_ALLOWED_ORIGINS` | Exact allowed browser origins | Required in production; list only canonical HTTPS origins. |
| `TRUSTED_PROXY_CIDRS` | Explicit trusted proxy IP/CIDR allowlist | Required in production. Obtain verified ranges and forwarding behavior from the chosen host; never guess. |
| `RATE_LIMITS_JSON` | Optional rate-limit policy overrides | Optional; empty uses defaults in code. |
| `DEMO_SESSION_CAP` | Per-process Public Demo session cap | Optional; code default is 1000 per process. |
| `LOG_LEVEL` | Pino log level | Optional; code default is `info`. |
| `ISSUER_URL` | OIDC issuer; current default is Replit OIDC | Replace the authentication implementation/provider when leaving Replit. |
| `REPL_ID` | Current OIDC client ID and Replit-specific runtime identifier | Replit-specific; not a substitute for credentials from a new auth provider. |
| `REPLIT_DOMAINS`, `REPLIT_DEV_DOMAIN` | Replit host allowlisting/development origin | Rework for the new host and auth provider. |

The template deliberately leaves `TRUSTED_PROXY_CIDRS` blank. That is suitable
only for local development. The current security config fails closed in
production if `CORS_ALLOWED_ORIGINS` or verified `TRUSTED_PROXY_CIDRS` is
missing. Do not add a guessed proxy network just to make startup pass.

The README lists `DATABASE_URL`, `SESSION_SECRET`, and the two
`AI_INTEGRATIONS_OPENAI_*` values as core application settings. The current
source also requires runtime/security settings documented above.

## 4. Replit services to replace or reconfigure

### Authentication — Replit Auth / OIDC

The current API uses `openid-client`, defaults the issuer to
`https://replit.com/oidc`, uses `REPL_ID` as its OIDC client ID, and builds
allowed hosts from Replit domain variables. The browser hook in
`lib/replit-auth-web/` calls the app's `/api/auth/user`, `/api/login`, and
`/api/logout` endpoints.

For another host, select an identity provider (for example, Clerk, Auth0,
or another standards-compliant OIDC provider), register callback/logout URLs,
and replace the Replit-specific issuer/client setup in the API auth routes and
browser auth flow. Review cookie domain, Secure/SameSite settings, refresh,
logout, CSRF, user ID mapping and existing user/session data. Simply changing
`ISSUER_URL` is not sufficient unless the new provider's client registration
and claims are compatible.

### Database — Replit-managed PostgreSQL

The source schema and migration files are in Git. Production records are not.
Provision a separate PostgreSQL 16+ database with the chosen provider, restore
the separately held logical dump into a new empty database, verify tables,
record counts, constraints, indexes and sequences, then set `DATABASE_URL`
in the new host's secret manager. Run a restore rehearsal before moving live
traffic. Do not run destructive migrations against the only copy of the data.

The Production backup previously created for this project was reported as
103,095 bytes and its PostgreSQL archive catalog was readable. A catalog
listing showed 24 TABLE DATA entries. A complete isolated restore has not yet
been confirmed; do not treat the archive as fully restore-tested until that
rehearsal succeeds. Keep at least two protected copies outside GitHub.

### AI — Replit AI Integrations proxy

The current OpenAI client reads `AI_INTEGRATIONS_OPENAI_API_KEY` and
`AI_INTEGRATIONS_OPENAI_BASE_URL`. Outside Replit, provide your own OpenAI
(or compatible provider) credentials through the new host's secrets manager.
A direct OpenAI endpoint may be used as the base URL after testing. Test text
generation, document generation, image generation, audio transcription and
audio conversion independently. Audio conversion invokes the system
`ffmpeg` executable, so the new runtime must install/provide it or the code
must be adapted.

### Hosting, routing, domains and TLS

The `.replit` file describes Replit workflows, modules and Autoscale
deployment behavior. It is not a Docker or portable host configuration.
The source has separate frontend and API runtime processes; the new platform
must run both, route `/` to the frontend and `/api/*` to the API, provide
persistent environment variables, health checks, HTTPS, logs and deployment
rollback. Recreate DNS/custom-domain and TLS settings separately.

### Secrets and file/object storage

Replit Secrets are not part of Git. Re-enter secrets manually in the new
provider's encrypted environment/secret manager; never copy values into
`.env.example` or GitHub. If Replit App Storage/Object Storage or another
external file store was used, inventory and export those objects separately:
they are not included in the repository or a PostgreSQL dump unless the
application explicitly stored their bytes in PostgreSQL.

### Replit-specific development packages

The frontend uses Replit Vite plugins for development tooling, and the root
manifest includes `@replit/connectors-sdk`. Audit usages before removing or
replacing them. These dependencies are separate from the core React, Express,
Drizzle and OpenAI SDK components. The `.replit` workflows themselves need
new scripts or host configuration.

## 5. Production security blockers recorded in the latest branch

The security rollout documentation explicitly records that production is not
ready until the proxy contract is verified and required production
configuration is supplied. In particular:

- `CORS_ALLOWED_ORIGINS` must be set to verified canonical production origins.
- `TRUSTED_PROXY_CIDRS` must contain independently verified proxy CIDRs and
  forwarding behavior for the selected hosting platform.
- The six-statement schema preview for ownership columns/foreign keys and
  shared rate-limit table/index was reviewed but not executed against
  Production in that rollout record.
- Full live OAuth, post-rollout two-user isolation and production smoke tests
  remained pending in the rollout notes.
- Security event logs are emitted, but a real external alert-delivery sink
  was not configured in the recorded implementation.

These are handover gates, not tasks completed by this document.

## 6. Portable code download and continuation

Use the GitHub branch
`chore/replit-exit-readiness-2026-12-03` for the handover snapshot. Download
the ZIP from the branch archive link, or clone the branch with Git. Do not
download `main` if you need the stacked PR #30/#31 code.

Recommended local setup once the runtime and external dependencies are ready:

1. Install Node.js 20+ and pnpm 10.
2. Clone/download this handover branch and install packages with
   `pnpm install`.
3. Configure local environment variables from `.env.example`; keep the real
   `.env` outside Git.
4. Provision a separate PostgreSQL 16+ database and rehearse the restore.
5. Replace Replit OIDC before expecting login to work off Replit.
6. Configure a real HTTPS frontend origin and verified proxy allowlist before
   running with `NODE_ENV=production`.
7. Configure the AI provider and verify all AI/audio/image features.
8. Start the API and frontend as separate processes using their package
   scripts; assign a distinct `PORT` to each process and `BASE_PATH=/`
   to the frontend.

Codex can work directly against the GitHub repository/branch. Any other
AI coding platform can use the source snapshot, but deployment, authentication,
database and AI provider portability still require the replacements described
above.

## 7. Backup safety checklist

- Keep the Production `.dump` outside the public GitHub repository.
- Keep two protected copies in separate locations (for example, an encrypted
  external drive and encrypted cloud storage).
- Treat the dump as sensitive Production data and restrict access.
- Keep Replit Secrets in a password manager/secure vault or re-enter new
  values at the destination; they are not recoverable from Git history.
- Do not cancel or delete the Replit project/account as part of this migration.
  A plan downgrade and project deletion are different operations.
