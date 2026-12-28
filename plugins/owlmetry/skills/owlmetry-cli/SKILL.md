---
name: owlmetry-cli
description: >-
  Install the Owlmetry CLI, sign up, and manage projects, apps, metrics,
  funnels, events, issues (clustered errors), feedback, questionnaires
  (structured surveys / NPS with progressive draft saves and abandonment
  analytics), App Store reviews and per-country ratings, ad campaigns /
  spend / ROAS, attachments, integrations (RevenueCat, App Store Connect,
  Apple Search Ads), notifications, and time-series rollups / stats
  (daily + hourly pre-aggregated counts for events / users / sessions /
  metric completions / funnel completions / questionnaire responses,
  powering sparklines and trend queries that survive raw-event
  retention). Use when adding Owlmetry to a project (mobile app, website /
  web app, or backend), querying analytics, triaging issues, replying to
  reviews, managing surveys, listing draft / submitted questionnaire
  responses, plotting trends, or when another Owlmetry skill needs CLI
  setup as a prerequisite.
  IMPORTANT: You MUST load this skill before running ANY `owlmetry` CLI
  command. The CLI has non-obvious subcommand syntax and flags — do not
  guess.
allowed-tools: Bash
---

## What is Owlmetry?

Owlmetry is a self-hosted analytics platform for mobile, web, and backend apps. It captures events, structured metrics, and funnel conversions from client SDKs (Swift, Android, Web, Node.js), stores them in a partitioned PostgreSQL database, and exposes query and management APIs.

The **CLI** is the management and query tool — it does not ingest events. You use it to create projects and apps, define metrics and funnels, query event data, and view analytics. SDKs handle event ingestion using client keys (`owl_client_...`). The CLI uses agent keys (`owl_agent_...`) for reading data and managing resources.

> **Do not guess CLI syntax.** The `owlmetry` command has specific subcommand patterns (e.g., `owlmetry apps` not `owlmetry apps list`, flags like `--format json` not `--message`). Always reference the command documentation in this skill file before running a command. If you haven't loaded this skill yet, load it first.

## Version Check

Run silently. Only inform the user if an update is available.

- **CLI version** (if installed): compare `owlmetry --version` to `npm view @owlmetry/cli version 2>/dev/null`. If a newer version exists, offer `npm install -g @owlmetry/cli@latest`.

Skill updates arrive through Claude Code's plugin marketplace (`/plugin marketplace update owlmetry-skills`) — no manual curl check needed.

## Setup

Follow these steps in order. Skip any step that's already done.

### Step 1 — Install the CLI

**Prerequisites:** Node.js 20+

```bash
npm install -g @owlmetry/cli
```

### Step 2 — Check authentication

```bash
owlmetry whoami --format json
```

If this succeeds, authentication is already configured — skip to Step 3.

If it fails (missing config or invalid key), run the auth flow:

1. Ask the user for their email address.
2. Send a verification code:
   ```bash
   owlmetry auth send-code --email <user-email>
   ```
3. Ask the user for the 6-digit code from their email.
4. Verify and save credentials:
   ```bash
   owlmetry auth verify --email <user-email> --code <code> --format json
   ```
   This creates the user account and team (if new), generates an agent API key (`owl_agent_...`), and saves config to `~/.owlmetry/config.json`. Default API endpoint: `https://api.owlmetry.com`. Default ingest endpoint: `https://ingest.owlmetry.com`.

**Multi-team setup**: If the user belongs to multiple teams, run `auth verify` once per team (using `--team-id` to select each team). Each team's key is stored as a separate profile. The last verified team becomes the active profile.

**Switching teams**: Use `owlmetry switch` to list profiles or `owlmetry switch <name-or-slug>` to switch the active team. Use `--team <name-or-slug>` on any command to use a different team's key for a single command without switching.

**Manual setup** (if the user already has an API key):
```bash
owlmetry setup --endpoint <url> --api-key <key> [--ingest-endpoint <url>]
```

### Step 3 — Create project and app

After authentication, set up the resources the SDK needs. Check if any projects already exist:

```bash
owlmetry projects --format json
```

If the user already has a project and app, skip to SDK integration.

**Create a project** — infer a good name from the user's repository or directory name. **Strict:** the project name MUST be the bare product name only (e.g. `Lofi`). Never include a platform suffix like "iOS" or "Backend" on the project.
```bash
owlmetry projects create --name "<ProjectName>" --slug "<project-slug>" --format json
```
Save the returned `id` — you need it for the next command.

**Create an app** — choose the platform based on the project type:
- Swift/SwiftUI → `apple`
- Kotlin/Android → `android`
- Website or web frontend (code that runs in the browser) → `web`
- Node.js/backend → `backend`

```bash
owlmetry apps create --project-id <project-id> --name "<AppName>" --platform <platform> [--bundle-id <bundle-id>] --format json
```
- **Strict naming:** app names MUST be `<project name> <platform>` — e.g. "Lofi iOS", "Lofi Android", "Lofi Web", "Lofi Backend". Always include the platform suffix, even if the project name seems to imply a platform.
- `--bundle-id` is required for apple/android/web (e.g., `com.example.myapp`), omitted for backend. For `web`, use the primary hostname of the site (e.g., `app.example.com`).
- A full-stack web project (Next.js, Nuxt, SvelteKit) needs two apps: `web` for the browser code and `backend` for the server code. Never use one client key for both.
- The response includes a `client_secret` (`owl_client_...`) — this is the SDK API key for event ingestion. Save it.

### Step 4 — Integrate the SDK

Use the `client_secret` from Step 3 to configure the appropriate SDK:
- **Node.js projects** → follow the `owlmetry-node` skill file
- **Swift/iOS projects** → follow the `owlmetry-swift` skill file
- **Kotlin/Android projects** → follow the `owlmetry-android` skill file
- **Websites and web frontends (React, Next.js, Vue, plain HTML)** → follow the `owlmetry-browser` skill file

Pass the **ingest endpoint** and client key to the SDK's `configure()` call. Read `~/.owlmetry/config.json` for the `ingest_endpoint` value (set during auth). For the hosted platform it's `https://ingest.owlmetry.com`. For self-hosted it defaults to the API endpoint.

### Step 5 — Add to project's CLAUDE.md

Add this to the project's `CLAUDE.md` so future sessions know Owlmetry is integrated and load the right skills:

```markdown
### Owlmetry
Load the `/owlmetry-cli` skill before running any `owlmetry` CLI commands or doing analytics work — it links to the appropriate SDK skill for your platform.
```

## Resource Hierarchy

Owlmetry organises resources in a `Team → Project → Apps` hierarchy:

- **Team** — the top-level account. Users belong to one or more teams. All resources (projects, apps, keys) are team-scoped.
- **Project** — groups related apps under one product (e.g., "MyApp" project). Metrics and funnels are defined at the project level so they span all apps in the project.
- **App** — represents a single deployable artifact. Each app has a `platform` (`apple`, `android`, `web`, `backend`) and, for non-backend platforms, a `bundle_id`. Creating an app auto-generates a `client_secret` for SDK use.

Projects group apps cross-platform: an iOS app and its backend API can share the same project, enabling unified funnel and metric analysis across both.

## Discovering IDs

Always use CLI commands to get IDs — never read `~/.owlmetry/config.json` directly.

- **Team ID**: `owlmetry whoami --format json` → `.teams[].id`
- **Project ID**: `owlmetry projects --format json` → `[].id`
- **App ID**: `owlmetry apps list --format json` → `[].id` (also returns `client_secret`)

## Command Quick Reference

Copy-paste ready. All commands support `--format json` for machine-readable output. Global flags: `--endpoint <url>`, `--api-key <key>`, `--team <name-or-id>`.

```
# Auth
owlmetry auth send-code --email <email>
owlmetry auth verify --email <email> --code <code> --format json
owlmetry whoami --format json
owlmetry switch [<name-or-slug>]
owlmetry setup --endpoint <url> --api-key <key> [--ingest-endpoint <url>]

# Projects
owlmetry projects --format json
owlmetry projects view <id> --format json
owlmetry projects create --name <name> --slug <slug> [--team-id <id>] [--retention-events <days>] [--retention-metrics <days>] [--retention-funnels <days>] --format json
owlmetry projects update <id> [--name <name>] [--color <#RRGGBB>] [--retention-events <days>] [--retention-metrics <days>] [--retention-funnels <days>] --format json

# Apps
owlmetry apps list [--project-id <id>] --format json
owlmetry apps view <id> --format json
owlmetry apps create --project-id <id> --name <name> --platform <platform> [--bundle-id <id>] --format json
owlmetry apps update <id> --name <name> --format json

# Metrics
owlmetry metrics list (--project-id <id> | --team-id <id>) --format json  # --team-id lists every metric across accessible projects in the team
owlmetry metrics view <slug> --project-id <id> --format json
owlmetry metrics create --project-id <id> --name <name> --slug <slug> [--lifecycle] [--description <desc>] --format json
owlmetry metrics update <slug> --project-id <id> [--name <name>] [--description <desc>] --format json
owlmetry metrics delete <slug> --project-id <id>
owlmetry metrics events <slug> --project-id <id> [--phase <phase>] [--user-id <id>] [--since <time>] [--until <time>] --format json
owlmetry metrics query <slug> --project-id <id> [--since <time>] [--until <time>] [--app-id <id>] [--user-id <id>] [--group-by <field>] --format json

# Funnels
owlmetry funnels list (--project-id <id> | --team-id <id>) --format json  # --team-id lists every funnel across accessible projects in the team
owlmetry funnels view <slug> --project-id <id> --format json
owlmetry funnels create --project-id <id> --name <name> --slug <slug> --steps-file <path> [--description <desc>] --format json
owlmetry funnels update <slug> --project-id <id> --steps-file <path> --format json
owlmetry funnels delete <slug> --project-id <id>
owlmetry funnels query <slug> --project-id <id> [--since <time>] [--until <time>] [--closed] [--group-by <field>] --format json

# Integrations
owlmetry integrations providers
owlmetry integrations list --project-id <id> --format json
owlmetry integrations add revenuecat --project-id <id> --api-key <key> --format json
owlmetry integrations add apple-search-ads --project-id <id> --format json  # Owlmetry generates the EC keypair; response's config.public_key_pem is what the user pastes into Apple
owlmetry integrations update apple-search-ads --project-id <id> --client-id <SEARCHADS.*> --team-id <SEARCHADS.*> --key-id <key-id> --format json  # After the user pastes the public key into ads.apple.com and Apple returns the IDs
owlmetry integrations update apple-search-ads --project-id <id> --org-id <org-id> --format json  # Finalize — auto-enables once all four IDs are present
owlmetry integrations add app-store-connect --project-id <id> --issuer-id <uuid> --key-id <ABC1234567> --private-key-p8-file ./AuthKey_*.p8 --format json  # Reviews integration. .p8 from App Store Connect → Users and Access → Integrations (Customer Support role)
owlmetry integrations update app-store-connect --project-id <id> [--issuer-id <uuid>] [--key-id <id>] [--private-key-p8-file ./new.p8] --format json  # Omit --private-key-p8-file to keep the existing .p8
owlmetry integrations update <provider> --project-id <id> [provider-specific flags...] [--enable] [--disable] --format json
owlmetry integrations test apple-search-ads --project-id <id>  # Verify ASA creds via /api/v5/acls
owlmetry integrations test app-store-connect --project-id <id>  # Verify ASC creds + list visible apps
owlmetry integrations remove <provider> --project-id <id>
owlmetry integrations copy <provider> --from <sourceProjectId> --to <targetProjectId> --format json  # Duplicate credentials from another project in the same team. Supported: revenuecat, apple-search-ads, app-store-connect
owlmetry integrations sync <provider> --project-id <id> [--user <userId>] --format json  # --user not supported for app-store-connect (reviews are app-scoped)

# Issues
owlmetry issues list --project-id <id> [--status new|in_progress|resolved|silenced|regressed|snoozed] [--app-id <id>] [--dev] [--limit <n>] --format json
owlmetry issues view <issueId> --project-id <id> --format json
owlmetry issues resolve <issueId> --project-id <id> --version <v> --format json
owlmetry issues silence <issueId> --project-id <id> --format json  # Stays silenced even if it recurs
owlmetry issues snooze <issueId> --project-id <id> --format json   # Auto-reopens to 'new' on next occurrence (use for suspected one-offs)
owlmetry issues reopen <issueId> --project-id <id> --format json
owlmetry issues claim <issueId> --project-id <id> --format json
owlmetry issues merge <targetIssueId> --project-id <id> --source <sourceIssueId> --format json
owlmetry issues comment <issueId> --project-id <id> --body "..." --format json
owlmetry issues comments <issueId> --project-id <id> --format json

# Feedback
owlmetry feedback list --project-id <id> [--status new|in_review|addressed|dismissed] [--app-id <id>] [--dev] [--limit <n>] --format json
owlmetry feedback view <feedbackId> --project-id <id> --format json
owlmetry feedback status <feedbackId> --project-id <id> --to new|in_review|addressed|dismissed --format json
owlmetry feedback comment <feedbackId> --project-id <id> --body "..." --format json
owlmetry feedback delete <feedbackId> --project-id <id>  # user-only; agent keys get 403

# Questionnaires (in-app structured surveys — text / single_choice / multi_choice / rating / nps)
owlmetry questionnaires list (--project-id <id> | --team-id <id>) [--app-id <id>] [--active | --inactive] [--data-mode production|development|all] [--limit <n>] --format json  # --team-id lists every questionnaire across accessible projects
owlmetry questionnaires create --project-id <id> --slug <s> --name "..." --schema-file path/to/schema.json [--description "..."] [--app-id <id>] [--inactive] --format json
owlmetry questionnaires view <questionnaireId> --project-id <id> [--data-mode production|development|all] --format json
owlmetry questionnaires update <questionnaireId> --project-id <id> [--name "..."] [--description "..."] [--schema-file path] [--active true|false] [--app-id <id>|null] --format json
owlmetry questionnaires delete <questionnaireId> --project-id <id>  # user-only; agent keys get 403
owlmetry questionnaires responses <questionnaireId> --project-id <id> [--status draft|new|in_review|addressed|dismissed] [--app-id <id>] [--dev] [--submitted-only] [--data-mode production|development|all] [--limit <n>] --format json
# Drafts (progressive saves where the user tapped Next but not Submit) show
# up by default. --submitted-only hides them; --status draft flips it to
# drafts-only. Each response carries `is_complete`, `submitted_at`, and
# `status: "draft"` until completion.
owlmetry questionnaires response <responseId> --project-id <id> --questionnaire <id> --format json
owlmetry questionnaires status <responseId> --project-id <id> --questionnaire <id> --to new|in_review|addressed|dismissed --format json
owlmetry questionnaires comment <responseId> --project-id <id> --questionnaire <id> --body "..." --format json
owlmetry questionnaires analytics <questionnaireId> --project-id <id> [--dev] [--submitted-only] [--data-mode production|development|all] --format json
# Analytics include drafts by default — a Q1-only draft lands in Q1's count
# and naturally drops out of Q2+ (gives you the drop-off curve). Pass
# --submitted-only to compute rollups against completed responses only.

# Store reviews (text reviews — App Store / Play Store, Apple-only ingest currently)
owlmetry reviews list --project-id <id> [--app-id <id>] [--store app_store|play_store] [--rating <1-5>] [--rating-lte <n>] [--rating-gte <n>] [--country <cc>] [--has-response | --no-response] [--search <text>] [--limit <n>] --format json
owlmetry reviews view <reviewId> --project-id <id> --format json
# Reply round-trip — sends to App Store Connect; reply becomes publicly visible on the App Store listing.
# Requires the project to have an active App Store Connect integration (Customer Support role or higher).
# Body length capped at 5970 (Apple's limit). Edit = re-run respond with new --body; ASC has no PATCH so
# Owlmetry implements edit as DELETE+POST internally.
owlmetry reviews respond <reviewId> --project-id <id> --body "..." --format json
owlmetry reviews respond <reviewId> --project-id <id> --body-file path/to/reply.txt --format json   # use - for stdin
# ⚠️ Destructive: removes the public reply from the App Store. --yes is required.
owlmetry reviews delete-response <reviewId> --project-id <id> --yes --format json

# Store ratings (per-country aggregates, includes star-only ratings — full population, not just text reviews)
owlmetry ratings list <appId> --project-id <id> [--store app_store|play_store] --format json   # Per-country breakdown + worldwide summary for one app
owlmetry ratings by-country --project-id <id> [--app-id <id>] [--store app_store|play_store] --format json   # Aggregate per-country across every app in a project
owlmetry ratings sync --project-id <id> --format json   # Manual sync (admin-only); auto-syncs daily 04:30 UTC

# Advertising insights (campaigns/ad-groups/keywords+ads ranked by lifetime USD revenue, with spend + ROAS)
# Default --source is apple_search_ads (the only network shipped today; namespace reserves meta/google-ads/tiktok).
# `ads campaigns` accepts --project-id OR --team-id (mutually exclusive). With --team-id it aggregates
# campaigns across every project in the team and each row carries the owning project so you can drill in.
owlmetry ads campaigns (--project-id <id> | --team-id <id>) [--app-id <id>] [--source apple_search_ads] [--limit <n>] --format json
owlmetry ads ad-groups <campaignId> --project-id <id> [--app-id <id>] [--source <source>] [--limit <n>] --format json
owlmetry ads leaves <adGroupId> --campaign-id <id> --project-id <id> [--app-id <id>] [--source <source>] [--limit <n>] --format json   # keywords + ads side-by-side
owlmetry ads sync --project-id <id> --format json   # admin-only; fires revenuecat_sync + apple_ads_sync (the latter refreshes both spend metrics and IDs→names), returns both job_run_ids

# Events
owlmetry events [--project-id <id>] [--app-id <id>] [--level <levels>] [--user-id <id>] [--session-id <id>] [--since <time>] [--limit <n>] [--order asc|desc] --format json
owlmetry events view <id> --format json
owlmetry investigate <eventId> [--window <minutes>] --format json

# Users
owlmetry users <app-id> [--anonymous] [--real] [--search <query>] [--billing <tiers>] [--data-mode production|development|all] [--limit <n>] --format json

# Locale demand (where to localize next — wanted language + country, flags languages the app doesn't ship yet)
owlmetry locales [--project-id <id> | --team-id <id>] [--app-id <id>] [--data-mode production|development|all] --format json

# Audit Logs
owlmetry audit-log list --team-id <id> [--resource-type <type>] [--actor-id <id>] [--action <action>] [--since <time>] --format json

# Jobs
owlmetry jobs list --team-id <id> [--type <type>] [--status <status>] [--project-id <id>] [--since <time>] --format json
owlmetry jobs view <runId> --format json
owlmetry jobs trigger <jobType> --team-id <id> --project-id <id> [--param key=value]... [--notify] [--wait] --format json
owlmetry jobs cancel <runId>

# Stats (time-series rollups — daily + hourly pre-aggregated counts that survive raw-event retention)
# <kind> ∈ events | users | sessions | metric_completions | funnel_completions | questionnaire_responses
# <grain> ∈ daily | hourly
owlmetry stats <kind> <grain> (--project-id <id> | --team-id <id>) [--app-id <id>] [--days <n> | --hours <n> | --from <iso> --to <iso>] [--data-mode production|development|all] [--slug <slug>] [--include-current] --format json
# Backfilling rollups is an operator action with no CLI surface — run `pnpm backfill` in the monorepo on the prod VPS instead.
```

## Resource Management

### Projects

Projects group apps by product and scope metrics and funnels. Create one project per product (e.g., "Acme" with iOS + backend apps under it). Each project has data retention policies (defaults: events 120 days, metrics 365 days, funnels 365 days). On creation the server auto-assigns a display color (random, unused within the team); override it later with `--color`.

```bash
owlmetry projects --format json                                        # List all
owlmetry projects view <id> --format json                              # View details + apps + retention
owlmetry projects create --name <name> --slug <slug> [--team-id <id>] [--retention-events 90] --format json
owlmetry projects update <id> --name <new-name> --format json
owlmetry projects update <id> --retention-events 90 --retention-metrics 180 --format json
owlmetry projects update <id> --retention-events null --format json    # Reset to default
owlmetry projects update <id> --color '#22c55e' --format json          # Override auto-assigned color
```

### Apps

An app represents a single deployable target. The `client_secret` returned on creation is what SDKs use for event ingestion. The `bundle_id` is **immutable after creation** — to change it, delete and recreate the app. Backend apps have no bundle_id.

```bash
owlmetry apps list --format json                                       # List all
owlmetry apps list --project-id <id> --format json                     # List by project
owlmetry apps view <id> --format json                                  # View details
owlmetry apps create --project-id <id> --name <name> --platform <platform> [--bundle-id <id>] --format json
owlmetry apps update <id> --name <new-name> --format json
```

- **Platforms:** `apple`, `android`, `web`, `backend`
- `--bundle-id` is required for apple/android/web, omitted for backend
- The create response includes `client_secret` — this is the SDK API key

### Metric Definitions

Metrics are project-scoped definitions that tell Owlmetry what structured data to expect from SDKs. There are two kinds:

- **Lifecycle metrics** (`--lifecycle`): track operations with a start → complete/fail/cancel flow. Use for things with duration — API calls, uploads, database queries. The SDK auto-tracks `duration_ms`.
- **Single-shot metrics** (no `--lifecycle`): record a point-in-time measurement. Use for snapshots — cache hit rates, queue depth, cold start time.

The metric definition must exist on the server **before** the SDK emits events for that slug, otherwise the server will reject the events.

```bash
owlmetry metrics list --project-id <id> --format json                   # List for one project
owlmetry metrics list --team-id <id> --format json                      # List across every accessible project in the team
owlmetry metrics view <slug> --project-id <id> --format json           # View details
owlmetry metrics create --project-id <id> --name <name> --slug <slug> [--lifecycle] [--description <desc>] --format json
owlmetry metrics update <slug> --project-id <id> [--name <name>] [--description <desc>] --format json
owlmetry metrics delete <slug> --project-id <id>
```

Slugs: lowercase letters, numbers, hyphens only (`/^[a-z0-9-]+$/`).

### Funnel Definitions

Funnels measure how users progress through a multi-step flow and where they drop off. Each funnel has an ordered list of steps, and each step has an `event_filter` that matches on `step_name` and/or `screen_name`.

Step definitions match directly on the step name passed to `step()` in the SDK — no prefix or transformation needed.

Both modes group events by `user_id` — events with no `user_id` are excluded from funnel analytics. Funnels support two analysis modes:
- **Closed mode** (`--closed` on query): sequential — a user must complete steps in order. The system uses each user's earliest timestamp per step and requires strict chronological ordering (step 2 must occur after step 1). Use for linear flows like onboarding or checkout.
- **Open mode** (default): independent — each step counts distinct users separately, regardless of other steps.

Maximum 20 steps per funnel.

```bash
owlmetry funnels list --project-id <id> --format json                   # List for one project
owlmetry funnels list --team-id <id> --format json                      # List across every accessible project in the team
owlmetry funnels view <slug> --project-id <id> --format json           # View details
owlmetry funnels delete <slug> --project-id <id>
```

**Creating funnels** — use `--steps-file` to avoid shell quoting issues with JSON:

```bash
# 1. Write steps to a JSON file
cat > /tmp/funnel-steps.json << 'EOF'
[
  {"name": "Step Name", "event_filter": {"step_name": "step-name"}},
  {"name": "Next Step", "event_filter": {"step_name": "next-step"}}
]
EOF

# 2. Create the funnel referencing the file
owlmetry funnels create --project-id <id> --name <name> --slug <slug> \
  --steps-file /tmp/funnel-steps.json [--description <desc>] --format json
```

**Updating funnel steps** — same pattern:
```bash
owlmetry funnels update <slug> --project-id <id> --steps-file /tmp/updated-steps.json --format json
```

Inline `--steps '<json>'` also works but is error-prone in shell environments due to JSON quoting. Prefer `--steps-file`.

Steps JSON format: `[{"name":"Step Name","event_filter":{"step_name":"step-name"}}]`

### Integrations

Integrations connect third-party services to sync data into user properties. Configured per-project. Two providers today:

- **RevenueCat** — subscription status, product, entitlements, revenue (properties prefixed `rc_`). Also backfills ASA campaign/ad-group/keyword *names* for paying users as a side effect.
- **Apple Search Ads** — resolves the numeric ASA IDs the Swift SDK captures at install time (`asa_campaign_id`, etc.) into human-readable names (`asa_campaign_name`, `asa_ad_group_name`, `asa_keyword`, `asa_ad_name`) for *every* attributed user, not just subscribers.

```bash
owlmetry integrations providers                                              # List supported providers
owlmetry integrations list --project-id <id> --format json                   # List configured

# RevenueCat
owlmetry integrations add revenuecat --project-id <id> --api-key <key> --format json
owlmetry integrations update revenuecat --project-id <id> --api-key <key> --format json
owlmetry integrations remove revenuecat --project-id <id>
owlmetry integrations sync revenuecat --project-id <id>                      # Bulk sync (queues background job)
owlmetry integrations sync revenuecat --project-id <id> --user <userId>      # Single user (synchronous)

# Apple Search Ads — Owlmetry generates the EC P-256 keypair server-side. Three-step setup:
owlmetry integrations add apple-search-ads --project-id <id>                 # Step 1: server generates keypair, prints public key for user to upload to Apple
owlmetry integrations update apple-search-ads --project-id <id> \            # Step 2: after user uploads public key and Apple returns IDs
    --client-id <SEARCHADS.*> --team-id <SEARCHADS.*> --key-id <id>
owlmetry integrations update apple-search-ads --project-id <id> --org-id <id>  # Step 3: finalize (auto-enables when all 4 IDs set)
owlmetry integrations test apple-search-ads --project-id <id>                # Validates credentials via /api/v5/acls
owlmetry integrations sync apple-search-ads --project-id <id>                # Backfill names on existing users
owlmetry integrations sync apple-search-ads --project-id <id> --user <userId>

# Copy credentials between projects in the same team (both providers)
owlmetry integrations copy revenuecat --from <sourceProjectId> --to <targetProjectId>
owlmetry integrations copy apple-search-ads --from <sourceProjectId> --to <targetProjectId>
```

**Copying credentials:** `integrations copy` is a **one-step clone** — the target is active immediately, no manual setup required. For **Apple Search Ads** the full config (keypair + client/team/key/org IDs) is duplicated verbatim; the response's `connection_test` field confirms Apple still accepts the copied credentials via a live `/acls` call, so you know the clone works end-to-end. For **RevenueCat** the API key is copied verbatim; a fresh `webhook_secret` is generated on the target (each project has its own webhook URL, so you add a second webhook in RevenueCat with the returned values if you want events delivered to the copy's project). Credentials are **duplicated, not shared** — rotating the source API key later means updating every copy. Returns 409 if the target already has an active integration for that provider, 404 if the source has none, 403 if the projects are in different teams or the caller isn't a team admin.

**RevenueCat:** `--api-key` is a RevenueCat **V2 Secret API key** (Project Settings → API Keys → + New secret API key). Required permissions — set at the section level (top-right dropdown on each section), not per individual sub-row: **Customer information → Read only** AND **Project configuration → Read only**; all other sections → No access. A webhook secret is auto-generated. The output includes a **Webhook Setup** section with the exact values to paste into RevenueCat (Settings → Webhooks → + New Webhook): webhook URL, authorization header, environment, and events filter. If the user lost that output, re-reveal the same webhook setup any time with `owlmetry integrations webhook-setup revenuecat --project-id <id>` (does not rotate; existing RevenueCat-side deliveries keep working). Admin role required.

**Apple Search Ads:** **Owlmetry generates the EC P-256 keypair server-side — never ask the user for a private key or an openssl command.** The three-step flow: (1) `integrations add apple-search-ads --project-id <id>` creates the integration and prints a public PEM. (2) The user invites (or reuses) an API user with role `API Account Read Only` at ads.apple.com → Account Settings → User Management, opens the API tab on that user, and pastes the public key there. Apple returns `clientId`, `teamId`, `keyId`. (3) The user runs `integrations update apple-search-ads` with the three IDs, then runs it again with `--org-id` (the numeric "Account ID" shown in the ads.apple.com profile menu). The integration auto-enables when all four IDs are present — do NOT pass `--enable`. To rotate the keypair, remove the integration and re-add; Owlmetry generates a new one and the user uploads the new public key to Apple (replacing the old one on the same API user). The v5 Campaign Management API is sunsetting **Jan 26, 2027** (replaced by a new Platform API Summer 2026) — this path will migrate when Apple publishes the new docs.

Bulk sync creates a tracked background job. The response includes a `job_run_id` you can monitor:

```bash
# Trigger sync and get the job run ID
owlmetry integrations sync revenuecat --project-id <id> --format json
# → { "syncing": true, "total": 200, "job_run_id": "uuid" }

# Monitor progress
owlmetry jobs view <job_run_id> --format json
```

Or use `owlmetry jobs trigger` directly for more control (e.g., `--wait` for blocking, `--notify` for email alerts):

```bash
owlmetry jobs trigger revenuecat_sync --team-id <id> --project-id <id> --wait
```

### Issues

Issues are automatically created by an hourly background scan that detects error-level events, deduplicates them by fingerprint (normalized message + source module), and groups related occurrences. Each issue tracks affected sessions, unique users, and app versions. **Network errors** (`sdk:network_request`) additionally discriminate on `${method} ${host}${templated_path}` so a failure to `api.revenuecat.com` doesn't collapse onto the same issue as a failure to your own backend; their titles are `Network error: METHOD host/path` and per-user IDs in the path (UUIDs, numbers, Firebase/Stripe/Mongo/Cuid/Nanoid/ULID/Auth0/DID-style opaque IDs) are templated to placeholders so the issue groups by endpoint shape, not by user.

**Status lifecycle:** `new` → `in_progress` (claimed by agent/user) → `resolved` (optionally with version) → may `regress` if the error reappears in a newer app version. Two off-ramps stop notifications without claiming a fix: `silenced` (terminal — stays silent even if the error keeps happening; use for transient infra blips you've decided to live with) and `snoozed` (auto-reverts to `new` and re-fires the `issue.new` push on the very next occurrence; use when you suspect a one-off and only want to be alerted if the assumption turns out wrong).

**Latest version flag:** Each issue includes `last_seen_app_version` and `first_seen_app_version` (denormalised from occurrences). To tell whether an issue is still happening on the current release, compare `last_seen_app_version` against the corresponding app's `latest_app_version` using the shared semver-aware comparator (handles `v` prefix and `(build)` suffix; equality is enough to flag "on latest"). The CLI's `issues list` and `issues view` colour the version green when it matches the app's latest, yellow when it differs.

### Apps & latest versions

Every app row carries `latest_app_version`, `latest_app_version_updated_at`, and `latest_app_version_source` (`"app_store"` for Apple apps resolved via the iTunes Lookup API; `"computed"` for Android/web/backend, derived from the highest `app_version` seen in production events). The `app_version_sync` system job refreshes this hourly; new Apple apps are also synced immediately on create. The job is system-scoped, so it cannot be triggered via the CLI/API on demand — wait for the next hourly run, or for Apple apps re-create the app to force an immediate sync. CLI surfaces (`apps view`, `apps list`, `users list`, `events view`, `issues list`/`view`) colour app versions green if they match the app's latest, yellow if they don't.

```bash
owlmetry issues list --project-id <id> [--status new] [--app-id <id>] [--dev] --format json
owlmetry issues view <issueId> --project-id <id> --format json              # Detail with occurrences + comments
owlmetry issues resolve <issueId> --project-id <id> --version 2.1.0         # Resolve (--version required — powers regression detection)
owlmetry issues silence <issueId> --project-id <id>                          # Suppress notifications, stays silenced even if it recurs (use for "don't want to hear about it again")
owlmetry issues snooze <issueId> --project-id <id>                           # Like silence but auto-reopens to 'new' on next occurrence (use for suspected one-offs)
owlmetry issues reopen <issueId> --project-id <id>                           # Reopen (resolved/silenced/snoozed → new)
owlmetry issues claim <issueId> --project-id <id>                            # Set to in_progress
owlmetry issues merge <targetId> --project-id <id> --source <sourceId>       # Merge two issues
owlmetry issues comment <issueId> --project-id <id> --body "Root cause: ..."  # Add investigation note
owlmetry issues comments <issueId> --project-id <id> --format json           # List comments
```

**Comments** are investigation notes attached to issues. Agents use them to document findings, root causes, and fixes. Comments are visible on the dashboard and preserved across merges.

**Merging**: If two issues are actually the same problem (different normalization), merge them. All fingerprints, occurrences, and comments move to the target issue.

**Notifications**: Each hourly scan also fires an instant `issue.new` notification per team summarizing newly-created and regressed *production* issues from that run — defaults to in-app + mobile push (email off), per-user toggleable in dashboard preferences. Separately, the per-project email digest (`issue.digest`) cadence is configurable via `owlmetry projects update <id> --issue-alert-frequency daily`. Options: `none`, `hourly`, `6_hourly`, `daily`, `weekly`.

## Querying

### Events

Events are the raw log records emitted by SDKs — every `Owl.info()`, `Owl.error()`, `Owl.step()`, etc. Query events when debugging specific issues, investigating user behavior, or reviewing what happened in a time window. Each event also carries a `country_code` (ISO-3166 alpha-2, stamped server-side from the ingest request, not sent by SDKs) and the `events`/`events view` output includes a Country column/field. Events and feedback also carry `sdk_name` (e.g. `owlmetry-swift`, `owlmetry-node`) + `sdk_version` (auto-stamped by the official SDKs); `events view` shows an SDK row, and `app_users` denormalises `last_sdk_name`/`last_sdk_version` so you can spot users still on a stale SDK. Issues denormalise `first_seen_sdk_version`/`last_seen_sdk_version` for the same reason — useful for answering "is this issue specific to SDK 0.1.x?".

```bash
owlmetry events [--project-id <id>] [--app-id <id>] [--since <time>] [--until <time>] [--level <levels>] [--user-id <id>] [--session-id <id>] [--screen-name <name>] [--limit <n>] [--cursor <cursor>] [--data-mode production|development|all] [--order asc|desc] --format json
owlmetry events view <id> --format json
```

Defaults to last 24 hours if no `--since`/`--until` specified. Default sort is `--order desc` (newest first). Pass `--order asc` to walk events chronologically — preferred when reconstructing a session or reading a breadcrumb timeline. The pagination cursor is tied to the current order, so keep `--order` consistent across pages.

`--level` accepts a single level (`--level error`) or a comma-separated list (`--level warn,error`). Allowed values: `info`, `debug`, `warn`, `error`.

### Investigate (breadcrumb timeline)

Investigate builds the best possible breadcrumb trail around a single event. If the target has a `session_id`, it pulls the full session from that app; otherwise it falls back to a `--window` time window. It then enriches with cross-app events for the same user in the same project (bounded by the session/window's time range) — so backend and client events appear together even when they don't share a `session_id`. Results are merged, deduped by event id, and shown ascending by timestamp.

```bash
owlmetry investigate <eventId> [--window <minutes>] --format json
```

Output is a single chronological `events` array with `target_event_id` flagging the event you passed in. The fallback `--window` (default 5 min) only applies when the target has no `session_id`.

### Users

```bash
owlmetry users <app-id> [--anonymous] [--real] [--search <query>] [--billing <tiers>] [--data-mode production|development|all] [--limit <n>] --format json
```

`--anonymous` and `--real` are mutually exclusive. `--billing` takes a comma-separated list of tiers (`paid`, `trial`, `free`) derived from RevenueCat-synced user properties — e.g. `--billing paid,trial` returns subscribers and trialists, omitting free users. Omitting the flag (or listing all three tiers) returns every tier. User rows include a `last_country_code` (most recent ingest country) rendered as a Country column and a `last_app_version` (most recent app version seen from that user) rendered as a Version column. They also carry `last_locale` (shown locale) and `last_preferred_language` (the user's wanted language). `--data-mode` (`production` default, `development`, `all`) filters by each user's `is_dev` flag, derived from their client (non-backend) events last-write-wins — so the default view excludes users seen only in development builds.

### Locale demand

```bash
owlmetry locales [--project-id <id> | --team-id <id>] [--app-id <id>] [--data-mode production|development|all] --format json
```

Decides where to localize next. Returns `by_locale` (users grouped by their **wanted** language — device preferred language, e.g. `fr-FR`, `pt-BR` — each with a `shipped` flag) and `by_country` (works for every user today). Pass `--project-id` or `--app-id` to populate the shipped/gap flags (`shipped: false` = demand for a language the app doesn't ship yet); they're `null` across multiple apps. The language breakdown fills in as users upgrade to the SDK that reports preferred language — until then, lean on the country breakdown. `--data-mode` (`production` default, `development`, `all`) filters by each user's `is_dev` flag (same dev/prod user concept as `users`), so the default view counts only production users.

### Metric Events & Aggregation

There are two ways to look at metric data:

- **`metrics events`** — raw metric event records, useful for debugging individual operations (e.g., "why did this specific upload fail?"). Shows each start/complete/fail/cancel/record event individually.
- **`metrics query`** — aggregated statistics (count, avg/p50/p95/p99 duration, error rate), useful for spotting trends and regressions. Supports grouping by app, version, environment, device, or time bucket.

```bash
owlmetry metrics events <slug> --project-id <id> [--phase start|complete|fail|cancel|record] [--tracking-id <id>] [--user-id <id>] [--since <time>] [--until <time>] [--environment <env>] [--data-mode <mode>] --format json
owlmetry metrics query <slug> --project-id <id> [--since <time>] [--until <time>] [--app-id <id>] [--app-version <v>] [--environment <env>] [--user-id <id>] [--group-by app_id|app_version|device_model|os_version|environment|time:hour|time:day|time:week] [--data-mode <mode>] --format json
```

### Funnel Analytics

Funnel queries return conversion rates and drop-off between steps. The output shows how many users entered each step and what percentage continued to the next. Use `--group-by` to segment results and compare conversion across environments or app versions.

```bash
owlmetry funnels query <slug> --project-id <id> [--since <time>] [--until <time>] [--closed] [--app-version <v>] [--environment <env>] [--group-by environment|app_version] [--data-mode <mode>] --format json
```

`--closed` = closed (sequential) funnel mode. Without this flag, open mode is used (steps evaluated independently).

### Audit Logs

Audit logs record who performed what action on which resource — creating an app, revoking an API key, changing a team member's role, etc. Query them when investigating configuration changes or tracking administrative activity. Requires `audit_logs:read` permission on the agent key (included in default agent key permissions).

```bash
owlmetry audit-log list --team-id <id> [--resource-type <type>] [--resource-id <id>] [--actor-id <id>] [--action create|update|delete] [--since <time>] [--until <time>] [--limit <n>] --format json
```

### Advertising Insights

Rank attributed users by lifetime USD revenue, broken down by campaign → ad group → keyword | ad, with **ad spend + ROAS** alongside revenue. The hierarchy is generic over `attribution_source` — today only `apple_search_ads` is shipped (the namespace reserves `meta`/`google-ads`/`tiktok` for later). The data combines three feeds: ASA campaign/ad-group/keyword/ad **names** + **spend** come from the Apple Search Ads integration's `apple_ads_sync` job (which now syncs both ID→name resolution AND spend metrics); lifetime **revenue** comes from RevenueCat (`total_revenue_usd_cents` on `app_users`, refreshed by the `revenuecat_sync` job). A user only contributes revenue once their RC subscriber data has been synced and their attribution IDs have been resolved to names.

Each row carries `user_count`, `paid_user_count` (lifetime — anyone who has ever paid, surfaced as the "Conv." column), `retained_user_count` (current — users on an auto-renewing paid subscription right now, excluding trials and cancelled-but-still-in-period; surfaced as the "Retained" column), `total_revenue_usd`, `arpu`, plus `total_spend_usd` and `roas` (null when no integration / no spend data). The `campaigns` response also returns project-wide `total_*` rollups (`total_user_count`, `total_paid_user_count`, `total_retained_user_count`, `total_revenue_usd`, `total_spend_usd`) and two staleness timestamps: `revenue_synced_at` (latest RC sync across the project's users) and `ad_metrics_synced_at` (latest ASA spend sync) — null when never synced. Non-USD ASA orgs surface a `currency_warning` (the org's reporting currency) and `roas` stays null because the conversion isn't done server-side. The CLI table prints `Users · Conv. · Retained · Revenue · ARPU [· Spend · ROAS]`; the summary line above it reads `<N> attributed users · <N> conversions · <N> retained · <revenue> lifetime revenue [· <spend> spend (ROAS <x>)]`.

```bash
owlmetry ads campaigns (--project-id <id> | --team-id <id>) [--app-id <id>] [--source apple_search_ads] [--limit <n>] --format json
owlmetry ads ad-groups <campaignId> --project-id <id> [--app-id <id>] [--source <source>] [--limit <n>] --format json
owlmetry ads leaves <adGroupId> --campaign-id <id> --project-id <id> [--app-id <id>] [--source <source>] [--limit <n>] --format json
owlmetry ads sync --project-id <id> --format json
```

- `ads campaigns` accepts either `--project-id` (single-project view) or `--team-id` (mutually exclusive — aggregates campaigns across every project in the team, mirroring the dashboard's "All projects" view). The team-scoped response gains a leading **Project** column on each row so you can drill back down with `ads campaigns --project-id <owning_project>` (or `ads ad-groups`/`ads leaves`, which remain project-scoped). `--app-id` only applies in single-project mode.
- `--source` defaults to `apple_search_ads`. Pass another network only if it's been added — invalid values are rejected by Commander before the call.
- `--app-id` scopes every query to a single app within the project; omit it for project-wide rollups.
- `--limit` caps rows (server clamps 1–500, default 100). Rows are ordered by `total_revenue_usd DESC, user_count DESC, id ASC`.
- `ads leaves` returns both keyword and ad rankings side-by-side because Apple attributes each install to one or the other depending on whether it came from a search keyword or an auto-driven ad placement. **`--campaign-id` is required** in addition to `--project-id` so the route can resolve the parent context.
- `ads sync` queues both `revenuecat_sync` and `apple_ads_sync` and returns their `job_run_id`s — monitor each with `owlmetry jobs view <runId>`. Admin role required (agent keys without admin get 403). `apple_ads_sync` refreshes both spend metrics and ID→name resolution. Use it when freshly-attributed users haven't shown up yet, or after the user runs an Apple Search Ads campaign update and wants spend + names refreshed without waiting for the next scheduled run (the daily 04:45 UTC cron now fans out `apple_ads_sync` across every project with an active integration).
- A row's `name` will be null when the campaign/ad-group/keyword/ad ID is known but Apple Search Ads hasn't been synced yet — re-run `ads sync` (or wait for the next `apple_ads_sync` run) to backfill names.

**Missing historical customers?** If a team just installed the SDK on an app where most paying customers already exist in RevenueCat, those users won't be in `app_users` yet — `revenuecat_sync` only refreshes rows the SDK (or RC webhooks) have already created. Run `owlmetry jobs trigger revenuecat_user_backfill --team-id <id> --project-id <id> --wait` to page every customer in the linked RC project and create/update `app_users` rows for each (sets subscriber state, lifetime USD revenue, ASA attribution properties; idempotent; anonymous RC IDs are skipped). After it finishes, re-run `ads sync` so attributed IDs resolve to names and the Advertising Insights page picks up the historical revenue.

### Time-Series Rollups (Stats)

Pre-aggregated daily + hourly counts backing dashboard sparklines and arbitrary trend queries. Eight underlying tables (`{events,metric_events,funnel_events,questionnaire_responses}_{daily,hourly}`) write one row per `(project, app, is_dev, bucket, kind-specific dimensions)` plus a `app_id IS NULL` project-rollup row whose distincts are project-level (a user active across two apps counts once in the rollup, twice across per-app rows). The aggregator re-aggregates the trailing 3 buckets on its hourly (`:05` UTC) and daily (`00:30` UTC) runs so late-arriving offline-mobile events still land in the right bucket; older gaps need a manual backfill. **The rollups are explicitly excluded from retention pruning and soft-delete cleanup** — counts are anonymous (no user / session IDs in the rows, only `COUNT` / `COUNT DISTINCT` integers), so year-views and long-tail sparklines survive after raw events have aged out.

```bash
owlmetry stats <kind> <grain> (--project-id <id> | --team-id <id>) [--app-id <id>] [--days <n> | --hours <n> | --from <iso> --to <iso>] [--data-mode production|development|all] [--slug <slug>] [--include-current] --format json
```

- **`<kind>`**: `events` | `users` | `sessions` | `metric_completions` | `funnel_completions` | `questionnaire_responses`. `users` and `sessions` are `COUNT(DISTINCT user_id)` / `COUNT(DISTINCT session_id)` per-bucket — **not summable across buckets** (a user active every day for a week counts seven times, not once). Plot them as a line; for true multi-bucket distincts fall back to raw-event scans.
- **`<grain>`**: `daily` (UTC calendar `day`) or `hourly` (UTC start-of-hour `timestamptz`). Day boundaries are always UTC — no user-timezone setting.
- **Scope**: pass exactly one of `--project-id` or `--team-id` (mutually exclusive; passing neither or both errors out). `--app-id` narrows to a single app within the chosen scope; omit it for the project rollup.
- **Window**: `--days <n>` (default 30 for daily) or `--hours <n>` (default 24 for hourly) for a trailing window. Or pass explicit `--from <iso> --to <iso>` (both required; daily takes `YYYY-MM-DD`, hourly takes ISO 8601 hour). Explicit `from/to` overrides the trailing window.
- **`--slug`**: required-ish for `metric_completions` / `funnel_completions` / `questionnaire_responses` when you want a single slug's series (otherwise the row is dimensional and you get every slug summed).
- **`--include-current`**: by default the in-progress UTC bucket is dropped so a partial day or hour doesn't render as a misleading dip. Pass `--include-current` to include it (e.g. for a live "today so far" counter).
- **Data mode**: `--data-mode production` (default), `development`, or `all`. Honoured by the rollup writes themselves (every bucket carries `is_dev`), so the toggle is a pure filter — no fan-out.

Response shape (zero-padded — missing buckets render as `value: 0` so consumers can plot a continuous line without gap-fill logic):

```json
{ "kind": "events", "grain": "daily", "from": "2026-04-21", "to": "2026-05-20",
  "data": [{ "bucket": "2026-04-21", "value": 1240 }, ...] }
```

**Backfill** — for first-time rollout (when an app already has months of raw events but the rollup tables are empty) or to repair a gap past the 3-bucket re-aggregation window: not exposed via CLI/MCP/API. The trigger-job route rejects `stats_aggregate_*` by design so a team-scoped agent key can't fire system-wide work. Backfills are an operator action — SSH into the production VPS, `cd /opt/owlmetry`, run `pnpm backfill`. It re-aggregates the trailing 365 days (daily + hourly) in one pass against the database directly, DELETE+INSERT idempotent so re-running is safe.

## Background Jobs

Background jobs are asynchronous server-side tasks with progress tracking and email notifications. Use them for long-running operations like syncing data from third-party services.

### List Runs

```bash
owlmetry jobs list --team-id <id> [--type <type>] [--status pending|running|completed|failed|cancelled] [--project-id <id>] [--since <time>] [--until <time>] [--limit <n>] --format json
```

### View Details

```bash
owlmetry jobs view <runId> --format json
```

### Trigger a Job

```bash
owlmetry jobs trigger revenuecat_sync --team-id <id> --project-id <id> --format json
```

Add `--wait` to poll until complete with a live progress bar. Add `--notify` to receive an email when the job finishes. Add `--param key=value` (repeatable) for job-specific parameters.

Project-scoped job types triggerable via the CLI: `revenuecat_sync` (refresh existing `app_users` rows from RC), `revenuecat_user_backfill` (page every customer in the linked RC project and create/update `app_users` rows — use after a fresh SDK install when paying customers pre-date the integration), `apple_ads_sync` (refresh ASA spend + ID→name resolution).

### Cancel

```bash
owlmetry jobs cancel <runId>
```

Only works on `running` jobs. Cancellation is cooperative — the handler checks and returns early.

### Duplicate Prevention

Only one instance of each job type (per project) can be running or pending at a time. Attempting to trigger a duplicate returns HTTP 409.

## MCP Endpoint (Alternative to CLI)

Instead of installing the CLI, AI agents can connect directly to the Owlmetry server via MCP (Model Context Protocol). This exposes the same management and query capabilities as the CLI without requiring installation or updates — the tools are always in sync with the deployed server.

### Setup

Add this to your MCP client configuration (Claude Desktop, Cursor, VS Code, etc.):

```json
{
  "mcpServers": {
    "owlmetry": {
      "url": "https://api.owlmetry.com/mcp",
      "headers": {
        "Authorization": "Bearer owl_agent_YOUR_KEY_HERE"
      }
    }
  }
}
```

For self-hosted instances, replace `api.owlmetry.com` with your server's domain. The endpoint is at `/mcp` on the same Fastify server.

### Available Tools (63)

| Domain | Tools |
|--------|-------|
| Auth | `whoami` |
| Projects | `list-projects`, `get-project`, `create-project`, `update-project` |
| Apps | `list-apps`, `get-app`, `create-app`, `update-app`, `list-app-users` |
| Events | `query-events`, `get-event`, `investigate-event` |
| Metrics | `list-metrics`, `get-metric`, `create-metric`, `update-metric`, `delete-metric`, `query-metric`, `list-metric-events` |
| Funnels | `list-funnels`, `get-funnel`, `create-funnel`, `update-funnel`, `delete-funnel`, `query-funnel` |
| Issues | `list-issues`, `get-issue`, `resolve-issue`, `silence-issue`, `snooze-issue`, `reopen-issue`, `claim-issue`, `merge-issues`, `list-issue-comments`, `add-issue-comment` |
| Reviews | `list-reviews`, `get-review`, `respond-to-review`, `delete-review-response` (⚠️ destructive — removes the public reply on Apple's side) |
| Ratings | `list-app-ratings`, `list-ratings-by-country`, `sync-app-ratings` |
| Integrations | `list-providers`, `list-integrations`, `add-integration`, `update-integration`, `remove-integration`, `copy-integration`, `sync-integration` |
| Jobs | `list-jobs`, `get-job`, `trigger-job`, `cancel-job` |
| Stats | `query-stats-bucketed` (daily / hourly time-series rollups for events / users / sessions / metric completions / funnel completions / questionnaire responses) |
| Audit Logs | `list-audit-logs` |

The server also exposes an `owlmetry://guide` resource with the operational guide (concepts, hierarchy, workflows).

## Key Notes

- Always use `--format json` when parsing output programmatically.
- **Global flags** available on all commands: `--endpoint <url>`, `--api-key <key>`, `--ingest-endpoint <url>`, `--team <name-or-id>`, `--format <format>`
- **Team profiles**: Config stores multiple team profiles keyed by team ID. `owlmetry switch` lists/switches the active profile. `--team` flag on any command uses a specific team's key without switching the active profile.
- **Two endpoints**: `endpoint` is the API server (for CLI/agent queries). `ingest_endpoint` is where SDKs send events. Both are saved in `~/.owlmetry/config.json`. For the hosted platform: `api.owlmetry.com` and `ingest.owlmetry.com`. For self-hosted: ingest defaults to the same as the API endpoint.
- **Config format**: `~/.owlmetry/config.json` stores `endpoint`, `ingest_endpoint`, `active_team` (team ID), and `teams` (a map of team ID → `{ api_key, team_name, team_slug }`).
- **Agent keys** (`owl_agent_...`) are for CLI queries. **Client keys** (`owl_client_...`) are for SDK event ingestion.
- **Time format:** relative (`1h`, `30m`, `7d`) or ISO 8601 (`2026-03-20T00:00:00Z`). Relative times go backwards from now — `1h` means "the last hour", `7d` means "the last 7 days".
- **Data mode:** `production` (default), `debug`, or `all` — filters events by their debug flag. SDKs auto-detect debug mode (DEBUG builds on iOS, `NODE_ENV !== "production"` on Node). Use `debug` mode during development to see test events; use `production` (the default) for real analytics.
- Ask the user for their email address; the verification code arrives by email.

## Typical Workflow

A typical end-to-end flow for adding Owlmetry to a new project:

1. **Sign up** (CLI): `owlmetry auth send-code` → verify code → team created, config saved
2. **Create a project** (CLI): `owlmetry projects create --name "..." --slug "..." --format json`
3. **Create apps** (CLI): `owlmetry apps create --platform apple --bundle-id com.example.myapp` (and/or android, web, backend)
4. **Note the client key**: from the app creation response — pass this to the SDK
5. **Integrate the SDK** (switch to `/owlmetry-swift`, `/owlmetry-android`, `/owlmetry-browser` or `/owlmetry-node` skill): Add the SDK dependency, configure with `ingest_endpoint` and client key, verify the project builds

After setup, the SDK skill will prompt the user to choose which instrumentation to start with. The three areas and what's needed:

| Area | CLI setup needed? | SDK skill |
|------|-------------------|-----------|
| **Event & error logging** | No — just add SDK calls | `Owl.info()`, `Owl.error()`, `Owl.warn()`, `Owl.debug()` |
| **Structured metrics** | Yes — `owlmetry metrics create` for each metric slug | `Owl.startOperation()`, `Owl.recordMetric()` |
| **Funnel tracking** | Yes — `owlmetry funnels create` with steps JSON | `Owl.step("step-name")` |

For metrics and funnels, the CLI defines **what** to track (server-side definitions), and the SDK implements **where** to track it (code instrumentation). The definition must exist before the SDK emits events for that slug.

6. **Connect integrations** (CLI, optional): `owlmetry integrations add revenuecat --project-id <id> --api-key <key>` — the output includes a Webhook Setup section with the exact values to paste into RevenueCat (Settings → Webhooks → + New Webhook). Run `owlmetry integrations sync revenuecat --project-id <id>` to backfill existing users
7. **Query data** (CLI): Use `owlmetry events`, `owlmetry metrics query`, and `owlmetry funnels query` to analyze behavior
