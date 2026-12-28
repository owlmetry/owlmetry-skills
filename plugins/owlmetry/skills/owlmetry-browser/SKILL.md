---
name: owlmetry-browser
description: >-
  Integrate the Owlmetry Web SDK (@owlmetry/browser) into a web app or
  website for analytics, events, error tracking, metrics, funnels, screen
  (page view) tracking, user identity, user properties, consent, a drop-in
  feedback UI, questionnaires (surveys / NPS / ratings) with draft saves
  and resume, file attachments, UTM / campaign attribution, and automatic
  capture of uncaught errors, failed or slow network requests, and page
  changes. Use when instrumenting a browser or JavaScript front end (React,
  Next.js, Vue, Nuxt, Svelte, Angular, or plain HTML with a script tag)
  with Owlmetry, adding a survey or a feedback form to a website, wiring
  login/logout identity or a cookie banner, or fixing a client key,
  bundleId, or Content Security Policy problem of the Web SDK.
allowed-tools: Read, Bash, Grep, Glob, AskUserQuestion
---

## What is Owlmetry?

Owlmetry is a self-hosted analytics platform. The Web SDK records events in the visitor's browser and delivers them to the Owlmetry server. It handles batching, compression, retries, offline storage, page close, sessions across tabs, and consent — you call logging methods and the SDK takes care of delivery.

The SDK is a static `Owl` object with zero runtime dependencies. It sets no cookies. Calls that log never throw and return at once. It ships as one npm package with two entry points:

- **`@owlmetry/browser`** — the core: events, errors, metrics, funnels, screens, identity, consent, attachments, and the headless feedback / questionnaire calls.
- **`@owlmetry/browser/ui`** — optional: a feedback form and a questionnaire dialog. Framework-free, isolated in a shadow root. Import it only where you use it.

This skill is for code that runs in a **browser**. For a Node.js server (API routes, server actions, workers) use `/owlmetry-node`. A full-stack framework such as Next.js usually needs both: one Owlmetry app per side, in the same project.

## How to prompt the user

**Every decision in this skill MUST use the `AskUserQuestion` tool.** Do not ask free-text yes/no questions in chat. Each decision below names its header (at most 12 characters) and its 2–4 option labels. Put the recommended option first, and keep the `(Recommended)` suffix on exactly one option. Where a rule says that the codebase points at another option, move the suffix and the first place to that option.

| Header | When |
|---|---|
| `Hostname` | Before you create the web app, when the codebase shows more than one |
| `Framework` | Before the install, when the codebase does not settle it |
| `Consent` | Before you write `configure()` |
| `Capture` | Before you write `configure()` |
| `First area` | After `configure()` works, before any instrumentation |
| `UI` | Only when the user wants feedback or questionnaires |

`Consent` and `Capture` belong together: ask both in one `AskUserQuestion` call.

## Version Check

Run silently. Only inform the user if an update is available.

- **SDK version**: `npm ls @owlmetry/browser --json 2>/dev/null` for the current version, `npm view @owlmetry/browser version 2>/dev/null` for the latest. If newer, offer `npm install @owlmetry/browser@latest`. For a script tag, compare the version in the `src` URL.

If `npm view` finds no package, the SDK is not published yet. Tell the user and stop; do not install a package with a similar name.

Skill updates arrive through Claude Code's plugin marketplace (`/plugin marketplace update owlmetry-skills`).

## Prerequisites

You need three values. All come from the CLI setup flow:

| Value | What it is |
|---|---|
| `endpoint` | The **ingest** host: `ingest_endpoint` in `~/.owlmetry/config.json`. `https://ingest.owlmetry.com` for the hosted platform. Not the dashboard and not `api.owlmetry.com` |
| `apiKey` | The client key (`owl_client_...`) of an app with the platform **`web`** |
| `bundleId` | The `bundle_id` of that app. It must match exactly |

If the user has no web app in Owlmetry yet, follow the `/owlmetry-cli` skill first. It handles sign-up, project creation, and app creation. Create the app with `--platform web` and with the primary hostname of the site as the bundle ID:

```bash
owlmetry apps create --project-id <id> --name "<ProjectName> Web" --platform web --bundle-id app.example.com --format json
```

- **The platform must be `web`.** Do not reuse the key of an iOS, Android, or backend app: the server restricts web keys because they are public.
- **`bundleId` is a fixed name, not the current host.** Use the same value on localhost, previews, and production. Never compute it from `location.hostname`.
- Find the hostname in the codebase (`homepage` in `package.json`, `CNAME`, a site URL in the framework config, the deploy config). If you find more than one candidate, use `AskUserQuestion` with the header `Hostname` and one option per candidate, the production one first with the suffix `(Recommended)`.

A self-hosted server must be a version that supports the browser SDK. Sites do not go into its `CORS_ORIGINS`: that list is for the dashboard only.

> **Any time you need to run an `owlmetry` CLI command** (querying events, creating metrics or funnels, listing apps), **load the `/owlmetry-cli` skill first**. Do not guess CLI syntax.

## Choose the Framework

Read `package.json` and the entry files. If the repository has one web app and its framework is clear, tell the user what you found and continue. Otherwise use `AskUserQuestion` (header `Framework`):

- `Single-page app (Recommended)` — React, Vue, Svelte, or Angular with a bundler. npm install, one `owlmetry.ts` file.
- `Next.js` — npm install, `instrumentation-client.ts`.
- `Nuxt or SvelteKit` — npm install, client plugin or client hooks.
- `Plain HTML` — no bundler. Script tag with a stub.

Move `(Recommended)` to the option that fits the codebase best.

## Install

### npm

```bash
npm install @owlmetry/browser
```

Use the package manager of the project (`pnpm add`, `yarn add`, `bun add`). The package has types, ESM and CommonJS, and it is safe to import on a server, where every call does nothing.

### Script tag

Use this only for a site without a bundler. Put it in the `<head>`, in front of the site's own scripts. Replace `<version>` with the exact version from `npm view @owlmetry/browser version`; never leave it out.

```html
<script>
!function(w){if(w.Owlmetry)return;var q=[],O={};
"configure info debug warn error step recordMetric screen setUser clearUser setUserProperties setConsent optIn optOut"
.split(" ").forEach(function(m){O[m]=function(){(q.length<100||/^(setC|opt)/.test(m))&&q.push([m,[].slice.call(arguments),Date.now()])}});
w.Owlmetry={Owl:O,_q:q}}(window);
</script>
<script async src="https://unpkg.com/@owlmetry/browser@<version>/dist/owlmetry.iife.js" crossorigin="anonymous"></script>
<script>
Owlmetry.Owl.configure({ endpoint: "https://ingest.owlmetry.com", apiKey: "owl_client_...", bundleId: "app.example.com" });
</script>
```

- The first script is a stub. Copy it unchanged. It keeps up to 100 calls, and every consent call (`setConsent`, `optIn`, `optOut`), until the SDK has loaded, so the site also works when a blocker stops the SDK.
- The global is `Owlmetry`, so every call in this skill becomes `Owlmetry.Owl.info(...)`.
- For the drop-in UI, load `dist/owlmetry.full.iife.js` instead. It adds `Owlmetry.ui`.
- The stub knows only the calls that return nothing. `startOperation()`, `flush()`, `Owl.sessionId`, feedback, questionnaires, and `Owlmetry.ui` exist only after the SDK has loaded. Use them in event handlers or after the `load` event, with optional chaining:

```js
window.addEventListener("load", () => {
  Owlmetry.ui?.autoPresentQuestionnaire("nps", { trigger: { launches: 3 } });
});
```

To pin the file contents, add `integrity="sha384-<hash>"` to the second script. This prints the hash of a published version, or an error and no hash when the download fails. For the UI build, use `owlmetry.full.iife.js` in all places:

```bash
curl -fsSL "https://unpkg.com/@owlmetry/browser@<version>/dist/owlmetry.iife.js" -o /tmp/owlmetry.iife.js \
  && openssl dgst -sha384 -binary /tmp/owlmetry.iife.js | openssl base64 -A
```

The release notes of that version on GitHub (`https://github.com/owlmetry/owlmetry-browser/releases`) list `sha384-<hash>` of each script file from the CI build. The two values must be equal. When they differ, do not use the file, and tell the user.

## Decide Consent and Capture

First search the codebase for a consent tool: `cookieconsent`, `onetrust`, `cookiebot`, `usercentrics`, `klaro`, `iubenda`, `osano`, `gtag('consent'`, or a home-made banner. Then ask both questions with one `AskUserQuestion` call.

**Header `Consent`** — "How should the SDK start for a visitor who has not decided yet?"

- `Granted (Recommended)` — records and sends at once. `consent: "granted"`, the default.
- `Pending` — for sites with a consent banner or visitors in the EU / UK. Stores and sends nothing until `Owl.setConsent()`. The last 200 events wait in memory.
- `No browser storage` — records at once but writes nothing to web storage. `persistence: "memory"`. Each page load is then a new visitor and a new session, and an opt-out lasts only until the next page load. If visitors can opt out, the site must store that choice itself.

If the site has a consent banner, move `(Recommended)` to `Pending`. The choice has legal effects, so do not tell the user that an option makes the site compliant.

**Header `Capture`** — "What should the SDK record without extra code?"

- `Everything (Recommended)` — uncaught errors, page changes, failed and slow requests, campaign of the first visit. The defaults.
- `No requests` — everything except network requests. `networkTrackingEnabled: false`.
- `Errors only` — uncaught errors, plus session starts and tab show / hide events. `screenTrackingEnabled: false`, `networkTrackingEnabled: false`, `attributionEnabled: false`.
- `Minimum` — only your own calls, plus session starts and tab show / hide events. The three options of `Errors only`, and `captureUnhandled: false`.

`sdk:session_started`, `sdk:app_foregrounded`, and `sdk:app_backgrounded` have no switch: with consent, every option records them. If the user does not want them, drop them in `beforeSend` by returning `null`.

Paths in screen names and request URLs are masked by default. The SDK removes the query from the page and request URLs that it records. It also cleans the URLs in error texts, see [Log Events](#log-events).

## Configure

Call `Owl.configure()` once, as early as possible, at the **top level of a module that only runs in the browser**. Do not call it in a React `useEffect` of the root component: effects of children run first, and `autoPresentQuestionnaire()` in a child does nothing before `configure()`.

The client key is public, so it may be in the bundle. Environment variables keep it out of the source and let you switch servers.

### Single-page app (Vite)

```ts
// src/owlmetry.ts
import { Owl } from "@owlmetry/browser";

Owl.configure({
  endpoint: import.meta.env.VITE_OWLMETRY_ENDPOINT,
  apiKey: import.meta.env.VITE_OWLMETRY_CLIENT_KEY,
  bundleId: "app.example.com",
  appVersion: __APP_VERSION__,
});
```

Import it as the first line of the entry file (`main.ts` / `main.tsx`): `import "./owlmetry";`. Define the version in the Vite config, and declare it in `vite-env.d.ts` with `declare const __APP_VERSION__: string;`:

```ts
// vite.config.ts
import { defineConfig } from "vite";
import pkg from "./package.json";

export default defineConfig({
  define: { __APP_VERSION__: JSON.stringify(pkg.version) },
});
```

For Angular, import the same file first in `main.ts`, with the values from the environment files.

### Next.js

Next.js 15.3 and later runs `instrumentation-client.ts` in the browser before the app starts. Put it in the project root, or in `src/` when the project uses that folder:

```ts
// instrumentation-client.ts
import { Owl } from "@owlmetry/browser";

Owl.configure({
  endpoint: process.env.NEXT_PUBLIC_OWLMETRY_ENDPOINT!,
  apiKey: process.env.NEXT_PUBLIC_OWLMETRY_CLIENT_KEY!,
  bundleId: "app.example.com",
  appVersion: process.env.NEXT_PUBLIC_APP_VERSION,
});
```

```ts
// next.config.ts
import type { NextConfig } from "next";
import pkg from "./package.json";

const nextConfig: NextConfig = {
  env: { NEXT_PUBLIC_APP_VERSION: pkg.version },
};

export default nextConfig;
```

In older versions, make a client component and render it first in the root layout. The call stays outside the component. It also runs on the server, where it does nothing. `location`, `document`, and `window` do not exist there, so an option that reads one of them needs a `typeof` check, such as `isDev` under [Options](#options):

```tsx
// app/owlmetry.tsx
"use client";
import { Owl } from "@owlmetry/browser";

Owl.configure({
  endpoint: process.env.NEXT_PUBLIC_OWLMETRY_ENDPOINT!,
  apiKey: process.env.NEXT_PUBLIC_OWLMETRY_CLIENT_KEY!,
  bundleId: "app.example.com",
});

export function Owlmetry() {
  return null;
}
```

Write `process.env.NEXT_PUBLIC_...` in full. Next.js replaces the literal text, so a destructured or computed name is `undefined` in the browser.

### Nuxt and SvelteKit

- **Nuxt**: `plugins/owlmetry.client.ts`. Call `Owl.configure()` inside `defineNuxtPlugin`, with the values from `useRuntimeConfig().public`.
- **SvelteKit**: the top level of `src/hooks.client.ts`, with the values from `$env/static/public` (SvelteKit 3: `$app/env/public`).

### What `configure()` does

- It never throws. It returns `false` when the SDK stays off, and the browser console tells why (`[Owlmetry] configure() ignored: ...`). For a bot it tells this only with `debug: true`.
- A second call with the same endpoint, key, and `bundleId` does nothing, so hot reload and React Strict Mode are safe. **It also ignores changed options.** To change consent later, call `Owl.setConsent()`, not `configure()`.
- Up to 100 calls before `configure()` are kept and replayed with their original time. Consent calls are never dropped, also not above that number.

### Options

`endpoint`, `apiKey`, and `bundleId` are required. The options you need most:

| Option | Default | Use it for |
|---|---|---|
| `appVersion` | — | Version of the site. **Set it.** Issue regressions are found by its order, so use a semantic version or a date (`2026.12.28`), never a commit hash |
| `buildNumber` | — | Commit hash of the build. It tells which source maps fit a stack: stacks arrive as the browser reports them |
| `isDev` | `true` on `localhost` with `http:` or a port | Development data. Preview and staging sites count as **production** unless you set this |
| `consent` | `"granted"` | See [Privacy and Consent](#privacy-and-consent). An unknown value, such as `null`, counts as `"pending"` |
| `respectGlobalPrivacyControl` | `false` | Treat the browser's Global Privacy Control signal as `"denied"` |
| `persistence` | `"localStorage"` | `"memory"` writes nothing to web storage |
| `captureUnhandled` | `true` | Automatic errors |
| `ignoreErrors` | `[]` | Automatic errors to drop. A string matches a part of the message; a `RegExp` works too. Both see the message as it is sent, with [cleaned URLs](#log-events), so a pattern cannot match a query that was removed |
| `networkTrackingEnabled` | `true` | `false`, or `{ ignoreUrls, captureSuccess, slowRequestMs, maskUrlPaths }` |
| `screenTrackingEnabled` | `true` | `false`, or `{ screenName, maskPathIds, trackHash, navigationSource }` |
| `attributionEnabled` | `true` | Campaign of the first visit |
| `beforeSend` | — | Last hook: change an event, or return `null` to drop it |
| `ignoreBots` | `true` | The SDK stays off for crawlers and automated browsers. Set `false` in browser tests that check events |
| `supportedLanguages` | — | Languages the site ships, for the locale demand report |
| `consoleLogging` | value of `isDev` | Print your events to the browser console |
| `debug` | `false` | Print what the SDK does. Turn it on while you verify |

The rest have good defaults: `flushOnBackground`, `flushIntervalMs`, `flushThreshold`, `maxBufferSize`, `compressionEnabled`, `sessionTimeoutMs`.

```ts
Owl.configure({
  endpoint,
  apiKey,
  bundleId: "app.example.com",
  appVersion: "1.4.0",
  isDev: typeof location !== "undefined" && location.hostname !== "app.example.com",
  networkTrackingEnabled: { ignoreUrls: ["https://maps.example.com/", /\/health$/], slowRequestMs: 5000 },
  ignoreErrors: ["Loading chunk"],
  beforeSend: (event) => (event.screen_name?.startsWith("/admin") ? null : event),
});
```

## Content Security Policy

Search for a policy: a `Content-Security-Policy` header in the server, framework, or host config, or a `<meta http-equiv>` tag. If there is one, add both hosts. Events go to the ingest host, and attachments are uploaded to the API host:

```
connect-src https://ingest.owlmetry.com https://api.owlmetry.com
```

- For a self-hosted server, use its own ingest and API hosts.
- Script tag, policy with a nonce: put the page's nonce on all three `<script>` tags. Add no host to `script-src`.
- Script tag, policy with neither a nonce nor `'unsafe-inline'`: allow only the exact file in `script-src`, `https://unpkg.com/@owlmetry/browser@<version>/dist/owlmetry.iife.js` (or `owlmetry.full.iife.js`), and change it with each version. Or serve a copy of the file from the site itself, which `'self'` allows. Allow the two inline scripts by their `sha256` hashes, or move them to files of the site.
- Script tag, policy with `'unsafe-inline'`: add only that file URL. A nonce or a hash makes browsers ignore `'unsafe-inline'`, and the other inline scripts of the site stop.
- **Never add the bare host `https://unpkg.com`.** It serves every npm package, so it allows the scripts of an attacker too.
- UI: Safari before 16.4 and Firefox before 101 need the nonce for styles. Pass it as `styleNonce` to the UI functions.

The SDK uses no `eval` and writes no HTML.

## User Identity (set up during initial configuration)

This is part of the basic setup. Do it now, before moving on to instrumentation. Find where the site handles authentication and add:

```ts
// After login, and on every page load with a signed-in user
Owl.setUser(user.id);

// In the logout handler
Owl.clearUser();
```

- `setUser()` links the anonymous visitor to the user, so events from before the login belong to the user too. A repeated call with the same ID does nothing, so it is safe on every page load.
- `clearUser()` starts a **new anonymous visitor and a new session**. This differs from the Swift and Android SDKs. Later events never belong to the user who logged out. Without a user it does nothing. `setUser()` with the ID of another user does the same first.
- **While consent is pending, a logout or a switch to another user drops the events held so far**: the person who caused them never accepted. `clearUser()` also works while consent is pending or denied. It then removes the user of an earlier visit from the browser, with the session, the attribution, and all else that is kept about that user.
- **Call `clearUser()` only in the logout handler.** Most auth hooks report "no user" for a moment while they load. A `clearUser()` in that branch splits the visitor on every page load.
- **Use an ID that nobody can guess**, such as a UUID, and not an email address. See [Security](#security).
- If the project also has mobile apps or a backend, use the same user ID there. That joins the timelines.

```tsx
import { useEffect } from "react";
import { Owl } from "@owlmetry/browser";

export function OwlmetryIdentity({ userId }: { userId: string | undefined }) {
  useEffect(() => {
    if (userId) Owl.setUser(userId);
  }, [userId]);
  return null;
}
```

Read-only values: `Owl.currentUserId` (the user ID, else the anonymous ID), `Owl.sessionId`, `Owl.isConfigured`. The IDs are `null` before `configure()` and while consent is denied.

## Link the Browser to a Node.js Backend

When the site calls its own backend and that backend uses `/owlmetry-node`, send the session ID. Events of both sides then share one session:

```ts
const sessionId = Owl.sessionId;
await fetch("/api/orders", {
  method: "POST",
  headers: { "Content-Type": "application/json", ...(sessionId && { "X-Owl-Session-Id": sessionId }) },
  body: JSON.stringify(order),
});
```

- Read `Owl.sessionId` for each request. A session ends after 30 idle minutes, so do not store the ID.
- Send the header only to your own backend. If the API is on another origin, add `X-Owl-Session-Id` to its `Access-Control-Allow-Headers`; otherwise the browser blocks the request.
- The backend reads the header with `Owl.withSession(...)`. See "Per-Request Session Scoping" in `/owlmetry-node`.

## Framework Error Handlers

`captureUnhandled` sees only errors that reach `window`. Frameworks catch errors in components and keep them, so connect their handlers. Always hand over the error object.

**React 19** — errors that no boundary catches arrive automatically. For errors that a boundary catches:

```tsx
import { createRoot } from "react-dom/client";
import { Owl } from "@owlmetry/browser";
import { App } from "./App";

createRoot(document.getElementById("root")!, {
  onCaughtError: (error) => {
    console.error(error);
    Owl.error(error);
  },
}).render(<App />);
```

In React 18, call `Owl.error(error)` in `componentDidCatch` of each error boundary.

**Next.js App Router** — add this effect to every `error.tsx` and to `global-error.tsx`. Keep the rest of the file, such as its retry button. The `digest` finds the matching error in the server logs:

```tsx
"use client";
import { useEffect } from "react";
import { Owl } from "@owlmetry/browser";

export default function ErrorPage({ error }: { error: Error & { digest?: string } }) {
  useEffect(() => {
    Owl.error(error, undefined, { digest: error.digest });
  }, [error]);
  return <h2>Something went wrong</h2>;
}
```

**Vue** — in `main.ts`. In Nuxt, use `nuxtApp.hook("vue:error", (error) => Owl.error(error))` in the plugin:

```ts
import { createApp } from "vue";
import { Owl } from "@owlmetry/browser";
import App from "./App.vue";

const app = createApp(App);
app.config.errorHandler = (error, _instance, info) => {
  console.error(error);
  Owl.error(error, undefined, { vue_info: info });
};
app.mount("#app");
```

**SvelteKit** — in `src/hooks.client.ts`:

```ts
import { Owl } from "@owlmetry/browser";

// SvelteKit 2 passes `status`; SvelteKit 3 passes a 404 as a plain object
export const handleError = ({ error, status }: { error: unknown; status?: number }) => {
  console.error(error);
  if (error instanceof Error && status !== 404) Owl.error(error);
};
```

**Angular** — provide an `ErrorHandler` whose `handleError(error)` calls `console.error(error)` and `Owl.error(error)`.

If the project already has such a handler, add the `Owl.error()` call to it. Do not replace it.

## Verify the Integration

1. Run the type check and the build of the project.
2. Set `debug: true` for now. Ask the user to open the site, or open it yourself if the user allows it. **An automated browser counts as a bot**, so the SDK stays off in Playwright, Puppeteer, or Selenium unless you set `ignoreBots: false`.
3. The console must show no `[Owlmetry]` error. What the network panel must show depends on the `Consent` choice:
   - `Granted`: `POST <endpoint>/v1/ingest` with status 200 after about one second.
   - `No browser storage`: the same. Each reload starts a new session.
   - `Pending`: use a private window, because a stored decision wins over `"pending"`. There must be no request to `/v1/ingest` before the visitor decides. Then accept the banner, and the `POST` must follow. If it does not, the banner does not call `Owl.setConsent("granted")`.
4. Load `/owlmetry-cli` and query the events. A local site sends development data, which the default query hides:

```bash
owlmetry events --app-id <app-id> --since 10m --data-mode development --format json
```

Expect `sdk:session_started` with every `Capture` choice. Expect `sdk:screen_appeared` only with `Everything` and `No requests`, or when the code calls `Owl.screen()`. Remove `debug: true` afterwards.

## Next Steps — Codebase Instrumentation

Once events arrive, **you MUST stop here and ask the user** which area to instrument first, even if the original prompt was "instrument the app". Use `AskUserQuestion` (header `First area`, `multiSelect: true`):

- `Events and errors (Recommended)` — audit user actions, error handling, and key flows; add `Owl.info()` / `Owl.warn()` / `Owl.error()`. No CLI setup.
- `Metrics` — durations and success rates of operations. **CLI first**: each slug needs `owlmetry metrics create`.
- `Funnels` — drop-off in signup, checkout, or activation. **CLI first**: `owlmetry funnels create`.
- `Feedback and surveys` — a feedback form or questionnaires. Questionnaires must exist on the server first.

Then audit the codebase for all relevant places, and present a summary of the proposed changes before you edit.

## Log Events

| Level | Use it for |
|---|---|
| `info` | Normal actions and outcomes. The default |
| `debug` | Detail that is useful only during development |
| `warn` | Something went wrong, but the site can continue: failed validation, fallback, missing optional data |
| `error` | A caught exception or a hard failure. **Error events open issues** |

```ts
Owl.info("Project created", { template: "blank", member_count: 3 });
Owl.warn("Coupon rejected", { reason: "expired" });

try {
  await saveDocument(id);
} catch (error) {
  Owl.error(error, "Could not save the document", { document_id: id });
}

// Without an error object
Owl.error("Checkout has no payment method", { country: "DE" });

// Options are the last argument
Owl.info("Filter applied", { filter: "price" }, { screenName: "Search", sourceModule: "search-panel" });
```

- **Pass the caught value itself to `Owl.error()`.** The SDK reads its type, stack, code, and causes (`_error_*` attributes). The second argument replaces the error's own message; leave it out (or pass `undefined`) to keep that message.
- **URLs in error texts are cleaned.** In the error's message, stack, and causes, each URL loses its query, its `user:password@`, and a hash that holds `=` or `&`. Hash routes stay. This is also so for an uncaught error that the browser reports only as a text and a file address. A relative URL is cleaned only when it starts with `/` and its query has a `=`, such as `/reset?token=...`.
- **Your own texts are sent as they are**: messages, attributes, and the error that you give to `operation.fail()`. Do not put a URL with a secret into them.
- **Keep messages constant.** Issues are grouped by message and `sourceModule`. Put IDs and values into attributes, not into the message.
- Attribute values can be of any type and are sent as text. `null` and `undefined` are left out. Limits: 64 keys, 64 characters per key, 200 characters per value, 2000 characters per message. Longer text is cut.
- Leave `screenName` out: events get the current screen automatically.
- The same event more than 10 times in 60 seconds is dropped.

### Instrumentation principles

1. **Log outcomes, not steps.** One event for "Order placed", not one each for the click, the validation, and the request.
2. **Pack attributes wide.** One event with ten attributes is better than ten events. High-cardinality values such as order IDs are welcome.
3. **Aggregate hot paths.** Never log per scroll, `mousemove`, keystroke, render, list row, or retry. Log the final outcome with counts.
4. **Pick by the question.** Single records → event. Duration and success rate over time → `startOperation()`. One value over time → `recordMetric()`. Drop-off → `step()`. Page views → automatic screens.

**Never put these in messages or attributes**: passwords, tokens, card numbers, request or response bodies, text the visitor typed. Do not log from render functions or component bodies; use event handlers and effects.

## Screens

Page loads and route changes are recorded without code, for History API routers and full page loads. The screen name is the path with IDs masked: `/orders/4711` becomes `/orders/:id`. Each screen gives `sdk:screen_appeared` and `sdk:screen_disappeared` with `_duration_ms`, which counts only visible time. Both have the level `debug`.

For readable names, use the `screenName` option. It gets a `URL`. Return `null` to skip a page, or `undefined` for the default name:

```ts
Owl.configure({
  endpoint,
  apiKey,
  bundleId: "app.example.com",
  screenTrackingEnabled: {
    screenName: ({ pathname }) => {
      if (pathname === "/") return "Home";
      if (pathname.startsWith("/blog/")) return "Blog post";
      return undefined;
    },
  },
});
```

- Hash router (`/#/orders`): set `trackHash: true`.
- `Owl.screen("Checkout")` names a screen by hand, for example a step of a wizard with one URL. **The first call turns the automatic screens off for the rest of the page.** Use one way or the other, not both.
- Paths with slugs that are private (names, titles) are not masked. Handle them in `screenName`.

## Structured Metrics

Use metrics for aggregated statistics (p50 / p95 / p99, success rate). The definition must exist on the server **before** the SDK sends events for the slug:

```bash
owlmetry metrics create --project-id <id> --name "Photo Export" --slug photo-export --lifecycle --format json
```

```ts
const operation = Owl.startOperation("photo-export", { format: "png" });
try {
  const pages = await exportPhotos();
  operation.complete({ pages });
} catch (error) {
  operation.fail(error);
}

// One value at one point in time (a metric without --lifecycle)
Owl.recordMetric("cart-size", { items: 3 });
```

- End every operation with exactly one `complete()`, `fail(error)`, or `cancel()`. A second call is ignored. `duration_ms` and `tracking_id` are added for you.
- `fail(error)` sends the text of the error as it is, with the full URLs in it. When these can hold a secret, pass a fixed text, such as `operation.fail("upload failed")`, and log the error with `Owl.error(error)`.
- Start only when work begins, not for a cache hit or a skipped run.
- An operation lives in memory. Do not start one that must survive a full page load; use a funnel for that.
- Slugs have lowercase letters, digits, and hyphens.

## Funnel Tracking

Define the funnel on the server, then record its steps. The name in `Owl.step()` must match `step_name` in the definition.

```ts
Owl.step("signup-started");
Owl.step("account-created", { method: "email" });
Owl.step("first-project");
```

```bash
cat > /tmp/funnel-steps.json << 'EOF'
[
  {"name": "Signup started", "event_filter": {"step_name": "signup-started"}},
  {"name": "Account created", "event_filter": {"step_name": "account-created"}},
  {"name": "First project", "event_filter": {"step_name": "first-project"}}
]
EOF

owlmetry funnels create --project-id <id> --name "Activation" --slug activation \
  --steps-file /tmp/funnel-steps.json --format json
```

- Use 3–6 steps for one flow. Each step must be a point that **every** user passes on the way to the goal.
- **Only `Owl.step()` events are funnel steps.** An automatic page view is not one: a page view that is a step needs its own `Owl.step()` call. A `screen_name` in the `event_filter` only narrows a step to the `Owl.step()` calls made on that screen.
- Optional clicks are events, not steps. Alternative paths are separate funnels.
- A step belongs to the outcome (the account exists), not to the click.
- Funnels span the apps of a project. A step on the web and the next one in a mobile app or a backend work together when all sides use the same user ID.

## User Properties

```ts
Owl.setUserProperties({ plan: "pro", company: "Night Owls Ltd" });
Owl.setUserProperties({ trial_ends: "" }); // an empty value deletes the key
```

Values are strings. Limits: 50 properties, 50 characters per key, 200 per value. Properties merge on the server, and only changed values are sent, so the call is safe on every page load. Properties of an anonymous visitor move to the user at `setUser()`.

The keys `_*`, `rc_*`, `asa_*`, and `attribution_source` are reserved: the server refuses them from a web key. Set billing data from the backend.

**Attribution** needs no code. On the first visit the SDK stores `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `web_click_id_type` (only the type, such as `gclid`, never its value), `web_referrer_host`, and `web_landing_path` as user properties. A direct visit stores nothing.

## Choose the UI

Before you add feedback or questionnaires, use `AskUserQuestion` (header `UI`):

- `Drop-in UI (Recommended)` — the dialogs and the inline form of `@owlmetry/browser/ui`. Accessible, light and dark mode, all texts replaceable.
- `Own UI` — build the form with the site's components and call the headless functions.

If the site has a strict design system and its own form components, move `(Recommended)` to `Own UI`.

## Collect User Feedback

### Drop-in UI

```ts
import { mountFeedback, openFeedback } from "@owlmetry/browser/ui";

// A dialog, from a click handler
openFeedback({
  email: user?.email,
  onSubmitted: (receipt) => console.log(receipt.id),
});

// A form inside the page
const form = mountFeedback(document.querySelector("#feedback")!, { showsContactFields: false });
form.close(); // takes it off the page
```

To keep the UI out of the main bundle, load it on demand:

```ts
button.addEventListener("click", async () => {
  const { openFeedback } = await import("@owlmetry/browser/ui");
  openFeedback();
});
```

In React, call `mountFeedback()` in an effect with a ref, and return `() => form.close()`. The UI functions never throw. When they cannot show anything, the console tells why.

- The form works in every consent state. Without consent, the message is sent without user ID and session ID.
- With `showsContactFields: false`, a prefilled `email` that is not valid is left out, and the message is still sent.
- Both functions return a handle with `close()` and `element`. `element` is `null` while the UI is off the page.
- A dialog that the page removes from the DOM, for example with its whole `<body>`, counts as closed: `onCancel` runs, or `onSubmitted` when the message was already on its way and arrives.

### Own UI

```ts
import { Owl, type OwlError } from "@owlmetry/browser";

try {
  const receipt = await Owl.sendFeedback(message, { name, email });
  showThanks(receipt.id);
} catch (error) {
  const { code } = error as OwlError; // "empty_message", "invalid_input", "network_error", ...
  showError(code);
}
```

`sendFeedback()` rejects on failure and does not retry, so show the error and let the visitor try again. A message has at most 4000 characters. Feedback also works without consent, because the visitor asks for it; it then carries no IDs.

Send feedback directly from the browser. A detour over your own backend is not necessary. Submissions appear on **Dashboard → Feedback** and in `owlmetry feedback list`.

### Look and texts

All UI functions take `theme` (`"auto"`, `"light"`, `"dark"`), `tint`, `styleNonce`, and `strings` (any part of the texts). **The default texts are English**, so pass `strings` on a site in another language. `tint` must be a plain color value, such as `#0a7d55`. `var(--brand)` does not work there: put `[data-owlmetry] { --owl-color-primary: var(--brand) }` in the styles of the page instead. For more, use CSS:

```css
[data-owlmetry] {
  --owl-color-bg: #fffaf0;
  --owl-radius: 6px;
  --owl-font-family: "Inter", sans-serif;
}
[data-owlmetry]::part(button-primary) { text-transform: uppercase; }
```

Properties: `--owl-color-bg`, `-fg`, `-muted`, `-border`, `-danger`, `-primary`, `-primary-fg`, `--owl-radius`, `--owl-font-family`. A color that you set holds for light and dark mode. Parts: `dialog`, `title`, `input`, `option`, `progress`, `button`, `button-primary`.

## Questionnaires

Questionnaires are surveys of several questions: text, single choice, multiple choice, 1–5 rating, and 0–10 NPS. The SDK shows and submits them; it does not define them. Create one first (CLI, dashboard, or the `create-questionnaire` MCP tool):

```bash
cat > /tmp/questionnaire.json << 'EOF'
{
  "version": 1,
  "questions": [
    {"id": "recommend", "type": "nps", "title": "How likely are you to recommend us?", "required": true},
    {"id": "goal", "type": "single_choice", "title": "What do you use it for?", "required": true,
     "options": [{"id": "work", "label": "Work"}, {"id": "personal", "label": "Personal"}]},
    {"id": "missing", "type": "text", "title": "What is missing?", "required": false, "multiline": true}
  ]
}
EOF

owlmetry questionnaires create --project-id <id> --slug nps --name "NPS survey" \
  --schema-file /tmp/questionnaire.json --format json
```

- The slug cannot change later.
- A `rating` question needs `"scale": 5`. The server accepts no other value.
- **Never use `constructor` or `__proto__` as a question ID.** The server accepts them, but the SDK refuses the whole questionnaire: `fetchQuestionnaire()` rejects with `server_error`, and the drop-in UI gives `unavailable`.
- **Visitors see the `description`** in the prompt before the first question. They also see each `title`, `subtitle`, `placeholder`, and option `label`. Never put internal notes there. `name` and `slug` are internal.

### Drop-in UI

```ts
import { autoPresentQuestionnaire, presentQuestionnaire } from "@owlmetry/browser/ui";

// Shows itself when all conditions hold, at most once in a session
const stop = autoPresentQuestionnaire("nps", {
  trigger: { launches: 3, daysSinceFirstLaunch: 7 },
  isEligible: () => !location.pathname.startsWith("/checkout"),
});

// From your own trigger, such as the end of an import
const outcome = await presentQuestionnaire("nps");
if (outcome.status === "submitted") console.log(outcome.receipt.id);
```

- Trigger conditions, all combined with AND: `launches` (sessions, not page loads), `foregrounds` (returns to the tab), `daysSinceFirstLaunch`, `hoursSinceFirstLaunch`. Without a trigger it shows at once. `{ manual: true }` never shows it.
- The trigger is checked at the call and each time the visitor comes back to the tab. Call `autoPresentQuestionnaire()` **after** `configure()`. It returns a function that stops it; return that function from a React effect.
- `autoPresentQuestionnaire()` first asks whether the visitor has time (`showsConsent: true`). `presentQuestionnaire()` starts with the first question.
- `outcome.status` is `submitted`, `cancelled`, `dismissed`, `ineligible` (with `reason`), or `unavailable`. The promise never rejects. A dialog that the page removes from the DOM gives `cancelled`, or the result of a submit that was already on its way.
- `force: true` shows it again after an answer or a dismissal. Use it for previews only.
- **Drafts**: each Next saves the answers on the server. A visitor who leaves goes on at the first open question next time, without code.
- Questionnaires need consent. With a banner, call `autoPresentQuestionnaire()` after the visitor accepted. When the visitor denies consent while a dialog is open, it stays open and Next goes on, but nothing is saved. Submit shows the consent message and sends nothing.
- **A logout or a switch to another user ends an open dialog**, also when it happens in another tab. The next action of the visitor shows an error page, nothing more is sent, and the outcome is `cancelled`. The next visitor cannot send the answers of the last one. The same happens after `Owl.shutdown()`, and after an `Owl.configure()` with another endpoint, key, or `bundleId`.
- When one of these happens while the questionnaire still loads, or the visitor denies consent, no dialog opens, and `presentQuestionnaire()` gives `unavailable`.

### Own UI

```ts
const { questionnaire, inProgress, ineligibleReason } = await Owl.fetchQuestionnaire("nps");
if (questionnaire) {
  render(questionnaire.schema.questions, inProgress?.answers ?? {});
} else {
  console.log(ineligibleReason); // "already_responded", "globally_dismissed" or "inactive"
}

// After each question: a draft. Always pass all answers so far
await Owl.saveQuestionnaireResponse("nps", { recommend: 9 }, { isComplete: false });

// At the end: submit
await Owl.saveQuestionnaireResponse("nps", { recommend: 9, goal: "work" }, { isComplete: true });

// "Don't ask again", for all questionnaires
await Owl.dismissQuestionnaires();
```

- Answers by type: text and single choice are a `string` (the option ID), multiple choice is a `string[]`, rating and NPS are a `number`. `null` removes an answer.
- A question that you leave out loses its saved answer, so pass all answers each time.
- These calls reject with an `OwlError`. Compare `error.code`, not `instanceof`. `consent_denied`: no consent yet, or the visitor denied it while `fetchQuestionnaire()` ran. `invalid_answers`: an answer does not fit. `not_found`: wrong slug. `server_error` with `status` 409: the visitor already submitted, or went on in another app of the project; do not try again.

**Several apps in one project**: a draft from the web moves to a mobile app when the visitor goes on there. From then on the website gets `already_responded`. A draft from a mobile app is never readable on the web.

## File Attachments (use sparingly)

Attach a file to an error event when the bug cannot be reproduced without its bytes:

```ts
try {
  await importFile(file);
} catch (error) {
  Owl.error(error, "The import failed", { size: file.size }, {
    attachments: [
      { data: file },
      { data: JSON.stringify(importState), name: "state.json", contentType: "application/json" },
    ],
  });
}
```

- `data` is a `File`, `Blob`, `ArrayBuffer`, `Uint8Array`, or string. At most **10 MiB** each. At most 20 files and 40 MiB wait for upload at one time. A file above a limit is skipped, and its event is still sent.
- Attachments need consent and a page on HTTPS or `localhost`. They are in memory only: a file that is not uploaded when the page closes is lost. An opt-out ends the uploads that still run, also after `Owl.shutdown()`.
- A failed upload never affects the event. Reasons appear in the console with `debug: true`.
- Storage is limited: 5 GB per project and 250 MB per user by default. Do not attach files to routine errors, and tell the user when an attachment holds a visitor's own file.

## Privacy and Consent

```ts
const choice = readBannerChoice(); // "granted", "denied" or undefined

Owl.configure({ endpoint, apiKey, bundleId: "app.example.com", consent: choice ?? "pending" });

onBannerChange((isAccepted) => Owl.setConsent(isAccepted ? "granted" : "denied"));
```

| State | What happens |
|---|---|
| `granted` | Everything works |
| `pending` | Nothing is stored or sent, except feedback without IDs. The last 200 events wait in memory and are sent after `"granted"`. A logout or another user drops them |
| `denied` | Nothing is recorded, and queued events are deleted. `setConsent("denied")` also deletes the IDs of this browser. Feedback still works, without IDs |

- **Pass the state of the banner on every `configure()`.** Browser storage is not a durable record of consent: Safari deletes it after seven days without a visit, and private windows start empty.
- An explicit `"denied"` wins over a stored decision. With the default `persistence`, a stored decision wins over `"pending"` and over `"granted"`. A consent call before `configure()` or after `shutdown()` wins over the option, also over `"denied"`.
- Call `setConsent()` when the banner changes. Do not call `configure()` again.
- A decision applies to all open tabs of the site, and to a page that the visitor opens again with the Back button. When another tab gives consent for another user, a tab that still waits drops its own events and user properties.
- After an opt-out and a new consent on the same page, the current automatic screen is recorded again, with `_nav_type: load`.
- `Owl.optOut()` and `Owl.optIn()` are short forms, for example for a switch in the privacy settings. `Owl.setConsent("denied", { clearIdentity: false })` keeps the IDs for a later return.
- **With `persistence: "memory"` the SDK stores no decision**, so `optOut()` and `setConsent()` last only until the next page load. The site must keep the choice itself, for example in the account settings or in its own cookie, and pass it on every `configure()`: `consent: savedChoice ?? "granted"`.
- **Consent calls also count after `Owl.shutdown()`.** The decision is stored for the next page load and the other tabs, and an opt-out ends the last sends and the file uploads. The next `Owl.configure()` on this page starts with the decision, also for another app, unless another tab stored a newer one. A grant does not start the SDK again and sends nothing.
- An opt-out deletes nothing on the server.
- `Owl.consent` is the current state. After `shutdown()` it is the decision that was given since then, else `"pending"`, also when the visitor decided before. It is right again after the next `configure()`.

Remind the user to name Owlmetry in the privacy policy of the site when the SDK is on.

## Security

Everyone who opens the site can read the client key, the `bundleId`, and the endpoint. Tell the user what follows from that:

- **The key is not a secret, and `bundleId` is a label, not an origin check.** A copy of the site can send data too. Do not hide the key behind a proxy to "protect" it. Never put an agent key (`owl_agent_...`) or an import key into browser code.
- **Anybody with the key can send events as any user ID and link an anonymous ID to any user ID.** For a user ID that they know, they can also set, overwrite, or delete the user properties that are not reserved, and dismiss all questionnaires for that user. This is so for every client SDK. Use user IDs that nobody can guess. Do not base billing or access decisions on this data.
- **For a user ID that somebody knows**, the key also reads that user's unfinished questionnaire draft of the same web app, and tells whether the user answered or dismissed a questionnaire. This is one more reason not to use email addresses.
- **A web key cannot** read team data or user properties, write reserved properties, delete attachments, start jobs, upload more than 10 MiB per file, or read or change a draft that another app saved.
- The server links at most 500 anonymous visitors to one user ID. A shared account that logs in on more browsers than that keeps its later pre-login events anonymous.
- **When somebody abuses the key**, the user creates a new client key, ships it, and deletes the old one. Consent decisions and identities survive the change.
- Path masking is a best effort. When paths hold secrets of another shape, use `screenName`, `ignoreUrls`, or `beforeSend`. Error messages and stacks lose only the parts of their URLs that [Log Events](#log-events) names. Other secrets in them are sent as they are, and so is the text of `operation.fail()`.

The SDK never stores the key, never sends cookies, never puts a user ID into a URL, and never reads request or response bodies of the site.

## What the SDK Tracks Automatically

Do not re-implement any of these:

| What | Details |
|---|---|
| `sdk:session_started` | A new session after 30 idle minutes, shared by all tabs. With `_launch_ms` |
| `sdk:app_foregrounded` / `sdk:app_backgrounded` | The tab becomes visible or hidden |
| `sdk:screen_appeared` / `sdk:screen_disappeared` | Page and route changes, with `_nav_type` and `_duration_ms` |
| Uncaught errors and unhandled rejections | Level `error`, with `_unhandled`. An unhandled rejection of a failed or cancelled `fetch` has the level `warn` and opens no issue. At most 30 per minute and 200 per page. Errors of browser extensions and `ResizeObserver` noise are dropped |
| `sdk:network_request` | `fetch` and XHR: status 400 and above or no answer (`warn`), slower than 3 s (`info`), cancelled (`debug`). `_http_error` tells why there is no answer, such as `TimeoutError` or `AbortError`. A failed synchronous XHR counts too. Fast successes only with `captureSuccess`. Never level `error`, so they open no issues |
| `sdk:feedback_submitted`, `sdk:questionnaire_submitted`, `sdk:questionnaire_dismissed` | Feedback and questionnaires |
| On every event | Browser, OS, locale, preferred language, `app_version`, `is_dev`, session, user, current screen; `_connection` when the browser tells. The server adds the country |

## Tests and Lifecycle

- **Browser tests**: the SDK stays off in browsers that a program controls (`navigator.webdriver`), such as Playwright and Selenium, so tests send nothing. Set `ignoreBots: false` and `isDev: true` only for tests that check events.
- **Unit tests** (jsdom, happy-dom): do not import the module that calls `configure()`. Without it, `Owl` calls send nothing.
- The SDK sends queued events when the page is hidden or closed, and keeps unsent ones for the next visit. You do not need `Owl.flush()` before a navigation.
- `await Owl.shutdown()` sends the rest and stops the SDK until the next `configure()`. Attachments are still uploaded after that. Later calls are dropped, except consent calls: an opt-out, here or in another tab, ends these last sends and uploads. See [Privacy and Consent](#privacy-and-consent).

## Troubleshooting

Set `debug: true` first and read the `[Owlmetry]` lines in the browser console.

| Symptom | Cause and fix |
|---|---|
| `configure() ignored: ...` | The text names the problem: invalid endpoint, wrong key prefix, missing `bundleId`, or an `http:` endpoint on an `https:` page. In most cases an environment variable is missing in the build |
| `Events are not sent any more: ...` (HTTP 401 / 403) | The key is wrong or deleted, or `bundleId` does not match the app. Compare both with `owlmetry apps view <id> --format json`. The SDK stops until the next page load |
| `The Content Security Policy of this page blocks all events` | Add the ingest host to `connect-src`. For attachments, also the API host |
| CORS error in the console | The endpoint is not an Owlmetry ingest host, the self-hosted server is too old, `BROWSER_SDK_CORS_ENABLED=false` is set there, or its proxy adds its own CORS headers |
| `net::ERR_BLOCKED_BY_CLIENT` | A content blocker of this visitor. The site keeps working; the data of this visitor is missing |
| Nothing happens and no error | An automated browser (`ignoreBots`), consent is `pending` or `denied` (check `Owl.consent`), or the code runs on the server |
| No events in the dashboard, but status 200 | Local data is development data. Switch the data mode |
| Preview deployments appear in production data | Set `isDev` for them |
| `Another version of the SDK is active on this page` | Two incompatible versions, often npm plus a script tag. Keep one |
| No errors from a script on another host | Browsers hide them. Add `crossorigin="anonymous"` to that `<script>` tag, and serve the file with CORS headers |
| A dialog does not open | `configure()` did not run yet, another SDK dialog is open, the user logged out, consent was denied, or the SDK was shut down while a questionnaire loaded, the questionnaire has a question ID that the SDK refuses, or the browser is older than Safari 15.4 / Firefox 98. `mountFeedback()` works there |
| Too many screens or none | The first `Owl.screen()` turns the automatic screens off. A hash router needs `trackHash: true` |
| HTTP 429 | The server limits the rate of web keys. The SDK waits and tries again. For a large self-hosted site, see `CLIENT_IP_HEADER` and `RATE_LIMIT_WEB_KEY_MULTIPLIER` in the self-hosting docs |

Browsers: all features in Chrome and Edge 103, Firefox 113, and Safari 16.4 or later. The core works from Chrome and Edge 80, Firefox 78, and Safari 14. In older browsers the SDK stays off.
