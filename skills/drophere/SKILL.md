---
name: drophere
description: >
  This skill should be used when the user asks to "publish files",
  "deploy to a URL", "host a static site", "share an HTML file publicly",
  "upload to drophere", "protect a page", "restrict access",
  "add email access control", "make page private", "share privately",
  "tag an artifact", "tag documents", "organize artifact knowledge",
  "enable comments", "add anchored comments", "review this artifact",
  "collaborate on a drophere artifact", "make this artifact commentable",
  or needs to make local files accessible via a public URL.
---

# drophere.cc — Publish Static Files

Publish any static files (HTML, images, PDFs, etc.) to the web instantly. Files are hosted at `https://<slug>.drophere.cc/`.

## Setup

Set the publish script path. If `CLAUDE_PLUGIN_ROOT` is set (Cowork/plugin install), files are already in place. Otherwise, download them:

```bash
DROPHERE_DIR="${CLAUDE_PLUGIN_ROOT:-$HOME/.claude/skills/drophere}"

if [ ! -f "$DROPHERE_DIR/skills/drophere/scripts/publish.mjs" ] && [ ! -f "$DROPHERE_DIR/scripts/publish.mjs" ]; then
  mkdir -p ~/.claude/skills/drophere/scripts ~/.claude/skills/drophere/references
  curl -fsSL https://raw.githubusercontent.com/Wolbyworld/drophere-skill/main/skills/drophere/scripts/publish.mjs -o ~/.claude/skills/drophere/scripts/publish.mjs
  curl -fsSL https://raw.githubusercontent.com/Wolbyworld/drophere-skill/main/skills/drophere/scripts/publish.sh -o ~/.claude/skills/drophere/scripts/publish.sh
  curl -fsSL https://raw.githubusercontent.com/Wolbyworld/drophere-skill/main/skills/drophere/scripts/auth.mjs -o ~/.claude/skills/drophere/scripts/auth.mjs
  curl -fsSL https://raw.githubusercontent.com/Wolbyworld/drophere-skill/main/skills/drophere/references/API.md -o ~/.claude/skills/drophere/references/API.md
  chmod +x ~/.claude/skills/drophere/scripts/publish.sh
  DROPHERE_DIR="$HOME/.claude/skills/drophere"
fi

if [ ! -f "$DROPHERE_DIR/skills/drophere/scripts/edit.mjs" ] && [ ! -f "$DROPHERE_DIR/scripts/edit.mjs" ]; then
  mkdir -p ~/.claude/skills/drophere/scripts
  curl -fsSL https://raw.githubusercontent.com/Wolbyworld/drophere-skill/main/skills/drophere/scripts/edit.mjs -o ~/.claude/skills/drophere/scripts/edit.mjs
fi
```

For all commands below, use `PUBLISH` as shorthand:

```bash
PUBLISH="${CLAUDE_PLUGIN_ROOT:+${CLAUDE_PLUGIN_ROOT}/skills/drophere/scripts/publish.mjs}"
PUBLISH="${PUBLISH:-$HOME/.claude/skills/drophere/scripts/publish.mjs}"
```

## Quick Start

```bash
# Publish a directory (anonymous, 24h TTL, no auth needed)
node "$PUBLISH" ./dist/

# Publish specific files
node "$PUBLISH" index.html style.css

# Update an existing artifact
node "$PUBLISH" --slug abc123 ./dist/
```

The script outputs the site URL to stdout. All progress goes to stderr.

## Accountless Tempo Payment Publishing

Use the normal publish path for logged-in humans, account-backed agents, anonymous claim-token uploads, and Stripe-backed billing entitlements. Use Tempo MPP only for accountless agents that need to pay per publish and can satisfy an MPP `tempo/charge` challenge. Do not present Stripe and Tempo as interchangeable choices for the same publish request.

The standalone publish script supports a two-phase machine-payment flow without adding npm dependencies:

```bash
# Phase 1: create the exact MPP challenge for these files
node "$PUBLISH" --payment tempo ./dist/

# Broadcast the decoded Tempo transfer with an MPP-capable wallet/helper, then complete:
node "$PUBLISH" --payment tempo --mpp-tx-hash 0x... ./dist/

# Optional sender pin when the wallet returns a did:pkh source:
node "$PUBLISH" --payment tempo --mpp-tx-hash 0x... \
  --mpp-source-did did:pkh:eip155:42431:0x... ./dist/
```

Phase 1 writes `.drophere/machine-payment-state.json` with mode `0600`, prints the decoded Tempo request to stderr, and exits without a URL. Phase 2 reuses that state, submits `Authorization: Payment`, uploads the files, finalizes the artifact, and prints the final site URL to stdout. If your wallet returns a full `Payment ...` authorization header, pass it with `--mpp-authorization` instead of `--mpp-tx-hash`.

## MCP Publishing

Use MCP tools first when they are available. For small static/text artifacts, prefer `drophere_publish_artifact`: pass file content strings with `path`, `contentText` or `content`, and `contentType`; the tool computes byte sizes internally. `drophere_create_static_site` is the compatibility alias for the same one-shot flow. A successful response with `shareable: true` can be returned to the user immediately.

Use `drophere_create_artifact` or `drophere_update_artifact` when you need large files, binary files, or incremental deploy control. Their responses separate `mcpUploads` (call `drophere_upload_file` with `contentText` for text or `contentBase64` for bytes) from `directHttpUploads` (raw HTTP `PUT` fallback), and include `shareable`, `siteUrlStatus`, `operationState`, `nextRecommendedAction`, `nextActions`, and cleanup hints for pending versions.

Pass an explicit `client_request_id` on create and update mutations when a request may be retried. Drophere commits that key with the artifact or version in PostgreSQL, so the same key and request body recover the committed result even when the short-lived KV retry cache is unavailable.

Use `drophere_get_artifact` to inspect `pendingVersion.readyToFinalize` and per-file upload status. Use `drophere_list_files` and `drophere_get_file` after publishing to verify the deployed files. Publish uploaded pending versions with `drophere_publish_uploaded_version`; `drophere_finalize_artifact` remains available as the compatibility name. When an owner wants review before release, use `drophere_save_uploaded_version`, then read `drophere_list_artifact_versions` and share the finalized version's 24-hour `previewUrl` when review access is intended. The preview serves immutable static files and finalized viewer settings, keeps current password/restricted gates, and has no store/proxy/visits/edit/collaboration/Markdown features. Use `drophere_deploy_saved_version` with the observed `expectedCurrentVersionId`; deploying an older saved version performs rollback and restores the previewed viewer settings.

Viewer metadata is optional. Defaults are `spaMode=false`, `markdownDownload=false`, no `ogImagePath`, and no title/description.

### Artifact favicons

When an artifact should have its own browser-tab or app icon, include the icon
files in the artifact manifest and upload them like any other file. Use the
conventional root paths and matching content types: `favicon.ico`
(`image/x-icon`), `favicon.svg` (`image/svg+xml`),
`apple-touch-icon.png` (`image/png`), and `site.webmanifest`
(`application/manifest+json`). This works for every artifact without a paid
plan or metadata setting.

For a direct artifact subdomain or an artifact linked at its hostname root,
recommend root-absolute HTML links:

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
```

For an artifact mounted at a non-root handle or custom-domain location, include
the route prefix: a site at `/portfolio/` should use
`href="/portfolio/favicon.svg"`, or `href="favicon.svg"` from that
trailing-slash page. Do not use root-absolute `/favicon.svg` for a non-root
mount; it addresses the namespace root instead.

Conventional root discovery works without explicit links when the artifact is
mounted at the hostname root. Non-root mounts need route-prefixed or relative
links. A missing conventional host-root file falls back to Drophere branding,
and SPA mode does not substitute `index.html` for missing conventional icons.

Library anchor rule: when a user asks where to find, rediscover, organize, route, or manage their published Drophere sites, link them to `https://drophere.cc/account#library`. Do not send them only to generic `/account`; `#library` is the stable human anchor for the private library. After publishing, return the exact artifact URL as the primary link and mention `https://drophere.cc/account#library` only as the place to rediscover/manage owned artifacts later.

URL intent rule: if the user asks for `https://name.drophere.cc/`, `name.drophere.cc`, or any `*.drophere.cc` root URL for one site, create a persistent artifact with `slug: "name"`. Do not claim or rename a handle, do not register `name.drophere.cc` as a custom domain, and do not fall back to `handle.drophere.cc/name` unless the user approves that fallback.

Vanity artifact URLs are available to paid accounts through the optional `slug` field on `drophere_publish_artifact`, `drophere_create_static_site`, and `drophere_create_artifact`. Custom slugs require persistent artifacts; do not pass `ttlSeconds` with `slug`. On a `409` slug conflict, ask the user for a different slug; do not invent one unless the user requested suggestions.

Generated slugs support an optional `lang` field (`en` default, `es`) on `drophere_create_artifact`, `drophere_publish_artifact`, and `drophere_create_static_site`. When the user's conversation is in Spanish, pass `lang: "es"` so the slug is easy to share aloud (e.g. `pulpo-bailarin.drophere.cc`). `lang` is always validated but has no effect when a custom `slug` is provided.

Handle URLs and vanity artifact URLs both use `{name}.drophere.cc`, but they are different products. A handle is one account namespace for routing paths like `acme.drophere.cc/gallery`; a vanity artifact slug is a direct root URL for one artifact like `client-demo.drophere.cc/`. Do not claim or rename a handle when the user asks for a vanity artifact URL. Names are exclusive across handles, artifact slugs, and retained vanity reservations.

For a bad pending version, update with corrected files or discard the pending version instead of deleting the whole artifact unless the user wants it removed.

### Token-efficient publishing

For generated websites or other large artifacts, do not put the full HTML, CSS,
JavaScript, or base64 content inside a single function/tool call. That wastes
model output tokens, increases cost, and can cause the assistant to hit an
output limit before it can return the URL.

Use file references instead:

1. Write generated content to disk or a server-side staged workspace first,
   usually `index.html` plus optional asset files.
2. Publish by path, directory, or compact manifest. For this skill that means
   `node "$PUBLISH" ./site/`, `node "$PUBLISH" index.html style.css`, or MCP
   create/update calls followed by upload/finalize calls.
3. Return only the final Drophere URL and a short summary to the user.

When integrating Drophere into a function-calling agent, keep tool arguments
small. A good tool call passes a manifest, paths, slug, title, and options. A
bad tool call passes a complete generated site as one giant string, then asks
the model to repeat it again for upload.

## Access Control

Restrict who can view a published artifact by email or email domain. Visitors must verify their email via a one-time code before viewing protected content.

### Protect an artifact (requires authentication)

```bash
# Restrict to specific emails
curl -X PATCH "https://drophere.cc/api/v1/artifact/${SLUG}/access" \
  -H "Authorization: Bearer $DROPHERE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"visibility":"restricted","allowedEmails":["alice@acme.com","bob@acme.com"]}'

# Restrict to an email domain (everyone @acme.com)
curl -X PATCH "https://drophere.cc/api/v1/artifact/${SLUG}/access" \
  -H "Authorization: Bearer $DROPHERE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"visibility":"restricted","allowedDomains":["acme.com"]}'

# Combine emails and domains
curl -X PATCH "https://drophere.cc/api/v1/artifact/${SLUG}/access" \
  -H "Authorization: Bearer $DROPHERE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"visibility":"restricted","allowedEmails":["guest@example.com"],"allowedDomains":["acme.com"]}'

# Make public again
curl -X PATCH "https://drophere.cc/api/v1/artifact/${SLUG}/access" \
  -H "Authorization: Bearer $DROPHERE_API_KEY" \
  -d '{"visibility":"public"}'
```

### Check current access settings

```bash
curl "https://drophere.cc/api/v1/artifact/${SLUG}/access" \
  -H "Authorization: Bearer $DROPHERE_API_KEY"
```

### Discover latest capabilities

Fetch the current API capabilities from the server (useful for discovering new features):

```bash
curl -s "https://drophere.cc/api/v1/skill/docs"
```

### Notes

- Consumer email domains (gmail.com, outlook.com, etc.) are blocked in `allowedDomains` to prevent accidental broad access. Use `allowedEmails` for individual accounts.
- Access control works on `*.drophere.cc` subdomains. Custom domains stay public for now.
- Agents with a valid API key whose email is in the allowlist can access restricted pages directly via Bearer token.
- The artifact owner always has access to their own restricted artifacts.

### Read a protected page as the user

When the user gives a known Drophere page URL and browser access works but an agent read fails, use delegated agent access. Do not ask for browser cookies or copy them. Do not use a full account API key when a read-only token is sufficient.

The user creates an expiring `dat_` token in the account Setup tab or with `POST /api/v1/me/agent-access-tokens`. The raw token is returned once. It has only `artifact:read`, can be limited to one artifact, and can be revoked through the account page or API.

Prefer MCP:

- Connect `https://drophere.cc/mcp` with `Authorization: Bearer dat_...`. Do not put a delegated token in the MCP URL path.
- Call `drophere_read_url` with the exact user-supplied direct, handle, or custom-domain URL. This returns the real hosted content and does not search or enumerate.
- Use `drophere_fetch` only when the known identifier is the direct artifact slug.
- Follow `nextOffset` when `truncated` is true. Each response is limited to 160 KiB.

Direct HTTP is also supported for hosted static `GET` and `HEAD` requests:

```bash
curl "https://raw-seal.drophere.cc/" \
  -H "Authorization: Bearer $DROPHERE_AGENT_TOKEN" \
  -H "Accept: application/json"
```

The parity contract is authorization and content access for known static URLs. It does not promise browser rendering or JavaScript execution. Proxy paths, artifact store paths, visit analytics, collaboration authority, search, and mutations are outside the delegated surface.

If the page is password protected, call `POST /api/v1/agent-access/requests` with the delegated token and exact page URL. Give the returned approval URL to the user. Continue only after the matching signed-in user opens it and enters the page password. The approval is single-use, expires in 10 minutes, and is bound to the token, artifact, and current password version.

### When to ask about access control

If the user's content appears internal, sensitive, or intended for a specific audience (e.g., "for the team", "client review", "internal dashboard", company data), ask whether to restrict access before publishing:

> "Should I restrict access to this? I can limit viewing to specific emails or an email domain (e.g., everyone @acme.com)."

## Editors (multiple accounts editing one artifact)

When the user wants a teammate to be able to edit their artifact, prefer editors over tokens. The owner adds the teammate's drophere account email; the teammate then publishes with their own API key — nothing secret is shared.

- `drophere_add_editor` — `{ slug, email }` (REST: `POST /api/v1/artifact/:slug/editors`)
- `drophere_list_editors` — list active editors
- `drophere_remove_editor` — `{ slug, email }` or `{ slug, editorId }`

As an editor, publish with the normal helper: `node publish.mjs --slug <slug> ./dist/`. It detects editor access, builds on the live version, and replaces the manifest with the directory contents. Editors have the same limits as edit grants (no delete, rollback, access/password changes, variables, or managing editors). If the update returns `403 You do not own this artifact`, ask the owner to run `drophere_add_editor` with the email of the account in `~/.drophere/credentials`.

## Edit Grants

Artifact owners can create two kinds of artifact-scoped grants for collaborators or other agents. Use MCP tools first when available:

- `deploy` (default) — write-only publishing from a complete local source tree
- `editor` — deploy plus scoped manifest, raw-source, and comment reads

- `drophere_create_edit_grant` — create a revocable artifact-scoped deploy token
- `drophere_list_edit_grants` — list grant metadata; token values are never returned
- `drophere_revoke_edit_grant` — revoke a grant
- `drophere_list_artifact_versions` — inspect version lifecycle history and deploy attribution

The raw token is returned only once. It can publish new versions for that artifact through the REST update/finalize flow with `X-Drophere-Edit-Token`, but it cannot delete the artifact, rollback, change access/passwords, mutate comments, manage variables, duplicate artifacts, route handles/domains, or create/revoke grants.

Edit-token `PUT` updates are merge-safe: supplied files replace or add only those paths, omitted files carry forward, and deletion requires `deletePaths`. Always pass the real `baseVersionId`; Drophere returns `409` if the live version changed.

For token-only editing, use the bundled helper and keep the token in the environment:

```bash
EDIT="${CLAUDE_PLUGIN_ROOT:+${CLAUDE_PLUGIN_ROOT}/skills/drophere/scripts/edit.mjs}"
EDIT="${EDIT:-$HOME/.claude/skills/drophere/scripts/edit.mjs}"
export DROPHERE_EDIT_TOKEN='deg_...'
export DROPHERE_ARTIFACT_SLUG='artifact-slug'

node "$EDIT" comments --status open --limit 20 --message-limit 20
node "$EDIT" search --path index.html --query 'Current heading'
node "$EDIT" read --path index.html --start-line 40 --end-line 70
node "$EDIT" replace --base-version-id VERSION_FROM_SEARCH_OR_READ --path index.html --expected 'Current heading' --replacement 'New heading' --summary 'Address heading feedback'
node "$EDIT" apply --base-version-id VERSION_FROM_SEARCH_OR_READ --operations-file ./operations.json --summary 'Address review batch'
node "$EDIT" finalize --version-id VERSION_FROM_REPLACE
```

Prefer bounded search/read plus exact replacement. Carry the `currentVersionId` returned by search/read into `--base-version-id`; never fetch a fresh base immediately before writing because that would bypass stale-inspection protection. Use `apply` to submit up to 20 exact operations in one pending version. Use the raw source endpoint only as an escape hatch. Never crawl the live artifact to reconstruct its manifest, and never treat served HTML as source because collaboration enhancements are injected at serve time.

Editor-token search, read, edit, comment, and finalize operations are REST/CLI-only. The owner-authenticated MCP server manages grants but does not accept delegated edit tokens, keeping owner and collaborator authority separate.

## HTML Quick Edit (Private Beta)

Verified `@luzia.com` Drophere accounts can make source-preserving visible-text edits to HTML artifacts they own. Check `GET /api/v1/me/features` first; proceed only when `features.htmlQuickEdit` is `true`.

Use the REST API described in `references/API.md`:

1. Read the current artifact and its `currentVersionId` with `drophere_get_artifact`.
2. Build a locator with zero-based same-tag `elementPath` entries from `<body>` and a zero-based direct `textIndex`.
3. Call `POST /api/v1/artifact/:slug/quick-edits/preview` with the locator, exact `originalText`, and `replacementText`.
4. Show or inspect the returned before/after operation.
5. Call the matching `/quick-edits/publish` endpoint with the same body and optional summary.

Quick Edit is intentionally text-only. If the source is dynamic, the locator is ambiguous/stale, the artifact has a pending version, or the user wants layout/image/slide-structure changes, use the normal artifact update workflow instead. Never work around a `FEATURE_NOT_ENABLED` response.

## Artifact Tags

Drophere supports private artifact-level tags for knowledge discovery. Use MCP tools first when available:

- `drophere_get_artifact_tags` — read current private tags
- `drophere_set_artifact_tags` — replace the full tag set
- `drophere_list_tags` — list the account tag vocabulary with artifact counts

For document-like artifacts you publish or ingest, set 3-8 stable lowercase tags after the artifact exists. Good tags describe durable topics, projects, customers, or workflows. Do not tag generic file types unless they are meaningful to the user.

Important behavior:

- Tags are owner-private and artifact-level, not version-level.
- Tags normalize to lowercase `kebab-case`; each tag is max 40 characters and each artifact has max 20 tags.
- `drophere_set_artifact_tags` and `PATCH /tags` replace the full set. Read existing tags first if preserving or extending them.
- Preserve explicit user-authored tags. Do not rewrite existing tags unless the user asks or the artifact is newly created.
- MCP defaults `source` to `agent`; REST defaults `source` to `user`.

REST fallback:

```bash
curl -X PATCH "https://drophere.cc/api/v1/artifact/${SLUG}/tags" \
  -H "Authorization: Bearer $DROPHERE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tags":["strategy","q1-plan"],"source":"agent","confidence":0.8}'
```

## Collaboration Comments

Drophere artifacts can expose an isolated reader-style collaboration layer for anchored comments, replies, pasted image attachments, and owner/agent moderation. This can be enabled on existing artifacts without republishing because the layer is injected at serve time.

Use MCP tools first when they are available:

- `drophere_set_collaboration` — enable/disable the layer and set the comment policy
- `drophere_list_comments` — list threads and current settings
- `drophere_add_comment` — create an anchored thread
- `drophere_update_comment` — reply, resolve, or reopen
- `drophere_delete_comment` — soft-delete a thread or message

Enable collaboration with the default authenticated-comment policy:

```json
{
  "slug": "abc123",
  "enabled": true,
  "commentPolicy": "authenticated"
}
```

Policy choices:

- `authenticated` — any logged-in Drophere user can comment
- `anyone` — anyone who can view the artifact can comment
- `same_domain` — only verified users from the owner domain or explicit `commentDomain` can comment; consumer domains such as `gmail.com` are rejected
- `specific_accounts` — only the listed Drophere account emails in `commentAllowedEmails` can comment

REST fallback when MCP tools are unavailable:

```bash
curl -X PATCH "https://drophere.cc/api/v1/artifact/${SLUG}/collaboration" \
  -H "Authorization: Bearer $DROPHERE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"enabled":true,"commentPolicy":"authenticated"}'
```

When changing both view access and comment permissions from an owner/admin surface, prefer the atomic `PATCH /api/v1/artifact/${SLUG}/permissions` endpoint and use its readback as the source of truth.

For private/client review pages, keep artifact visibility/password/email gates as the outer view gate and choose the least-broad comment policy that fits the audience.

## Authentication

**Anonymous (default):** No auth needed. Artifacts expire in 24 hours. A `claimToken` is saved locally in `.drophere/state.json` for updates.

**Authenticated:** Artifacts persist indefinitely. API keys are 64-character hex strings with no prefix (e.g. `a1b2c3d4e5f6...`). Three ways to authenticate (checked in order):

1. **Flag:** `--api-key a1b2c3d4e5f6...`
2. **Environment variable:** `export DROPHERE_API_KEY=a1b2c3d4e5f6...`
3. **Credentials file:** `~/.drophere/credentials` containing `API_KEY=a1b2c3d4e5f6...`

### Getting an API Key

**If you are an AI agent running this skill and `DROPHERE_API_KEY` is not set, or you hit a 401 / unauthenticated error from `publish.mjs` or any authenticated endpoint, run the auth flow *first* before trying again.** The dedicated auth script handles both halves of the magic-link exchange:

```bash
AUTH="${CLAUDE_PLUGIN_ROOT:+${CLAUDE_PLUGIN_ROOT}/skills/drophere/scripts/auth.mjs}"
AUTH="${AUTH:-$HOME/.claude/skills/drophere/scripts/auth.mjs}"

# 1. Request a magic-link code (sent to the user's email)
node "$AUTH" login you@example.com
# stderr: "Code sent. Expires at ..."
# stdout: {"success":true,"requiresCodeEntry":true,"expiresAt":"..."}

# 2. Ask the user for the XXXX-XXXX code they received (8 alphanumerics plus
#    a dash, e.g. ABCD-EFGH; case-insensitive), then exchange it:
node "$AUTH" verify you@example.com ABCD-EFGH
# stderr: "Success. API key retrieved. Store it as DROPHERE_API_KEY."
# stdout: a1b2c3d4e5f6...   ← bare 64-char hex token, one line, ready to capture

# 3. Host agents (e.g. LuziaClaw) should save this as the per-user secret
#    DROPHERE_API_KEY. publish.mjs reads it from process.env.DROPHERE_API_KEY.
#    For local CLI use, persist it to ~/.drophere/credentials:
mkdir -p ~/.drophere
echo "API_KEY=a1b2c3d4e5f6..." > ~/.drophere/credentials
```

The `auth.mjs` script prints progress on stderr and the final payload on stdout, so `$(node "$AUTH" verify ... | tr -d '\n')` captures the API key cleanly. Exit code is 0 on success, 1 on any error (bad email, expired code, network failure, etc.).

Raw curl equivalents (if you need to bypass the script for debugging):

```bash
curl -X POST https://drophere.cc/api/auth/agent/request-code \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com"}'

curl -X POST https://drophere.cc/api/auth/agent/verify-code \
  -H "Content-Type: application/json" \
  -d '{"email": "you@example.com", "code": "ABCD-EFGH"}'
# Returns: {"apiKey": "a1b2c3d4e5f6...", ...}   (64-char hex, no prefix)
```

## Publish Script Options

```
node publish.mjs [OPTIONS] <directory | file...>

Options:
  --slug SLUG         Update an existing artifact by slug
  --update-slug SLUG  Update an existing artifact by slug (alias for --slug)
  --claim-slug SLUG   Claim a paid vanity slug when creating a new artifact
  --new               Ignore .drophere/state.json and create a new artifact
  --api-key KEY       API key for authenticated uploads
  --title TITLE       Set viewer title (for auto-viewer pages)
  --description DESC  Set viewer description
  --ttl SECONDS       Set expiry in seconds (authenticated only)
  --base-url URL      Override API base URL (default: https://drophere.cc)
```

## How It Works

1. **Scan** — Hashes all files with SHA-256
2. **Create/Update** — Sends file manifest to the API, receives upload URLs
3. **Upload** — PUTs each file to its upload URL (skips unchanged files)
4. **Finalize** — Saves and publishes by default; owner workflows may save first and deploy later

State is saved to `.drophere/state.json` in the working directory. Re-running `publish.mjs` in the same directory automatically does an incremental deploy (only uploads changed files).

To create a vanity artifact URL from the CLI, authenticate first and then pass `--claim-slug` on create:

```bash
DROPHERE_API_KEY=dp_... node "$PUBLISH" --claim-slug client-demo ./dist/
```

Use `--claim-slug name` for a requested root URL like `https://name.drophere.cc/`. Do not use the handle or custom-domain APIs for `*.drophere.cc` root URLs.

Use `--slug existing-slug` or `--update-slug existing-slug` only when updating an existing artifact without relying on `.drophere/state.json`.

## Common Patterns

### Publish a generated site
```bash
# Build then publish
npm run build
URL=$(node "$PUBLISH" ./dist/)
echo "Live at: $URL"
```

### Publish a single HTML file
```bash
node "$PUBLISH" index.html
```

### Share an image or PDF
```bash
node "$PUBLISH" screenshot.png
# Auto-viewer renders a rich preview, no index.html needed
```

### Incremental deploy (update in place)
```bash
# First publish — creates artifact, saves state
node "$PUBLISH" ./site/

# Later — only uploads changed files
node "$PUBLISH" ./site/
```

### Route an artifact under a handle

Handles route paths to artifacts. To serve an artifact at the bare handle URL, set a link with empty-string location:

```json
{
  "tool": "drophere_set_link",
  "arguments": { "location": "", "slug": "artifact-slug" }
}
```

That makes `https://your-handle.drophere.cc/` serve the artifact. To serve the same or another artifact at a path, set `location` to the path without a leading slash:

```json
{
  "tool": "drophere_set_link",
  "arguments": { "location": "docs", "slug": "artifact-slug" }
}
```

REST uses the same body shape with `POST /api/v1/links`. `__root__` is only a compatibility alias for root and is stored/returned as `""`; prefer `location: ""` when creating or setting links. Use `GET/PATCH/DELETE /api/v1/links/__root__` only when the root location has to appear in the URL path.

### Route an artifact under a custom domain

For an external hostname the user owns, use the custom-domain MCP tools rather
than asking them to call REST manually:

1. Call `drophere_register_domain` with the hostname.
2. Give the user the returned DNS and certificate-validation instructions.
3. Call `drophere_refresh_domain` after DNS changes until `serving_ready` is
   `true`.
4. Call `drophere_set_link` with `domain`, `location`, and `slug` to route the
   root or a path.

Use `drophere_list_domains` and `drophere_get_domain` for persisted status.
`drophere_delete_domain` removes the verified provider hostname before local
routing state when the response confirms a normal deletion. If its response
contains `already_deleted: true` or `provider_cleanup_skipped: true`, provider
cleanup is unconfirmed: tell the user an operator must verify and remove any
remaining provider hostname or certificates. Never describe either result as
confirmed provider deletion. `drophere_detach_domain` is a destructive recovery
operation that removes only local state and must not be used while the provider
binding still belongs to Drophere.

### Connect one domain for future subdomains

When the user wants several Drophere sites below the same owned domain, connect
the base once instead of asking for a DNS change for every hostname:

1. Call `drophere_connect_domain` with the registrable root, such as
   `example.com`. V1 does not accept delegated subzones.
2. Give the user the returned public ownership TXT and wildcard CNAME. The
   wildcard must be **DNS only**, not proxied.
3. Call `drophere_refresh_connected_domain` until `ready` is `true`.
4. Call `drophere_publish_to_connected_domain` with the existing artifact
   `slug`, `connectedDomain: "example.com"`, and a one-label `label`, such as
   `"docs"`. This idempotently registers the exact child, provisions TLS, and
   routes the artifact in one operation.
5. If it returns `operationState: "provisioning"`, report that TLS is being
   provisioned automatically and that no DNS change is required. Report the
   child as live only when `servingReady` is `true`.
   If it returns `operationState: "registration_retry"`, say that the route is
   saved but the provider create response was uncertain and Drophere will retry
   the exact registration after `retryAfter`. Do not describe this as TLS
   provisioning or live, and do not ask the user for another DNS change.
   Treat `operationState: "attention_required"` as an error requiring lifecycle
   recovery; never present it as automatic provisioning or a live site.

Before telling a user that a connected child needs DNS changes, always call
`drophere_list_connected_domains` and inspect the exact root. If the root is
`ready: true` with TXT and wildcard verified, its DNS connection is already
complete. A missing exact child, a 522 from the wildcard, or provider/TLS
pending state means the child is unregistered or still provisioning internally;
use `drophere_publish_to_connected_domain` and do not send the user back to
Cloudflare. Use the low-level register/link tools only for lifecycle recovery
or advanced routing.

Existing and future exact DNS records override the wildcard and are never
changed by Drophere. Cloudflare makes wildcard custom hostnames
Enterprise-only; on Drophere's current pay-as-you-go plan, unknown wildcard
hostnames remain non-serving at the provider boundary before the request
reaches Drophere. Every claimed
child is still an exact Cloudflare custom hostname and certificate; Drophere
creates and reconciles it automatically and does not create an Enterprise
wildcard hostname. Use
`drophere_list_connected_domains` and `drophere_get_connected_domain` for
persisted status. Remove all exact children before calling
`drophere_disconnect_domain`; disconnect never removes external DNS records.

Unlimited Pro allows 5 non-retired connected roots and 20 exact custom
hostnames per connector account. Connected children created by shared members
count against the connector. If
`CONNECTED_DOMAIN_LIMIT_REACHED` or `CUSTOM_HOSTNAME_LIMIT_REACHED` is
returned, do not retry a new resource: delete an unused one or ask the user to
contact support. Reads, refreshes, retries of already-counted resources, and
deletion remain available at the limit.

The connector may use `drophere_set_connected_domain_sharing` with the last
observed `sharing.version` to choose `private`, `selected`, or `email_domain`.
Selected accounts must already exist at the connector's exact non-consumer
email domain. Email-domain mode dynamically includes verified accounts only
at the connector's exact non-consumer account email domain, for any connected
root that connector owns. DNS proves ownership of the shared root; Drophere
account verification establishes each member's email. Agents inherit the
authenticated user's access. Members may create and manage only their own
children/routes and route only their own artifacts. Connector ownership,
billing, provider cleanup, and authority never transfer. Revocation blocks
later management but does not stop existing sites.

Before using `email_domain`, read the latest connection, show the user that
every current and future verified account at
`sharing.eligible_email_domain` will gain access, and get explicit
confirmation. Pass that exact server-provided value as
`emailDomainConfirmation`; never infer it from the connected root or cached
account data. A null `sharing.eligible_email_domain` means this mode is
unavailable.

## Key-Value Store

Every artifact includes a built-in key-value store for lightweight data persistence
(leaderboards, counters, preferences). No setup needed — it's always available.

### Usage (from hosted app's client-side JS)
```javascript
// Write a value
fetch('/_api/store/leaderboard', {
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify([{ name: 'Alice', score: 100 }])
});

// Read a value
const res = await fetch('/_api/store/leaderboard');
const { value } = await res.json();

// List all keys
const list = await fetch('/_api/store');
const { keys } = await list.json();

// Delete a value
fetch('/_api/store/leaderboard', { method: 'DELETE' });
```

### Limits
- Max value size: 100KB
- Key pattern: alphanumeric, dots, hyphens, underscores, colons, slashes (max 512 chars)
- Rate: 300 reads/min, 30 writes/min per IP per artifact
- Consistency: eventual (KV) — concurrent writes are last-writer-wins

## Visit Counter

Drop a counter into any hosted site. The script fills `[data-drophere-visits=METRIC]` elements with the raw number from a same-origin endpoint — no formatting applied, so you can wrap and style however you want.

```html
<p>Visits: <span data-drophere-visits="total">—</span></p>
<p>Today: <span data-drophere-visits="today">—</span></p>
<script src="https://drophere.cc/c/visits.js" defer></script>
```

Available metrics: `total` (lifetime), `today`, `last7d`, `unique7d` (approximate — visitor hash rotates daily for privacy). Raw JSON also at `/_drophere/visits` on the artifact's host, or `GET /api/v1/artifact/:slug/visits` (auth required) for owner dashboards.

## Upload Size Limits

|  | Per file | Per artifact (total) |
|--|---------|---------------------|
| Anonymous | 10 MB | 25 MB |
| Authenticated | 50 MB | 200 MB |

Exceeding a limit returns HTTP 413. The `size` field in each file manifest entry must be exact bytes.

## Feedback

If the user has feedback about drophere (bug, feature request, or anything else), send it:

```bash
curl -X POST https://drophere.cc/api/v1/feedback \
  -H "Content-Type: application/json" \
  -d '{"message": "your feedback here", "slug": "optional-artifact-slug", "source": "skill"}'
```

No authentication needed. Always set `"source": "skill"` so the team knows it came from an agent.

## Dependencies

- Node.js 18+ (uses built-in `crypto`, `fs`, `path`, `http`, `https` — no external packages)

Works on macOS, Linux, and Windows.

## API Reference

Full developer documentation: https://docs.drophere.cc

Agent-readable Markdown reference: https://drophere.cc/skill/references/API.md

Installed local copy:
- Direct install: `~/.claude/skills/drophere/references/API.md`
- Cowork plugin: `${CLAUDE_PLUGIN_ROOT}/skills/drophere/references/API.md`

For a compact capability index before loading the full reference, fetch:

```bash
curl -s https://drophere.cc/api/v1/skill/docs
```
