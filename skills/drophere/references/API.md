# drophere.cc API Reference

Base URL: `https://drophere.cc`

All requests should include `Content-Type: application/json` for JSON bodies.
Authenticated endpoints require `Authorization: Bearer <api_key>`.

---

## Agent Integration Guidance

Drophere is file-oriented. Function-calling agents should not send a complete
generated website as one giant JSON string argument. That spends output tokens
twice: once to generate the file, then again to serialize it into a tool call.
It also makes cutoff failures more likely before the agent can return the URL.

Prefer this flow:

1. Write generated content to local or server-side staged files.
2. Send Drophere a compact manifest: path, byte size, content type, and hash.
3. Upload bytes through the returned presigned URLs.
4. Finalize and return only the live URL.

Hosted agent runtimes should expose staging tools, then a final publish tool
that reads those staged files server-side. Tool calls should pass paths, slugs,
version IDs, and URLs rather than full file bodies whenever possible.

---

## Authentication

### Google Browser Sign-in

When enabled, **Sign in with Google** on the canonical `/account` page is an
alternative to email-code login. Google and email resolve to the same account;
existing user IDs, API keys, files, billing records, and access grants remain in
place. Agents continue to use the supported API-key or delegated-token paths.
Google sign-in does not authorize an agent grant or bypass a file password.

`GET /api/auth/providers` returns public availability and client configuration:

```json
{ "google": { "enabled": true, "clientId": "<web-client-id>.apps.googleusercontent.com", "redirectEnabled": false } }
```

Use the official Google Identity Services button on the canonical platform
origin. The credential callback posts to the same origin. The server validates
the token signature, issuer, audience, presenter, expiry, and attempt nonce.
Provider tokens are not accepted as Drophere Bearer credentials.

When `redirectEnabled` is true, protected pages use a branded Google link that
opens `/auth/google` on the trusted platform origin in the same tab. This page
starts Google automatically; there is no second sign-in button to click. The
existing `/account` Google button keeps its GIS popup flow. No Google script or
credential exchange runs on a user-uploaded artifact origin.

The direct path uses an authorization code with PKCE, nonce, a signed host-only
binding cookie, and single-use server state. It requires a server-only client
secret and an exact registered callback URI. The callback never sets an account
session itself: completion resumes on the trusted page under the existing
cross-tab mutation lock and the original sign-in intent. It returns to the
server-validated file URL, or requires the same bound mailbox proof as GIS.

| Method and route | Request | Result |
|---|---|---|
| `POST /api/auth/google/redirect/start` | Browser-purpose `attemptId`, `codeVerifier` from a challenge | Fixed Google authorization URL and HttpOnly redirect-binding cookie |
| `GET /api/auth/google/redirect/callback` | Google `code` and `state`, bound cookies | Single-use server exchange, then redirect to trusted completion UI; no API key or account cookie |
| `POST /api/auth/google/redirect/resume` | Original `attemptId`, bound cookies | Browser login result, or HTTP 202 with bound `email`, `attemptId`, and `codeVerifier` for mailbox proof |

The redirect POST routes require the exact platform origin and JSON. Callback
query parameters are redacted from application logs; responses use `no-store`
and `no-referrer`. Provider errors are not reflected to the browser. Disabling
either Google login or redirect login stops pending redirects. No refresh token
or access to Gmail/Drive is requested or stored.

| Method and route | Request | Result |
|---|---|---|
| `POST /api/auth/federated/challenge` | `provider: "google"`, `purpose: "account"` or `"browser"`, SHA-256 `codeChallenge`, optional `returnContext` | `attemptId`, `nonce`, `expiresIn: 600`, validated `returnTo` |
| `POST /api/auth/google/complete` | `attemptId`, `codeVerifier`, `idToken` | Completed login, or HTTP 202 with `emailVerificationRequired`, `attemptId`, and `email` |
| `POST /api/auth/federated/request-email` | `attemptId`, `codeVerifier` | Send a code to the email fixed by the verified attempt |
| `POST /api/auth/federated/verify-email` | `attemptId`, `codeVerifier`, `code` | Consume the bound email proof and complete login |
| `POST /api/auth/federated/cancel` | `attemptId`, `codeVerifier` | Invalidate that pending attempt |

These POST routes require JSON and the exact canonical origin, a host-only
browser binding cookie, and the attempt verifier where applicable. Attempts
expire after ten minutes and can complete once. The client serializes cookie
mutations across tabs and rejects stale callbacks. Cancelling a fetch alone is
not sufficient to cancel server-side login.

Completion returns `success`, `email`, `isNewUser`, and `returnTo`, and sets
both browser session cookies. Only an `account`-purpose attempt returns
the account's existing `apiKey`, for the current account dashboard. A
`browser`-purpose attempt never returns an API key. The purpose cannot change
after challenge creation. Never place provider tokens or account keys in
return URLs, messages to another frame, or logs.

For a first Google login, verified Gmail and Workspace identities can match the
existing normalized email account. Other Google email addresses require a
separate mailbox code bound to the verified subject, attempt, and email. An
ordinary email-login code cannot link a Google identity. Later logins resolve
the stable Google subject first; an email change does not move the identity to
another Drophere account.

Supported `returnContext` values are `{kind:"account",tab?,upgrade?}`,
`{kind:"artifact",url}`, and `{kind:"agent-approval",challenge,csrf}`. The server
validates account options, resolves active artifact routes, and checks that an
approval reference is live. Custom-domain entries return to the corresponding
platform artifact URL because platform cookies do not cover unrelated domains.
Agent approval still requires its explicit approval and page-password checks.
Login links carry context in the URL fragment; the credential exchange uses
JSON POST bodies.

The email fallback on this browser-purpose page uses
`POST /api/auth/browser/request-code` with `{email,returnContext}` and
`POST /api/auth/browser/verify-code` with `{email,code,returnContext}`. Both calls require JSON and the exact platform Origin. Verification requires the HttpOnly attempt cookie from the requesting browser. The server validates any supplied return context before consuming the code. Successful verification returns
`{success:true,email,returnTo}` and both browser sessions, never an API key.
Existing callers may omit `returnContext`; their return destination is `/account`.

Malformed requests return 400/415, invalid identity returns 401, an untrusted
origin returns 403, expired/conflicting attempts return 409, rate limits return
429, and provider/service unavailability returns 503. Disabling Google also
blocks pending proof completion. Email-code login remains available.

### Request Code

Send a magic-link verification code to an email address.

```
POST /api/auth/agent/request-code
```

**Body:**
```json
{ "email": "user@example.com" }
```

**Response (200):**
```json
{
  "success": true,
  "requiresCodeEntry": true,
  "expiresAt": "2026-03-11T12:15:00.000Z"
}
```

Codes expire after 15 minutes. Login allows one code per recipient per 60 seconds. Visitor codes allow one per site and up to three sites per recipient per minute. Both share a five-code hourly limit per recipient. The service accepts ten requests per client IP per ten minutes and 1,000 per hour overall. A denied request returns 429 with Retry-After. An unavailable limiter returns 503.

### Verify Code

Exchange an agent code for a persistent API key. This endpoint sets no browser cookies.

```
POST /api/auth/agent/verify-code
```

**Body:**
```json
{ "email": "user@example.com", "code": "ABCD-EFGH" }
```

**Response (200):**
```json
{
  "success": true,
  "email": "user@example.com",
  "apiKey": "dp_abc123...",
  "isNewUser": false
}
```

Auth codes use the `XXXX-XXXX` format: eight uppercase letters/digits split by a hyphen. Verification accepts the hyphenated form shown in the email; agents should pass it through exactly as the user provides it.

The `apiKey` is permanent — store it securely and use it as a Bearer token for all authenticated endpoints.

**Errors:**
| Status | Error |
|--------|-------|
| 400 | Invalid email address |
| 401 | Invalid or expired code |

### Refresh Browser Session

The `/account` page uses the current Bearer login to refresh both browser
sessions. Open the dashboard if an older session can view a private page
but cannot use its editor.

```
POST /api/auth/browser/session
```

**Auth:** Required

**Headers:** `Origin` must exactly match `https://drophere.cc`.

**Response (200):**
```json
{ "success": true }
```

The response sets two `Secure`, `HttpOnly` cookies. `__Host-dh_account`
authenticates platform requests on `drophere.cc` only. `dh_account` lets the
server render permitted sites and previews under `.drophere.cc`. It cannot
authenticate platform API calls. Older domain cookies remain valid for viewing
until expiry. Logout clears both cookies. New sessions expire after 30 days
or when the API key is rotated.

**Errors:**
| Status | Error |
|--------|-------|
| 401 | Missing or invalid API key |
| 403 | Invalid origin |

### Rotate API Key

If your key leaks, atomically swap it.

```
POST /api/v1/me/api-key/rotate
```

**Auth:** Required

**Response (200):**
```json
{
  "apiKey": "<new 64-hex>",
  "message": "API key rotated. All clients using the old key will start returning 401..."
}
```

The old key starts returning `401` immediately on every authenticated REST endpoint and on the MCP surfaces. A confirmation email is sent best-effort. Rate-limited to 5/hour/user. **Not exposed via MCP** — agents can't rotate their own credentials.

Recovery from attacker-initiated rotation: re-run the magic-link flow to get whatever key is currently in the DB, then rotate again. The magic-link channel is gated on email control.

---

## Delegated Agent Read Access

Delegated agent tokens give an agent the same read decision as the named user for a known Drophere URL. They do not copy browser cookies and do not give the agent the account API key. Each token has the exact `artifact:read` scope, a mandatory expiry, optional one-artifact scope, and immediate revocation.

The parity contract covers `GET` and `HEAD` for hosted static files at direct artifact URLs, handle URLs, and active custom-domain URLs. It does not include JavaScript execution, browser rendering, enumeration, publishing, editing, visit analytics, the artifact store, proxy routes, collaboration authority, or other mutations.

### Create a token

```
POST /api/v1/me/agent-access-tokens
```

**Auth:** Account Bearer token or signed-in account browser session. Cookie-authenticated mutations require the exact platform `Origin`.

```json
{
  "name": "Research agent",
  "ttlSeconds": 2592000,
  "artifactSlug": "raw-seal"
}
```

`artifactSlug` is optional. `ttlSeconds` must be from 3,600 to 7,776,000 seconds. The default is 30 days.
Account token creation is limited to 20 requests per hour per user.

**Response (201):**

```json
{
  "token": "dat_...",
  "grant": {
    "id": "uuid",
    "name": "Research agent",
    "scopes": ["artifact:read"],
    "artifactSlug": "raw-seal",
    "expiresAt": "2026-10-01T00:00:00.000Z",
    "revokedAt": null,
    "lastUsedAt": null
  },
  "warning": "Store this token now. Drophere will not return it again."
}
```

Only the SHA-256 token hash is stored. The raw token is returned once.

### List and revoke tokens

```
GET    /api/v1/me/agent-access-tokens?limit=100&cursor=<opaque>
DELETE /api/v1/me/agent-access-tokens/:id
```

Both routes require account authentication. The list contains only active account-issued grants. `limit` must be from 1 to 100 and defaults to 100. Results use `created_at DESC, id DESC`; pass the opaque `pagination.nextCursor` into the next request until it is `null`. The response includes `pagination.limit`, `returned`, `hasMore`, and `nextCursor`. The account page follows all pages before rendering the active-grant list. Revocation takes effect on the next request.

### Read a hosted URL directly

```bash
curl "https://raw-seal.drophere.cc/" \
  -H "Authorization: Bearer $DROPHERE_AGENT_TOKEN" \
  -H "Accept: application/json"
```

Successful static reads return the real file bytes. Protected responses use `Cache-Control: private, no-store`, have no `ETag` or `Set-Cookie`, and vary on `Authorization`. Missing or invalid tokens return `401`; an authenticated identity outside the current allowlist returns `403`. The live artifact policy is checked on every request.

`HEAD` returns the same static status and headers without a body. A delegated token used with another method returns `405` before any store, proxy, or password handler runs. Agent reads are limited to 120 requests per minute per token. MCP reads are also capped at 160 KiB per response and use byte cursors for larger files.

### Password approval

Password-protected artifacts require a user-approved proof bound to the token, artifact slug, and current password version.

```
POST /api/v1/agent-access/requests
Authorization: Bearer dat_...
```

```json
{ "url": "https://raw-seal.drophere.cc/" }
```

The response returns a single-use, 10-minute `approvalUrl`. The user opens that platform URL in a signed-in browser and enters the page password. Drophere verifies that the account email matches the delegated identity. Password verification is limited to 10 attempts per minute for one approval. The proof expires after at most 30 days, never outlives the token, and stops working when the password version changes or the token is revoked.

For a programmatic account client, `POST /api/v1/agent-access/approve` accepts `challenge`, `csrf`, and `password`. The browser form posts the same values to `POST /agent-access/approve` with exact-origin and account-session checks.

### Visitor token exchange

An allowed visitor can exchange the existing artifact-bound email code for a token that is limited to that artifact:

```
POST /api/v1/visitor/agent-access-token
```

```json
{
  "email": "visitor@example.com",
  "code": "ABCD-EFGH",
  "slug": "raw-seal",
  "name": "Visitor agent",
  "ttlSeconds": 2592000
}
```

The code remains single-use and must be valid for the same artifact. Before code verification, the exchange is limited to 10 attempts per minute for one artifact and normalized email plus 30 attempts per minute for one artifact and client IP. A missing or failed rate limiter returns `503`; a denied attempt returns `429`. Both cases stop before code verification or token creation.

The true artifact owner can list and individually revoke visitor-issued grants:

```
GET    /api/v1/artifact/:slug/visitor-agent-access-tokens
DELETE /api/v1/artifact/:slug/visitor-agent-access-tokens/:id
```

These routes require account authentication on the platform host. Cookie-authenticated deletion requires the exact platform `Origin`. An allowlisted visitor or other non-owner receives `404`. Responses contain grant metadata only and use `Cache-Control: private, no-store`; raw tokens and token hashes are never returned. Revocation atomically matches the grant ID, artifact slug, visitor source, and current artifact owner.

### MCP connection

Use a delegated token only as a Bearer header on `https://drophere.cc/mcp`. The path-token form does not accept delegated tokens.

The delegated MCP server exposes exactly two tools:

- `drophere_read_url`: reads a known direct, handle, or active custom-domain URL. It resolves the URL in Drophere, then fetches the canonical direct artifact host. It never forwards the token to the supplied custom hostname.
- `drophere_fetch`: compatibility fetch for one known artifact slug. It returns the actual entrypoint text, not metadata only.

Pass `maxBytes` from 1 to 163,840. Start with `offset: 0` and use the returned
`nextOffset` until it is null. A text read may need up to four bytes for one
UTF-8 character. File reads use the stored bytes without injected controls.
A continuation requires a valid byte range. An invalid offset or unavailable
range returns `416`. Inconsistent storage or range responses return `502`.

Each account shares 9,830,400 bytes per minute across its direct and delegated
MCP URL reads. Visitor tokens share a budget by verified email. Each request
reserves the requested window in advance, with a four-byte minimum. Markdown
conversion reserves 2,000,000 bytes. A tool error reports `429 READ_RATE_LIMITED`
with a retry interval or `503 READ_BUDGET_UNAVAILABLE` if metering fails.

The account-authenticated MCP server also exposes `drophere_read_url`, plus the normal owner tools. It uses the account identity for the live allowlist decision.

---

## Billing

### Plans

Return the public paywall plan definitions and upgrade copy.

```
GET /api/v1/billing/plans
```

**Auth:** Not required

**Response (200):**
```json
{
  "plans": [
    {
      "id": "unlimited",
      "name": "Unlimited",
      "description": "Higher-volume publishing for persistent artifacts.",
      "features": ["Unlimited persistent artifacts", "Custom artifact slugs"],
      "price": "$4.99/month"
    },
    {
      "id": "secure",
      "name": "Unlimited Pro",
      "description": "Volume publishing with collaboration and protected access controls.",
      "features": ["Unlimited persistent artifacts", "Custom artifact slugs", "Access controls", "Collaboration", "Service variables", "Custom domains", "20 custom hostnames", "5 connected root domains"],
      "limits": {
        "customHostnames": 20,
        "connectedRootAuthorities": 5
      },
      "price": "$9.99/month"
    }
  ]
}
```

### Status

Return the authenticated account's plan, quota usage, feature flags, and upgrade options.

```
GET /api/v1/billing/status
```

**Auth:** Required

**Response (200):**
```json
{
  "plan": "free_token",
  "subscriptionStatus": null,
  "usage": {
    "persistentArtifacts": 3,
    "persistentArtifactLimit": 10,
    "customHostnames": 0,
    "customHostnameLimit": 0,
    "connectedRootAuthorities": 0,
    "connectedRootAuthorityLimit": 0
  },
  "features": {
    "apiAndMcp": true,
    "temporaryArtifacts": true,
    "persistentArtifacts": true,
    "unlimitedArtifacts": false,
    "secureAccessControls": false,
    "collaboration": false,
    "serviceVariables": false,
    "customArtifactSlugs": false,
    "customDomains": false
  },
  "upgradeOptions": [
    {
      "plan": "unlimited",
      "price": "$4.99/month",
      "checkoutEndpoint": "/api/v1/billing/checkout",
      "accountUrl": "https://drophere.cc/account?upgrade=unlimited",
      "unlocks": ["Unlimited persistent artifacts", "Custom artifact slugs"]
    }
  ]
}
```

### Checkout

Create a Stripe Checkout Session for a paid plan. Agents should only call this after explicit user confirmation.

```
POST /api/v1/billing/checkout
```

**Auth:** Required

**Body:**
```json
{ "plan": "secure" }
```

`plan` must be `unlimited` or `secure`.

**Response (200):**
```json
{
  "url": "https://checkout.stripe.com/...",
  "id": "cs_test_..."
}
```

### Portal

Create a Stripe billing portal session for the authenticated account.

```
POST /api/v1/billing/portal
```

**Auth:** Required

**Response (200):**
```json
{
  "url": "https://billing.stripe.com/..."
}
```

### Paywall Errors

Paid-feature gates return HTTP 402 with a structured error. Agents should present `agentMessage`, ask the human whether to upgrade, then call checkout only if the human confirms.

```json
{
  "error": "PAYWALL",
  "code": "PLAN_REQUIRED",
  "message": "The collaboration feature requires the Unlimited Pro plan.",
  "agentMessage": "The collaboration feature requires the Unlimited Pro plan. Upgrade to Unlimited Pro ($9.99/month) at https://drophere.cc/account?upgrade=secure.",
  "billing": {
    "plan": "free_token",
    "usage": {
      "persistentArtifacts": 10,
      "persistentArtifactLimit": 10
    }
  },
  "upgrade": {
    "plan": "secure",
    "price": "$9.99/month",
    "checkoutEndpoint": "/api/v1/billing/checkout"
  },
  "retry": { "action": "collaboration" }
}
```

Free Token includes API and MCP access, unlimited 24-hour artifacts, and 10 persistent artifacts. Unlimited unlocks unlimited persistent artifacts. Unlimited Pro unlocks access control, password protection, collaboration, service variables, and custom domains, with up to 20 exact custom hostnames and 5 connected root authorities per account. Every exact `domains` row counts until it is deleted, including pending or failed rows and children created by people using a shared connection. A connected root counts until it is retired.

---

## Machine Payments

Machine payments are an accountless paid publish path for agents. Use the regular `/api/v1/artifact` endpoints for authenticated accounts, anonymous claim-token uploads, and Stripe subscription features. Use the machine endpoints only when the client can satisfy an MPP `tempo/charge` challenge.

Choose the path by principal, not by payment brand: logged-in humans and account-backed agents use the normal artifact APIs and Stripe-backed billing entitlements; accountless agents that need to pay per publish use the machine APIs and Tempo MPP. A client should not show both as interchangeable checkout choices for the same publish request.

Drophere v1 advertises Tempo push mode only: the client broadcasts the TIP-20 transfer, then retries with `Authorization: Payment ...` containing a transaction hash. Drophere verifies the transaction receipt, creates a machine-owned artifact, and returns a machine token for upload finalization.

### Create Machine Artifact

```
POST /api/v1/machine/artifact
```

**Auth:** No Bearer token. Requires `Idempotency-Key`. Use a high-entropy idempotency key and treat it as sensitive until `machineToken` is stored; paid retries are authorized by the tuple of idempotency key, exact request body, and verified Tempo transaction hash. Drophere rejects machine idempotency keys unless they are 32-200 URL-safe characters (`A-Z`, `a-z`, `0-9`, `.`, `_`, `~`, `-`).

Missing payment returns **402** with:

| Header | Notes |
|--------|-------|
| `WWW-Authenticate: Payment ...` | MPP `tempo/charge` challenge. The request advertises `methodDetails.supportedModes: ["push"]`. |
| `Cache-Control: no-store` | Payment challenges must not be cached. |

The JSON body includes agent recovery hints:

```json
{
  "error": "Payment required",
  "code": "PAYMENT_REQUIRED",
  "agentMessage": "Parse the WWW-Authenticate Payment challenge, broadcast the requested Tempo push transfer, then retry the same request with Authorization: Payment.",
  "nextAction": "tempo_push_payment_then_retry",
  "docsUrl": "https://docs.drophere.cc/#machine-payments"
}
```

Paid retries must send `Authorization: Payment ...` with a Tempo hash credential. The credential is a base64url-encoded JSON object. Reuse the challenge fields returned in `WWW-Authenticate`; keep the `request` field in the encoded form from that header.

```json
{
  "challenge": {
    "id": "...",
    "realm": "drophere.cc",
    "method": "tempo",
    "intent": "charge",
    "request": "<base64url challenge request>",
    "description": "Drophere paid machine artifact publish",
    "expires": "2026-06-23T00:00:00.000Z"
  },
  "payload": { "type": "hash", "hash": "0x..." },
  "source": "did:pkh:eip155:4217:0x..."
}
```

Rate limits return **429** with `code: "RATE_LIMITED"` and `Retry-After`. Challenge requests are limited separately from paid verification retries.

**Body:**
```json
{
  "files": [
    { "path": "index.html", "size": 1024, "contentType": "text/html" }
  ],
  "viewer": { "title": "Paid Site" },
  "source": "agent"
}
```

**Paid response (201):**
```json
{
  "slug": "paid-demo",
  "versionId": "550e8400-e29b-41d4-a716-446655440000",
  "siteUrl": "https://paid-demo.drophere.cc/",
  "uploadUrlExpiresIn": 600,
  "machineUploadExpiresAt": "2026-06-23T00:00:00.000Z",
  "machineToken": "<secret capability token>",
  "uploads": [
    {
      "path": "index.html",
      "method": "PUT",
      "url": "https://drophere.cc/api/v1/upload/paid-demo/550e8400-.../index.html",
      "headers": { "Content-Type": "text/html" }
    }
  ]
}
```

The paid create response includes `Payment-Receipt` and `Cache-Control: private, no-store`. Store `machineToken`; it is required for machine finalize, refresh, and delete. Upload URLs use the same 10-minute proxy window as regular artifacts. If an upload URL expires before `machineUploadExpiresAt`, call the machine refresh endpoint to get fresh URLs for missing files. `expiresAt` is returned after finalize, when the active artifact TTL starts.

### Finalize Machine Artifact

```
POST /api/v1/machine/artifact/:slug/finalize
```

**Auth:** `X-Drophere-Machine-Token`

**Body:**
```json
{ "versionId": "550e8400-e29b-41d4-a716-446655440000" }
```

Validates every uploaded object against the manifest, promotes the pending version, sets the paid artifact expiry, and returns `siteUrl`. Generic account and claim-token finalize endpoints reject machine-owned artifacts.

### Refresh Machine Uploads

```
POST /api/v1/machine/artifact/:slug/uploads/refresh
```

**Auth:** `X-Drophere-Machine-Token`

Returns fresh upload URLs for missing pending files while the paid machine upload window is still valid.

### Delete Machine Artifact

```
DELETE /api/v1/machine/artifact/:slug
```

**Auth:** `X-Drophere-Machine-Token`

Marks the machine-owned artifact deleted and atomically queues durable KV/R2 cleanup. Returns:

```json
{ "ok": true, "slug": "paid-demo", "storageCleanup": "pending" }
```

`storageCleanup: "pending"` means the one-minute cleanup worker will continue retrying until both stores are clear.

---

## Artifacts

### Create Artifact

Start a new artifact upload. Anonymous uploads (no auth) get a 24-hour TTL and a `claimToken`.

```
POST /api/v1/artifact
```

**Auth:** Optional (Bearer token)

**Body:**
```json
{
  "files": [
    { "path": "index.html", "size": 1024, "contentType": "text/html", "hash": "sha256:abc..." },
    { "path": "style.css", "size": 512, "contentType": "text/css", "hash": "sha256:def..." }
  ],
  "ttlSeconds": 3600,
  "viewer": {
    "title": "My Site",
    "description": "A demo page"
  },
  "slug": "client-demo",
  "source": "cli"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `files` | `FileManifestEntry[]` | Yes | Non-empty array. Paths must not contain `..` |
| `files[].path` | `string` | Yes | Relative file path |
| `files[].size` | `number` | Yes | File size in bytes (>= 0) |
| `files[].contentType` | `string` | Yes | MIME type |
| `files[].hash` | `string` | No | SHA-256 hash for incremental deploys |
| `ttlSeconds` | `number` | No | Use integer seconds from 1 through 31,536,000. Invalid values return 400 (INVALID_TTL). For authenticated REST and MCP publishes, omitting the TTL or exceeding 86,400 seconds uses persistent quota. Anonymous publishes always expire after 24 hours. New expiring artifacts enter cleanup seven days after expiry. |
| `slug` | `string` | No | Paid vanity artifact URL slug. Authenticated persistent artifacts only. Lowercase letters, numbers, and hyphens, 2-63 chars; no leading/trailing hyphen. |
| `lang` | `string` | No | Language for generated slug words: `en` (default) or `es`. Always validated (invalid values return `400 INVALID_LANG`) but has no effect when `slug` is provided |
| `viewer` | `ViewerMetadata` | No | Optional `title`, `description`, `ogImagePath`, `spaMode`, `markdownDownload` |
| `source` | `string` | No | Client/source label, max 100 chars. Also accepted via `x-drophere-client` header. |

All `viewer` fields are optional. Defaults: `title`/`description` omitted, `ogImagePath` absent or empty, `spaMode=false`, and `markdownDownload=false`.

**URL intent rule:** when a user asks for `https://name.drophere.cc/` or any `*.drophere.cc` root URL for one site, create the artifact with `slug: "name"`. Do not claim or rename a handle, do not register `name.drophere.cc` as a custom domain, and do not fall back to `handle.drophere.cc/name` unless the user approves that fallback.

**Vanity artifact URLs:** Paid Unlimited and Unlimited Pro accounts may pass `slug` at creation time to publish at `https://{slug}.drophere.cc/`. Custom slugs require authenticated persistent artifacts; do not combine `slug` with `ttlSeconds`. Slugs must be lowercase DNS labels: `a-z`, `0-9`, hyphen, 2-63 chars, no leading/trailing hyphen. Reserved platform names such as `admin`, `api`, `www`, `docs`, `app`, `login`, `status`, and `support` are blocked. On `409` with `code: "CUSTOM_SLUG_UNAVAILABLE"`, ask the user for a different slug; do not invent one unless the user requested suggestions.

**Generated slugs:** are two words, e.g. `pure-haze` (`lang: "en"`) or `pulpo-bailarin` (`lang: "es"`). After a generated candidate collides, the next retry samples a fresh word pair and adds a numeric suffix (`pulpo-bailarin-7`), growing it by one digit per retry.

**Response (201):**
```json
{
  "slug": "bold-canvas",
  "versionId": "550e8400-e29b-41d4-a716-446655440000",
  "siteUrl": "https://bold-canvas.drophere.cc/",
  "uploads": [
    {
      "path": "index.html",
      "method": "PUT",
      "url": "https://drophere.cc/api/v1/upload/bold-canvas/550e8400-.../index.html",
      "headers": { "Content-Type": "text/html" }
    }
  ],
  "limits": { "maxFileSize": 104857600, "maxArtifactSize": 262144000 },
  "claimToken": "ct_xyz789..."
}
```

- `uploads` — upload URLs (10-min window). Upload each file with `PUT`.
- `claimToken` — only returned for anonymous uploads. Store it to update/finalize later.

REST create/update responses use `uploads` for direct HTTP `PUT`s. MCP create/update tools instead return `mcpUploads`, `directHttpUploads`, and `nextStep`; MCP clients should follow `mcpUploads` and reserve `directHttpUploads` for clients that can upload raw bytes themselves.

**Create errors:**
| Status | Code | Meaning |
|--------|------|---------|
| 400 | `CUSTOM_SLUG_INVALID` | `slug` is not a valid lowercase DNS label or is reserved |
| 400 | `CUSTOM_SLUG_REQUIRES_PERSISTENT_ARTIFACT` | `slug` was combined with `ttlSeconds`; vanity slugs are persistent only |
| 400 | `INVALID_LANG` | `lang` was not one of the supported values (`en`, `es`) |
| 402 | `ACCOUNT_REQUIRED` | A signed-in account is required before claiming a vanity artifact slug |
| 402 | `PLAN_REQUIRED` | The signed-in account does not have `custom_artifact_slugs` |
| 409 | `CUSTOM_SLUG_UNAVAILABLE` | The slug is already used by an artifact, retained reservation, or handle |

**Request body limits**

| Request | Maximum body |
| --- | ---: |
| Create or update artifact JSON, including paid machine creation | 4 MiB |
| Finalize an artifact, including a paid machine artifact, or refresh an anonymous upload | 64 KiB |
| Email code sign-in, visitor token exchange, password verification or feedback | 64 KiB |
| Google and federated sign-in | 20,000 bytes |
| Slack or Stripe webhook | 1 MiB |
| Pasted comment image | 8 MiB |

Drophere checks the declared length and counts bytes while reading. An
oversized body returns `413`. The JSON and webhook routes include `maxBytes`.
These limits are separate from the file bytes sent to the upload URL.

**Upload size limits:**

|  | Per file | Per artifact (total) |
|--|---------|---------------------|
| Anonymous | 100 MB | 250 MB |
| Authenticated | 1 GB | 5 GB |

Exceeding a limit returns **413** with `error`, `details`, and `limits` fields. The `size` field in each file entry must be the exact byte count — the upload proxy validates Content-Length against the declared size.

Limits are also returned in the response body so clients can pre-validate:
```json
{ "limits": { "maxFileSize": 104857600, "maxArtifactSize": 262144000 } }
```

**Rate limits:**
- Authenticated: 60 creates per hour
- Anonymous: 5 creates per hour (per IP)

### Upload File

Upload each file to the corresponding URL returned from create, update, or refresh.

```
PUT /api/v1/upload/:slug/:versionId/:filePath
```

**Auth:** Capability URL. No Bearer token required; the `slug` + `versionId` +
path identify an upload slot only while that exact version remains the
artifact's `pendingVersionId`. Historical `abandoned` versions cannot receive
uploads even if their original 10-minute window has not expired.

Headers:

| Header | Required | Notes |
|--------|----------|-------|
| `Content-Type` | Recommended | Should match the manifest entry's content type |
| `Content-Length` | Required | Must exactly match the manifest entry's declared size |

**Response (200):**
```json
{ "ok": true, "path": "index.html" }
```

The upload window is 10 minutes. If it expires before all files are uploaded, call `POST /api/v1/artifact/:slug/uploads/refresh`.

Each version file is first-write-wins. A retry never replaces stored bytes: it succeeds only when the existing object's size and content type still match the manifest. A conflicting retry returns **409**; discard the pending version and create a new one.

**Errors:**
| Status | Error |
|--------|-------|
| 400 | Invalid version ID or empty body |
| 403 | Upload window expired |
| 404 | Version not found, already finalized, no longer pending, or file not in manifest |
| 409 | File already exists with conflicting manifest metadata |
| 411 | Missing Content-Length |
| 413 | Content-Length does not match declared file size |
| 502 | Upload to storage failed |

### Update Artifact (Incremental Deploy)

Update an existing artifact. Files with matching hashes are skipped (no re-upload needed).

```
PUT /api/v1/artifact/:slug
```

**Auth:** Optional (owner or [editor](#artifact-editors) Bearer token OR `claimToken` in body for anonymous OR edit grant token via `X-Drophere-Edit-Token`)

**Body:**
```json
{
  "files": [
    { "path": "index.html", "size": 2048, "contentType": "text/html", "hash": "sha256:new..." },
    { "path": "style.css", "size": 512, "contentType": "text/css", "hash": "sha256:def..." }
  ],
  "deletePaths": [],
  "manifestMode": "merge",
  "claimToken": "ct_xyz789...",
  "baseVersionId": "current-version-id-for-edit-grants",
  "summary": "Short deploy summary"
}
```

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "versionId": "660e8400-...",
  "siteUrl": "https://bold-canvas.drophere.cc/",
  "uploads": [
    {
      "path": "index.html",
      "method": "PUT",
      "url": "https://drophere.cc/api/v1/upload/bold-canvas/660e8400-.../index.html",
      "headers": { "Content-Type": "text/html" }
    }
  ],
  "skipped": [
    { "path": "style.css", "hash": "sha256:def..." }
  ],
  "limits": { "maxFileSize": 1073741824, "maxArtifactSize": 5368709120 }
}
```

- Only files in `uploads` need to be uploaded. Files in `skipped` matched by hash and will be copied server-side during finalize.
- Edit-token updates default to `manifestMode: "merge"`: supplied paths are changed or added, omitted paths carry forward, and deletion requires `deletePaths`. `manifestMode: "replace"` explicitly treats `files` as the complete manifest. Edit grants and [editors](#artifact-editors) must send `baseVersionId`; Drophere rejects stale updates with `409`. When it is omitted the response is `400` with `code: "BASE_VERSION_REQUIRED"` and the artifact's `currentVersionId`.
- If a pending version was created with a bad manifest or bad files, prefer another update with the corrected manifest, or discard the pending version when appropriate. Use full artifact deletion only when you intend to remove the live artifact and all versions.

**Errors:**
| Status | Error |
|--------|-------|
| 400 | `BASE_VERSION_REQUIRED` — edit grant or editor omitted `baseVersionId` (response includes `currentVersionId`) |
| 403 | Invalid or missing claim token / You do not own this artifact |
| 404 | Artifact not found |
| 409 | Base version changed; recreate update from current version |
| 410 | Artifact has expired |
| 413 | File or total artifact size exceeds limit |

### Finalize or Save an Artifact Version

Mark an upload complete and immutable. Copies skipped files server-side.
Existing clients remain compatible: omitting `activate` saves the version and
makes it live. Authenticated owners and edit grants may pass `activate: false`
to save without changing the live site.

```
POST /api/v1/artifact/:slug/finalize
```

**Auth:** Optional (owner or [editor](#artifact-editors) Bearer token OR `claimToken` in body OR edit grant token via `X-Drophere-Edit-Token`)

**Body:**
```json
{
  "versionId": "550e8400-e29b-41d4-a716-446655440000",
  "claimToken": "ct_xyz789...",
  "activate": false
}
```

`activate` defaults to `true`. Anonymous claim-token uploads must use the
publish-now default because deploying a previously saved version is an
owner-only operation.

Edit grants cannot finalize an effective `.drophere/proxy.json` whose headers
reference owner service variables such as `${API_KEY}`. The request fails with
**403** `PROXY_VARIABLES_FORBIDDEN`. Owner finalization and proxy manifests with
static headers remain supported.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "versionId": "550e8400-...",
  "siteUrl": "https://bold-canvas.drophere.cc/",
  "state": "saved",
  "isCurrent": false,
  "savedAt": "2026-07-24T12:03:00.000Z",
  "currentVersionId": "previous-live-version-id"
}
```

**Errors:**
| Status | Error |
|--------|-------|
| 400 | versionId is required / activate must be a boolean |
| 401 | Authentication required |
| 403 | Invalid or missing claim token / You do not own this artifact / `PROXY_VARIABLES_FORBIDDEN` for edit-grant proxy variable use |
| 404 | Artifact not found / Version not found |
| 409 | versionId does not match pending version / base version changed |

### Artifact Edit Grants

Owner-managed scoped tokens for collaborative publishing. `deploy` grants are write-only credentials for callers that already have a complete local source tree. `editor` grants add manifest, raw-source, and comment reads so a token-only collaborator can make bounded changes safely. Neither kind can delete the artifact, restore/rollback versions, change visibility/passwords, mutate comments, manage variables, reference owner service variables from proxy manifests, route handles/domains, duplicate artifacts, or create/revoke grants.

The raw token is returned only once on creation. Drophere stores only a token hash.

#### Create Edit Grant

```
POST /api/v1/artifact/:slug/edit-grants
```

**Auth:** Required (artifact owner Bearer token)

**Body:**
```json
{
  "name": "builder agent",
  "kind": "editor",
  "ttlSeconds": 86400
}
```

`kind` defaults to `deploy`. `editor` produces the scopes `deploy`, `manifest:read`, `source:read`, and `comments:read`. `expiresAt` may be sent instead of `ttlSeconds`.

**Response (201):**
```json
{
  "grant": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "slug": "bold-canvas",
    "name": "builder agent",
    "email": null,
    "kind": "editor",
    "scopes": ["deploy", "manifest:read", "source:read", "comments:read"],
    "expiresAt": "2026-06-29T12:00:00.000Z",
    "revokedAt": null,
    "lastUsedAt": null,
    "createdAt": "2026-06-28T12:00:00.000Z",
    "updatedAt": "2026-06-28T12:00:00.000Z"
  },
  "token": "deg_secret_returned_once",
  "tokenReturnedOnce": true
}
```

#### List Edit Grants

```
GET /api/v1/artifact/:slug/edit-grants?includeRevoked=false
```

**Auth:** Required (artifact owner Bearer token)

Returns grant metadata without token values. Account-bound [editors](#artifact-editors) also appear here with their `email` set.

#### Revoke Edit Grant

```
DELETE /api/v1/artifact/:slug/edit-grants/:grantId
```

**Auth:** Required (artifact owner Bearer token)

Revocation is idempotent. Existing pending versions created by the grant cannot be finalized with that grant after revocation.

#### Edit Context

```
GET /api/v1/artifact/:slug/edit-context?include=manifest
```

**Auth:** `X-Drophere-Edit-Token`

All active deploy grants receive `currentVersionId`, `fileCount`, and capability flags. `include=manifest` additionally returns the authoritative current manifest and requires `manifest:read`.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "currentVersionId": "version-id",
  "fileCount": 2,
  "capabilities": {
    "deploy": true,
    "readManifest": true,
    "readSource": true,
    "readComments": true
  },
  "files": [
    {
      "path": "index.html",
      "size": 26845,
      "contentType": "text/html",
      "hash": "sha256:..."
    }
  ]
}
```

`files` is present only for `include=manifest`. A deploy-only grant can use this endpoint to obtain `currentVersionId` but cannot request the manifest.

#### Raw and Bounded Source Reads

```
GET /api/v1/artifact/:slug/source/:path
GET /api/v1/artifact/:slug/source/:path?startLine=40&endLine=70
GET /api/v1/artifact/:slug/source-search?query=heading&path=index.html
```

**Auth:** `X-Drophere-Edit-Token` with `source:read`

The source route streams the stored R2 object before collaboration or Markdown transformations and supports HTTP byte ranges. Supplying `startLine` and `endLine` returns a bounded JSON text range. `format=json` returns the complete UTF-8 text file as an explicit fallback. Source search is literal, returns at most 20 matches and 32 KiB of context, and scans at most 2 MiB per request.

**Line-range response (200):**
```json
{
  "slug": "bold-canvas",
  "currentVersionId": "version-id",
  "path": "index.html",
  "startLine": 40,
  "endLine": 70,
  "totalLines": 240,
  "text": "..."
}
```

Raw responses include `Content-Type`, `Content-Length`, `ETag`, `Cache-Control: private, no-store`, and `Accept-Ranges: bytes`. A valid `Range` request returns `206` with `Content-Range`; an invalid or unsatisfiable range returns `416`. `format=json` returns `slug`, `currentVersionId`, `path`, `contentType`, `bytes`, and complete UTF-8 `text`.

**Search response (200):**
```json
{
  "slug": "bold-canvas",
  "currentVersionId": "version-id",
  "query": "heading",
  "matches": [
    {
      "path": "index.html",
      "line": 52,
      "column": 5,
      "match": "heading",
      "contextStartLine": 47,
      "contextEndLine": 57,
      "context": "...",
      "contextTruncated": false
    }
  ],
  "totalMatches": 1,
  "truncated": false,
  "scannedBytes": 26845,
  "skipped": [],
  "skippedCount": 0,
  "skippedTruncated": false
}
```

When `truncated` is true, inspect `skipped` and narrow by `path`; `totalMatches` counts every match in the files that were scanned. `skipped` is capped at 20 entries, while `skippedCount` reports the complete count.

#### Token-Efficient Text Edits

```
POST /api/v1/artifact/:slug/edits
```

**Auth:** `X-Drophere-Edit-Token` with `deploy` and `source:read`

```json
{
  "baseVersionId": "current-version-id",
  "summary": "Address heading feedback",
  "operations": [
    {
      "op": "replace_text",
      "path": "index.html",
      "expected": "Current heading",
      "replacement": "New heading",
      "requireMatches": 1
    }
  ]
}
```

Operations apply sequentially to stored UTF-8 source. Zero, ambiguous, or unexpected match counts return `409` without creating a pending version. Drophere computes the new size and SHA-256 hash, writes only changed objects, carries every other file forward, and returns a pending `versionId` for the normal finalize call. Text operations are limited to 2 MiB per file, 20 operations, and 256 KiB of replacement input.

Only one pending version may exist at a time. The request must use the `currentVersionId` observed during search/read; Drophere returns `409` if the live or pending state changed. The request body is limited to 512 KiB, changed output to 8 MiB total, and edit creation to 60 requests per grant per hour.

**Response (201):**
```json
{
  "slug": "bold-canvas",
  "versionId": "pending-version-id",
  "baseVersionId": "current-version-id",
  "readyToFinalize": true,
  "changedFiles": [
    {
      "path": "index.html",
      "replacements": 1,
      "previousBytes": 26845,
      "bytes": 26831,
      "hash": "sha256:..."
    }
  ],
  "copiedFileCount": 11,
  "siteUrl": "https://bold-canvas.drophere.cc/"
}
```

An editor grant may also call `GET /api/v1/artifact/:slug/comments?status=open&limit=20&messageLimit=20`; this is read-only and returns the existing non-owner comment representation without requiring collaboration cookies or origin headers. Editor-token reads default to 20 threads and 20 messages per thread. Thread pagination is stable and cursor-based: pass the opaque `pagination.nextCursor` back as `cursor`. Each thread returns its root feedback plus the newest replies and a `messagePage` object with `limit`, `returned`, `hasMore`, and `attachmentsTruncated`, so bounded reads never silently hide newer feedback.

**Editor endpoint errors:**

| Status | Codes / meaning |
|--------|-----------------|
| 400 | `INVALID_SEARCH_QUERY`, `INVALID_CONTEXT_LINES`, `INVALID_SOURCE_PATH`, `INVALID_LINE_RANGE`, `INVALID_EDIT_REQUEST`, `INVALID_EDIT_OPERATION` |
| 401 | `EDIT_TOKEN_REQUIRED` |
| 403 | `EDIT_SCOPE_REQUIRED`, `MANIFEST_READ_SCOPE_REQUIRED`, `DEPLOY_SCOPE_REQUIRED`, `EDIT_GRANT_OWNER_MISMATCH` |
| 404 | `ARTIFACT_NOT_FOUND`, `SOURCE_FILE_NOT_FOUND`, `SOURCE_OBJECT_NOT_FOUND` |
| 409 | `ARTIFACT_NOT_ACTIVE`, `BASE_VERSION_CHANGED`, `PENDING_VERSION_EXISTS`, `ARTIFACT_STATE_CHANGED`, `NO_MATCH`, `AMBIGUOUS_MATCH`, `MATCH_COUNT_MISMATCH` |
| 410 | `ARTIFACT_EXPIRED` |
| 413 | `SOURCE_NOT_TEXT`, `TEXT_OPERATION_TOO_LARGE`, `EDIT_REQUEST_TOO_LARGE`, `EDIT_OUTPUT_TOO_LARGE`, `EDITED_ARTIFACT_TOO_LARGE` |
| 416 | `INVALID_BYTE_RANGE` |
| 429 | `EDIT_RATE_LIMITED` |
| 500 | `CURRENT_VERSION_MISSING`, `EDIT_VERSION_CREATE_FAILED` |
| 502 | `EDIT_STORAGE_FAILED` |

These editor operations are exposed through REST and the bundled `edit.mjs` CLI, including batched operations files. They are intentionally not MCP tools: the edit token is a collaborator credential, while the Drophere MCP server is authenticated as the artifact owner. This keeps artifact-owner authority separate from delegated editor authority.

### Artifact Editors

Let other drophere accounts edit an artifact with their own API key — no token to hand over. The owner adds an editor by email; once that person signs in to drophere with the same email, their normal Bearer API key can update and finalize the artifact. Editors are account-bound [edit grants](#artifact-edit-grants): they have the same limits (no delete, rollback, access/password changes, comment moderation, variables, proxy owner variables, routing, duplication, or editor/grant management), the same `baseVersionId` conflict checks, and every version they publish is attributed to their account.

Only the owner can manage editors. Removing an editor takes effect immediately, including for versions they left pending.

#### Add Editor

```
POST /api/v1/artifact/:slug/editors
```

**Auth:** Required (artifact owner Bearer token)

**Body:**
```json
{
  "email": "teammate@example.com",
  "kind": "editor",
  "name": "Teammate",
  "ttlSeconds": 604800
}
```

`email` is required and stored lowercase. `kind` defaults to `editor` (`deploy`, `manifest:read`, `source:read`, `comments:read`); `deploy` grants publishing only. `name`, and `ttlSeconds` or `expiresAt`, are optional.

**Response (201):**
```json
{
  "editor": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "slug": "bold-canvas",
    "name": "Teammate",
    "email": "teammate@example.com",
    "kind": "editor",
    "scopes": ["deploy", "manifest:read", "source:read", "comments:read"],
    "expiresAt": "2026-10-22T12:00:00.000Z",
    "revokedAt": null,
    "lastUsedAt": null,
    "createdAt": "2026-10-15T12:00:00.000Z",
    "updatedAt": "2026-10-15T12:00:00.000Z"
  }
}
```

**Errors:**
| Status | Code | Error |
|--------|------|-------|
| 400 | `INVALID_EMAIL` | A valid email is required |
| 400 | `EDITOR_IS_OWNER` | The owner already has full access |
| 400 | `INVALID_KIND` / `INVALID_EXPIRY` | Invalid `kind`, `ttlSeconds`, or `expiresAt` |
| 403 | `NOT_OWNER` / `MACHINE_ARTIFACT` | Caller does not own the artifact / machine artifacts are not supported |
| 404 | `ARTIFACT_NOT_FOUND` | Artifact not found |
| 409 | `EDITOR_EXISTS` | This email is already an active editor |
| 410 | `ARTIFACT_EXPIRED` | Artifact has expired |

#### List Editors

```
GET /api/v1/artifact/:slug/editors?includeRevoked=false
```

**Auth:** Required (artifact owner Bearer token)

**Response (200):** `{ "editors": [ /* editor objects as above */ ] }`

#### Remove Editor

```
DELETE /api/v1/artifact/:slug/editors/:editor
```

**Auth:** Required (artifact owner Bearer token)

`:editor` is the editor `id` or the URL-encoded email. Returns `{ "editor": { ... }, "revoked": true }`, or `404` `EDITOR_NOT_FOUND` when there is no active editor to remove.

#### Publishing as an editor

Use the regular [update](#update-artifact-incremental-deploy) → upload → [finalize](#finalize-or-save-an-artifact-version) flow with your own API key, and send the live version as `baseVersionId`. If you don't know it, send the update without it: the `400 BASE_VERSION_REQUIRED` response carries `currentVersionId`. Editor updates default to `manifestMode: "merge"`; send `"replace"` to publish a complete directory. The skill's `publish.mjs --slug <slug>` does this automatically.

MCP: `drophere_add_editor`, `drophere_list_editors`, `drophere_remove_editor` (owner-only). Publishing as an editor is REST-only for now; the MCP publish tools still require ownership.

### Version History

```
GET /api/v1/artifact/:slug/versions?limit=50
```

**Auth:** Required (artifact owner Bearer token)

Lists version records with deploy attribution and computed lifecycle state.
`uploading` is only the current mutable upload selected by `pendingVersionId`,
`saved` is immutable but not live, and `live` is the version selected by
`currentVersionId`. An unfinalized historical record that is no longer pending
is `abandoned`; it is terminal and cannot be finalized or discarded.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "currentVersionId": "current-version-id",
  "pendingVersionId": null,
  "versions": [
    {
      "versionId": "current-version-id",
      "baseVersionId": "previous-version-id",
      "isFinalized": true,
      "isCurrent": true,
      "state": "live",
      "createdByKind": "edit_grant",
      "createdByUserId": null,
      "createdByEditGrantId": "grant-id",
      "editGrantName": "builder agent",
      "summary": "Update homepage copy",
      "fileCount": 12,
      "createdAt": "2026-06-28T12:00:00.000Z",
      "finalizedAt": "2026-06-28T12:03:00.000Z",
      "savedAt": "2026-06-28T12:03:00.000Z",
      "previewUrl": "https://preview-….drophere.cc/",
      "previewExpiresAt": "2026-06-29T12:03:00.000Z"
    }
  ]
}
```

Every finalized `saved` or `live` version receives a fresh 24-hour signed
preview URL when history is read. The URL serves that exact immutable file
snapshot and its finalized viewer settings; it does not change the public live
version. Pre-preview historical rows are backfilled once with their current
viewer settings during rollout. Deploying the version restores those same
viewer settings, so the preview and deployed result match.

Preview hostnames are bearer capabilities: anyone with the URL can reach the
existing artifact gate, so share them only with intended reviewers. Password
and restricted-email access still apply, while the signed-in artifact owner
can pass those gates with the account session. Preview responses are
`private, no-store`, non-indexable, and suppress referrers. They serve only
static files and auto-viewers: Store API, proxy, visits, quick edit,
collaboration, and HTML-to-Markdown are unavailable. Non-finalized versions
return `previewUrl: null` and `previewExpiresAt: null`.

#### Deploy or Roll Back to a Saved Version

```
POST /api/v1/artifact/:slug/versions/:versionId/deploy
```

**Auth:** Required (artifact owner Bearer token)

**Body:**
```json
{ "expectedCurrentVersionId": "current-version-id" }
```

Use `null` when the artifact has no live version yet. The expected value is an
optimistic-concurrency guard; a stale live pointer returns `409` without
changing the site. The selected version must belong to the artifact and already
be saved. Deploy is rejected while another upload is pending. Selecting an
older saved version performs a rollback through the same operation.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "versionId": "saved-version-id",
  "state": "live",
  "isCurrent": true,
  "currentVersionId": "saved-version-id",
  "previousVersionId": "current-version-id",
  "siteUrl": "https://bold-canvas.drophere.cc/"
}
```

**Errors:**
| Status | Error |
|--------|-------|
| 400 | expectedCurrentVersionId is missing or invalid |
| 403 | You do not own this artifact |
| 404 | Artifact or saved version not found |
| 409 | Pending upload exists / version is not saved / live version changed |
| 410 | Artifact has expired |

#### Publish With Edit Grant

```bash
curl -X PUT "https://drophere.cc/api/v1/artifact/bold-canvas" \
  -H "X-Drophere-Edit-Token: deg_secret_returned_once" \
  -H "Content-Type: application/json" \
  -d '{"baseVersionId":"current-version-id","files":[{"path":"index.html","size":2048,"contentType":"text/html","hash":"sha256:new"}],"deletePaths":[]}'

curl -X POST "https://drophere.cc/api/v1/artifact/bold-canvas/finalize" \
  -H "X-Drophere-Edit-Token: deg_secret_returned_once" \
  -H "Content-Type: application/json" \
  -d '{"versionId":"returned-version-id"}'
```

For edit-token updates, supplied files replace or add only those paths; omitted files carry forward automatically. File deletion requires explicit `deletePaths`. `manifestMode: "replace"` is the opt-in full-manifest replacement mode. Finalize succeeds only when the pending version was created by that grant and the artifact's live `currentVersionId` still matches the pending version's `baseVersionId`.

### HTML Quick Edit (Private Beta)

HTML Quick Edit changes one visible static text node while preserving every other source byte, then publishes the result as a new immutable artifact version. It is server-gated and currently enabled only for verified `@luzia.com` Drophere accounts. The authenticated account must own the artifact.

The account library exposes **edit text** for eligible artifacts. The same workflow is available through REST for agents and scripts.

Call the feature lookup, editor frame, preview and publish routes only on
`https://drophere.cc`. They return `404` on hosted sites and custom domains.
REST clients use an owner Bearer token. In the browser, the trusted editor
supplies the session ID and `X-Drophere-Quick-Edit-Grant` for preview and publish.
The grant lasts 10 minutes and binds the browser session, owner, embedding
site and version. Publish and undo return a new grant for the updated version.

#### Resolve Account Features

```
GET /api/v1/me/features
```

**Auth:** Required (Bearer token or Drophere account session)

**Response (200):**
```json
{ "features": { "htmlQuickEdit": true } }
```

#### Preview Text Edit

```
POST /api/v1/artifact/:slug/quick-edits/preview
```

**Auth:** Required (artifact owner Bearer token or trusted browser editor with its grant)

**Body:**
```json
{
  "filePath": "index.html",
  "baseVersionId": "current-version-id",
  "locator": {
    "elementPath": [
      { "tag": "main", "index": 0 },
      { "tag": "p", "index": 2 }
    ],
    "textIndex": 0
  },
  "originalText": "Old quarterly target",
  "replacementText": "New quarterly target",
  "sessionId": "optional-client-session-id"
}
```

Path indices are zero-based among same-tag element siblings. `textIndex` is zero-based among direct text-node children. Preview reads the immutable live source and returns the canonical before/after operation without writing a version.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "filePath": "index.html",
  "baseVersionId": "current-version-id",
  "supported": true,
  "preview": {
    "before": "Old quarterly target",
    "after": "New quarterly target"
  }
}
```

#### Publish Text Edit

```
POST /api/v1/artifact/:slug/quick-edits/publish
```

Uses the same body as preview, with optional `summary`. Publishing rechecks feature access, ownership, the source locator, and `baseVersionId`; copies unchanged files to a new immutable version; and atomically promotes that version. Existing pending uploads are never overwritten.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "versionId": "new-version-id",
  "baseVersionId": "current-version-id",
  "siteUrl": "https://bold-canvas.drophere.cc/",
  "summary": "Quick edit: update visible text"
}
```

**Limits and safety:**
- HTML source must be at most 2 MiB.
- Replacement text must be non-empty and at most 20,000 characters.
- Quick Edit refuses runtime-generated content and text inside `script`, `style`, `textarea`, `input`, `select`, `svg`, `math`, `canvas`, `template`, or `noscript`.
- Replacement text is HTML-escaped and cannot introduce markup or scripts.
- Publish is limited to 30 operations per minute per user.

| Status | Code | Meaning |
|--------|------|---------|
| 400 | `INVALID_BODY`, `INVALID_FILE_PATH`, `BASE_VERSION_REQUIRED`, `INVALID_PATCH` | Request body or required patch fields are invalid |
| 401 | `AUTHENTICATION_REQUIRED` | No valid account or Bearer authentication |
| 403 | `INVALID_ORIGIN` | The request came from outside the platform origin |
| 403 | `INVALID_FRAME_GRANT` | Reload the editor to obtain a valid grant for this version |
| 404 | `FEATURE_NOT_ENABLED`, `ARTIFACT_NOT_FOUND`, `FILE_NOT_FOUND` | Feature, owned artifact, or target file is unavailable |
| 409 | `NO_LIVE_VERSION`, `STALE_BASE_VERSION`, `PENDING_VERSION_EXISTS` | Artifact state prevents a safe immutable publish |
| 413 | `HTML_TOO_LARGE` | Source exceeds the 2 MiB editor cap |
| 413 | `PROXY_MANIFEST_TOO_LARGE` | Replace the proxy configuration with one at most 64 KiB long |
| 415 | `UNSUPPORTED_FILE_TYPE`, `UNSUPPORTED_ENCODING` | Target is not UTF-8 HTML |
| 422 | `INVALID_LOCATOR`, `TARGET_NOT_FOUND`, `TARGET_CHANGED`, `UNSUPPORTED_ELEMENT`, `EMPTY_REPLACEMENT`, `TEXT_TOO_LARGE` | Source patch could not be applied safely |
| 429 | `RATE_LIMITED` | Per-user publish limit exceeded |
| 500 | `SOURCE_UNAVAILABLE`, `STORAGE_FAILED`, `PUBLISH_FAILED` | Source read, object preparation, or atomic promotion failed |
| 503 | `RATE_LIMIT_UNAVAILABLE` | Publish rate-limit service is temporarily unavailable |

### Claim Artifact

Transfer an anonymous artifact to your authenticated account. Removes expiry and claim token.

```
POST /api/v1/artifact/:slug/claim
```

**Auth:** Required (Bearer token)

**Body:**
```json
{ "claimToken": "ct_xyz789..." }
```

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "siteUrl": "https://bold-canvas.drophere.cc/",
  "message": "Artifact claimed successfully"
}
```

### Update Viewer Metadata

Update viewer metadata. `title`, `description`, and `ogImagePath` affect auto-viewer rendering when there is no `index.html`. `spaMode` enables index fallback for client-side routers. `markdownDownload` enables opt-in `?format=md` downloads for HTML/Markdown artifact pages.

All fields are optional. Defaults are `spaMode=false`, `markdownDownload=false`, no `ogImagePath`, and no title/description.

```
PATCH /api/v1/artifact/:slug/metadata
```

**Auth:** Required

**Body:**
```json
{
  "viewerMetadata": {
    "title": "Updated Title",
    "description": "New description",
    "ogImagePath": "preview.png"
  }
}
```

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "viewerMetadata": { "title": "Updated Title", "description": "New description" },
  "note": "Viewer metadata updated successfully."
}
```

### Artifact Tags

Private artifact-level tags for knowledge discovery and agent search. Tags are owner-only metadata; they are not exposed on public artifact pages.

Tags are normalized by trimming, lowercasing, and collapsing whitespace/hyphens to `-`. Empty tags are rejected, each tag is limited to 40 characters, and each artifact can have at most 20 tags. `PATCH /tags` replaces the full tag set, so agents should read existing tags before preserving or extending them.

#### Get Artifact Tags

```
GET /api/v1/artifact/:slug/tags
```

**Auth:** Required

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "tags": [
    { "tag": "strategy", "source": "agent", "confidence": 0.82, "createdAt": "2026-03-13T10:00:00Z", "updatedAt": "2026-03-13T10:00:00Z" }
  ],
  "count": 1
}
```

#### Replace Artifact Tags

```
PATCH /api/v1/artifact/:slug/tags
```

**Auth:** Required

**Body:**
```json
{
  "tags": ["Strategy", "Q1 Plan"],
  "source": "agent",
  "confidence": 0.82
}
```

`source` is optional and defaults to `user` for REST. Valid values are `agent`, `user`, and `import`. `confidence` is optional and must be between `0` and `1` when provided.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "tags": [
    { "tag": "q1-plan", "source": "agent", "confidence": 0.82, "createdAt": "2026-03-13T10:00:00Z", "updatedAt": "2026-03-13T10:00:00Z" },
    { "tag": "strategy", "source": "agent", "confidence": 0.82, "createdAt": "2026-03-13T10:00:00Z", "updatedAt": "2026-03-13T10:00:00Z" }
  ],
  "count": 2
}
```

#### List Tags

```
GET /api/v1/tags
```

**Auth:** Required

Returns the caller's private tag vocabulary with artifact counts.

**Response (200):**
```json
{
  "tags": [
    { "tag": "strategy", "count": 4 },
    { "tag": "q1-plan", "count": 1 }
  ],
  "count": 2
}
```

### Get Artifact Details

```
GET /api/v1/artifact/:slug
```

**Auth:** Required

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "siteUrl": "https://bold-canvas.drophere.cc/",
  "status": "active",
  "currentVersionId": "550e8400-...",
  "pendingVersionId": null,
  "access": {
    "visibility": "public",
    "allowedEmails": null,
    "allowedDomains": null
  },
  "collaboration": {
    "enabled": false,
    "commentPolicy": "authenticated",
    "commentDomain": null,
    "commentAllowedEmails": null
  },
  "viewerMetadata": null,
  "expiresAt": null,
  "createdAt": "2026-03-11T10:00:00.000Z",
  "updatedAt": "2026-03-11T10:01:00.000Z",
  "files": [
    { "path": "index.html", "size": 1024, "contentType": "text/html", "hash": "sha256:abc..." }
  ]
}
```

### List Artifacts

```
GET /api/v1/artifacts
```

**Auth:** Required

**Response (200):**
```json
{
  "artifacts": [
    {
      "slug": "bold-canvas",
      "siteUrl": "https://bold-canvas.drophere.cc/",
      "status": "active",
      "currentVersionId": "550e8400-...",
      "pendingVersionId": null,
      "access": {
        "visibility": "public",
        "allowedEmails": null,
        "allowedDomains": null
      },
      "collaboration": {
        "enabled": false,
        "commentPolicy": "authenticated",
        "commentDomain": null,
        "commentAllowedEmails": null
      },
      "viewerMetadata": { "title": "My Project" },
      "title": "My Project",
      "expiresAt": null,
      "updatedAt": "2026-03-11T10:01:00.000Z"
    }
  ]
}
```

`viewerMetadata` is the full JSON blob (`null` when unset). `title` is a convenience extraction of `viewerMetadata.title` (trimmed; `null` when missing or empty). `access` and `collaboration` are included so owners and agents can discover the current view gate and comment layer before calling the access or comment APIs.

### Library

The private library is the owner rediscovery layer. Every authenticated artifact owned by the user appears automatically, including random artifact slugs and paid vanity artifact slugs. Anonymous artifacts appear after claim. Library routes are aliases; the artifact slug remains the immutable identity.

Human UI anchor: `https://drophere.cc/account#library`. Agents should use that exact URL when linking a user to the private library for rediscovery, organization, routing, or cleanup. Keep returning the specific artifact URL (`artifactUrl` or `preferredUrl`) when the user asks for the published site itself.

```
GET /api/v1/library/items
```

**Auth:** Required

**Query params:** `q`, `collectionId`, `tag`, `source`, `status`, `visibility`, `favorite=true`, `routed=true`, `archived=true`, `limit`, `cursor`.

**Response (200):**
```json
{
  "items": [
    {
      "artifactSlug": "bold-canvas",
      "artifactUrl": "https://bold-canvas.drophere.cc/",
      "preferredUrl": "https://alice.drophere.cc/docs",
      "routes": [
        { "namespaceType": "handle", "namespace": "alice", "location": "docs", "slug": "bold-canvas", "url": "https://alice.drophere.cc/docs" }
      ],
      "title": "Launch docs",
      "summary": "Customer-facing launch notes",
      "tags": ["launch", "docs"],
      "collections": [{ "id": "uuid", "name": "Launch", "slug": "launch" }],
      "favorite": true,
      "archived": false,
      "sourceLabel": "mcp",
      "status": "active",
      "visibility": "public",
      "updatedAt": "2026-03-11T10:01:00.000Z"
    }
  ],
  "nextCursor": null
}
```

```
GET /api/v1/library/items/:artifactSlug
PATCH /api/v1/library/items/:artifactSlug
GET /api/v1/library/items/:artifactSlug/route-suggestions
GET /api/v1/library/items/:artifactSlug/related
```

`PATCH` accepts `title`, `summary`, `tags`, `favorite`, `archived`, and `sourceLabel`. Route suggestions return handle paths plus collision and prefix-shadow information. Related items are deterministic V1 recommendations based on shared tags, source, collections, route prefixes, and title overlap.

```
GET /api/v1/library/collections
POST /api/v1/library/collections
PATCH /api/v1/library/collections/:collectionId
DELETE /api/v1/library/collections/:collectionId
POST /api/v1/library/collections/:collectionId/items
DELETE /api/v1/library/collections/:collectionId/items/:artifactSlug
```

Collections are private to the authenticated user. Adding an item to a collection is idempotent and only works for artifacts owned by the same user.

### Delete Artifact

```
DELETE /api/v1/artifact/:slug
```

**Auth:** Required

**Response (200):**
```json
{ "slug": "bold-canvas", "message": "Artifact deleted" }
```

### Set or Remove Password

```
PATCH /api/v1/artifact/:slug/password
```

**Auth:** Required (must own the artifact)

**Body:**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| password | string or null | Yes | 8-128 chars to set, null to remove |

**Response (200):**
```json
{ "slug": "bold-canvas", "passwordProtected": true }
```

**Errors:**

| Status | Error |
|--------|-------|
| 400 | Password must be 8-128 characters |
| 403 | You do not own this artifact |
| 404 | Artifact not found |

Password stored as bcrypt hash. Changing or removing invalidates all existing sessions. Visitors see a password form; correct entry sets a 30-day `dh_password` cookie. Rate limited: 10 attempts/minute/IP. Password check runs before email-allowlist access control.

### Duplicate Artifact

```
POST /api/v1/artifact/:slug/duplicate
```

**Auth:** Required (must own the artifact)

Creates a server-side copy with a new slug. The destination is staged as
non-live while every R2 object is copied with create-only semantics and its
source size and content type are checked against the manifest. The artifact
becomes live atomically only after all copies succeed. A failed copy returns no
live URL and best-effort removes staged objects after deleting the guarded
pending database artifact. With `client_request_id`, the exact staged
destination remains retryable for up to 24 hours. After that fixed deadline and
15 minutes without an active retry, a bounded minute reaper removes the exact
pending artifact and durable identity, then queues durable object cleanup.
Successful or otherwise changed destinations are never reaped. Rate limited
same as artifact creation.

Does NOT copy: password, access control settings, TTL, domain links, claim token.

**Response (201):**
```json
{
  "slug": "calm-reef",
  "sourceSlug": "bold-canvas",
  "versionId": "550e8400-e29b-41d4-a716-446655440000",
  "siteUrl": "https://calm-reef.drophere.cc/",
  "files": 12
}
```

**Errors:**

| Status | Error |
|--------|-------|
| 403 | You do not own this artifact |
| 404 | Artifact not found |
| 410 | Source artifact has expired |

### Refresh Upload URLs

```
POST /api/v1/artifact/:slug/uploads/refresh
```

**Auth:** Required (Bearer token or claimToken in body)

Re-issues upload URLs for a pending version. Only returns URLs for files not yet uploaded to R2. Resets the 10-minute upload window.

**Body (anonymous):**
```json
{ "claimToken": "64-char-hex" }
```

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "versionId": "550e8400-e29b-41d4-a716-446655440000",
  "uploads": [
    { "path": "app.js", "method": "PUT", "url": "https://...", "headers": { "Content-Type": "application/javascript" } }
  ],
  "alreadyUploaded": ["index.html", "style.css"],
  "expiresIn": 600
}
```

**Errors:**

| Status | Error |
|--------|-------|
| 400 | No pending version / Version already finalized |
| 403 | You do not own this artifact |
| 404 | Artifact not found |

---

## Service Variables

Encrypted server-side storage for API keys and secrets. Values are encrypted at rest (AES-256-GCM) and never returned via the API. Used by proxy routes to inject auth headers into upstream API calls.

### Upsert Variable

```
PUT /api/v1/me/variables/:name
```

**Auth:** Required

**Body:**

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| value | string | Yes | Max 4096 bytes (4 KB) |
| allowedUpstreams | string[] | No | Domain names this variable can be sent to |

**Name validation:** `/^[A-Za-z0-9_]{1,64}$/` — alphanumeric + underscores, 1-64 characters.

**Response (201 created / 200 updated):**
```json
{ "name": "OPENAI_KEY", "allowedUpstreams": ["api.openai.com"], "message": "Variable created" }
```

**Errors:**

| Status | Error |
|--------|-------|
| 400 | Invalid name / Value too large / Invalid allowedUpstreams |
| 400 | Maximum 50 variables per account |
| 503 | Service variables are not configured (VARIABLES_ENCRYPTION_KEY missing) |

### List Variables

```
GET /api/v1/me/variables
```

**Auth:** Required

**Response (200):**
```json
{
  "variables": [
    { "name": "OPENAI_KEY", "allowedUpstreams": ["api.openai.com"], "createdAt": "2026-03-12T10:00:00Z", "updatedAt": "2026-03-12T10:00:00Z" },
    { "name": "DB_KEY", "allowedUpstreams": null, "createdAt": "2026-03-12T10:00:00Z", "updatedAt": "2026-03-12T10:00:00Z" }
  ]
}
```

Values are **never** included in the response.

### Delete Variable

```
DELETE /api/v1/me/variables/:name
```

**Auth:** Required

**Response (200):**
```json
{ "name": "OPENAI_KEY", "message": "Variable deleted" }
```

---

## Proxy Routes

Static sites can call authenticated APIs via `/_proxy/*` paths without exposing credentials in client code. Deploy a `.drophere/proxy.json` file in your artifact.

### Manifest Format

Keep `.drophere/proxy.json` at or below 64 KiB. Replace larger existing
files before publishing again. A size violation returns `413` at upload
or use and `409` if found during finalization. Use up to 20 routes, each
with a path of up to 2,048 characters and an upstream URL of up to 4,096
characters. A route can set up to 32 headers. Names allow 128 characters
and values allow 8,192 characters before and after variable substitution.
An oversized expanded value returns `422`.

Example file

```json
{
  "routes": {
    "/api/chat": {
      "upstream": "https://api.openai.com/v1/chat/completions",
      "headers": { "Authorization": "Bearer ${OPENAI_KEY}" }
    },
    "/api/db/*": {
      "upstream": "https://db.example.com/api",
      "headers": { "apikey": "${DB_KEY}" },
      "rateLimit": "20/hour/ip"
    }
  }
}
```

### Route Matching

- **Exact match:** `/api/chat` matches only `/api/chat`
- **Wildcard:** `/api/db/*` matches `/api/db/anything` — the remaining path is appended to the upstream URL

### Variable Resolution

`${VAR_NAME}` references in `headers` values are resolved from service variables at request time. Variables are:
- Decrypted server-side — client code never sees credentials
- Scoped to the artifact owner's variables
- Subject to `allowedUpstreams` enforcement (variable rejected if upstream domain doesn't match)

### Rate Limiting

The default is 100 requests per hour per route and IP. Use a positive
integer in `{count}/{second|minute|hour}/ip`, for example `20/hour/ip`.
Each route and IP must also stay within all three platform limits of 5 per
second, 120 per minute and 1,200 per hour.

| Scope | Requests per minute | Concurrent requests | Response bytes per hour |
| --- | ---: | ---: | ---: |
| Account across sites | 600 | 16 | 256 MiB |
| Each anonymous or machine site | 60 | 4 | 32 MiB |

The proxy reserves bytes before each fetch and releases unused capacity on
completion. Normal responses allow 10 MiB and 30 seconds. Server-sent events
allow 2 MiB and 5 minutes. Headers must arrive within 30 seconds in both cases.
The proxy returns `429` for exhausted capacity, `503` if metering fails, `502`
for a declared response larger than the platform limit and `504` for a timeout.
After the headers go out, an overrun ends the stream.

### Security

- `upstream` must use HTTPS — HTTP is rejected
- `upstream` cannot contain embedded credentials or target loopback, private, link-local, metadata, reserved, or non-public DNS addresses
- DNS verification fails closed; a temporary DNS failure returns `502` until the public upstream resolves again
- `Set-Cookie` headers from upstream are stripped
- Only `Content-Type` and `Accept` headers forwarded from client
- The request body limit is 10 MiB.

### Client Usage

```javascript
// From your deployed static site's client-side JavaScript
const res = await fetch('/_proxy/api/chat', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ model: 'gpt-4', messages: [{ role: 'user', content: 'Hello' }] })
});
const data = await res.json();
```

---

## Access Control

Restrict who can view an artifact by email address or email domain.

### Set Access Control

```
PATCH /api/v1/artifact/:slug/access
```

**Auth:** Required (must be artifact owner)

**Body:**
```json
{
  "visibility": "restricted",
  "allowedEmails": ["alice@acme.com", "bob@acme.com"],
  "allowedDomains": ["acme.com"]
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `visibility` | `string` | Yes | `"public"` or `"restricted"` |
| `allowedEmails` | `string[]` | No | Max 100 emails. Required if no domains. |
| `allowedDomains` | `string[]` | No | Max 20 domains. Consumer domains (gmail.com, etc.) blocked. |

To make public again, set `visibility` to `"public"` — this clears all allowlists.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "visibility": "restricted",
  "allowedEmails": ["alice@acme.com", "bob@acme.com"],
  "allowedDomains": ["acme.com"]
}
```

**Errors:**
| Status | Error |
|--------|-------|
| 400 | Invalid visibility, email, or domain format |
| 400 | Consumer domain blocked (gmail.com, outlook.com, etc.) |
| 400 | At least one email or domain required for restricted |
| 403 | You do not own this artifact |
| 404 | Artifact not found |
| 410 | Artifact has expired |

### Get Access Control

```
GET /api/v1/artifact/:slug/access
```

**Auth:** Required (must be artifact owner)

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "visibility": "restricted",
  "allowedEmails": ["alice@acme.com"],
  "allowedDomains": ["acme.com"]
}
```

### Set View and Comment Permissions Atomically

```
PATCH /api/v1/artifact/:slug/permissions
```

**Auth:** Required (must be artifact owner)

Updates artifact view access and collaboration comment settings in one row update. Use this when an agent needs to change both gates without leaving an intermediate state.

**Body:**
```json
{
  "access": {
    "visibility": "restricted",
    "allowedEmails": ["alice@acme.com"],
    "allowedDomains": ["acme.com"]
  },
  "collaboration": {
    "enabled": true,
    "commentPolicy": "specific_accounts",
    "commentAllowedEmails": ["reviewer@acme.com"]
  }
}
```

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "access": {
    "visibility": "restricted",
    "allowedEmails": ["alice@acme.com"],
    "allowedDomains": ["acme.com"]
  },
  "collaboration": {
    "enabled": true,
    "commentPolicy": "specific_accounts",
    "commentDomain": null,
    "commentAllowedEmails": ["reviewer@acme.com"]
  }
}
```

**Errors:**
| Status | Error |
|--------|-------|
| 400 | Invalid access or collaboration settings |
| 403 | You do not own this artifact |
| 404 | Artifact not found |
| 410 | Artifact has expired |

---

## Collaboration Comments

Artifacts can expose a private Drophere-hosted collaboration layer for anchored comments, replies, moderation, pasted image attachments, and agent access. Artifact visibility remains the outer read gate; comment write policy is configured separately.

### Set Collaboration

```
PATCH /api/v1/artifact/:slug/collaboration
```

**Auth:** Required (must be artifact owner)

**Body:**
```json
{
  "enabled": true,
  "commentPolicy": "same_domain",
  "commentDomain": "acme.com"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `enabled` | `boolean` | Yes | Enables the isolated comment layer |
| `commentPolicy` | `string` | No | `"authenticated"` default, `"anyone"`, `"same_domain"`, or `"specific_accounts"` |
| `commentDomain` | `string | null` | No | Required for `same_domain` unless owner email has a valid organization domain |
| `commentAllowedEmails` | `string[] | null` | No | Required for `specific_accounts`; entries must be Drophere account emails |

Consumer domains such as `gmail.com` are rejected for `same_domain`.

### List Comments

```
GET /api/v1/artifact/:slug/comments?status=open
```

**Auth:** Viewer token from the artifact collaboration layer, or owner Bearer token.

**Response (200):**
```json
{
  "slug": "bold-canvas",
  "settings": {
    "enabled": true,
    "commentPolicy": "authenticated",
    "commentDomain": null,
    "commentAllowedEmails": null,
    "viewer": { "canComment": true, "message": null }
  },
  "comments": [
    {
      "id": "5fdd...",
      "status": "open",
      "anchorText": "important paragraph",
      "anchorStatus": "current",
      "messages": [
        {
          "id": "8f2c...",
          "body": "Can we clarify this?",
          "author": { "name": "Alice", "role": "owner" },
          "attachments": []
        }
      ]
    }
  ]
}
```

`settings.viewer.canComment` and each thread's `capabilities.canReply` reflect the current viewer's comment policy eligibility. When `canComment` is false, `message` contains the reason to show in the viewer UI.

Collaboration access tokens are bound to the artifact's current access and comment policy. Password, viewer allowlist, or collaboration policy changes invalidate issued tokens immediately. An authorized viewer can refresh the artifact to receive a new token.

Viewer responses omit author email and user IDs. Owner and agent responses include stable user IDs when available, but author email addresses are masked, for example `a***@example.com`.

### Comment Actions

```
POST   /api/v1/artifact/:slug/comments
POST   /api/v1/artifact/:slug/comments/:threadId/reply
PATCH  /api/v1/artifact/:slug/comments/:threadId
DELETE /api/v1/artifact/:slug/comments/:threadId
DELETE /api/v1/artifact/:slug/comments/:threadId/messages/:messageId
POST   /api/v1/artifact/:slug/comments/attachments
GET    /api/v1/artifact/:slug/comments/attachments/:attachmentId
```

Owners and owner-authenticated agents can moderate every thread. Commenters can delete only their own undeleted messages. Attachments require the same access check as comments. Pasted images have an 8 MiB limit. Larger uploads return `413`.

Browser comments use a trusted Drophere frame. Each 30-minute ticket belongs
to one host and one site. Scripts on a hosted page cannot use browser cookies
to read comments, download attachments or identify a signed-in visitor.
API clients must use their own credentials. Reload older open pages to get a
new ticket. Anonymous commenters who lost an old identity can ask the owner
to delete their earlier comments.

Agents should prefer the MCP tools for parity: `drophere_list_comments`, `drophere_add_comment`, `drophere_update_comment`, `drophere_delete_comment`, and `drophere_set_collaboration`.

### Legacy Annotation Compatibility

These owner-only routes remain as compatibility aliases backed by the threaded comment store:

```
GET   /api/v1/artifact/:slug/annotations?status=open
PATCH /api/v1/artifact/:slug/annotations/:id
```

`status` may be `open`, `resolved`, or `all` on reads. Patch accepts `{ "status": "open" }` or `{ "status": "resolved" }`.

---

## Visitor Authentication

Visitors to restricted artifacts verify their email via a one-time code. Verification applies to one site on one host. Direct, handle and custom-domain links can therefore prompt separately. Browsers with an old shared visitor cookie must verify again.

### Request Visitor Code

```
POST /api/v1/visitor/request-code
```

**Auth:** None

**Body:**
```json
{ "email": "alice@acme.com", "slug": "bold-canvas" }
```

**Response (200):**
```json
{ "success": true, "expiresIn": 900 }
```

**Errors:**
| Status | Error |
|--------|-------|
| 400 | Invalid email or missing slug |
| 404 | Artifact not found (or not restricted) |
| 429 | Code already sent, wait 60 seconds |

Note: If the email is not on the allowlist, the endpoint still returns 200 but does not send a code. This prevents probing which emails have access.

### Verify Visitor Code

```
POST /api/v1/visitor/verify-code
```

Open the restricted page directly over HTTPS. The verification form sends
the request to its own origin with the signed, host-only gate cookie and
the `gateIntent` value from that page. The gate expires after 15 minutes.
Agents use `POST /api/v1/visitor/agent-access-token` instead.

**Body:**
```json
{
  "email": "alice@acme.com",
  "code": "<email code>",
  "slug": "bold-canvas",
  "gateIntent": "<value supplied by the gate>"
}
```

**Response (200):**
```json
{ "success": true, "email": "alice@acme.com" }
```

The response sets `__Host-dh_visitor_<slug>` for 30 days on the current host
with `Secure` and `HttpOnly`. It clears the gate cookie.

**Errors:**
| Status | Error |
|--------|-------|
| 400 | Invalid email, missing code or slug |
| 401 | Invalid or expired code |
| 403 | `INVALID_VISITOR_GATE`. Reopen the restricted page and try again. |

---

## Capability Discovery

### Get API Capabilities

```
GET /api/v1/skill/docs
```

**Auth:** None

Returns a compact list of API capabilities. Useful for agents to discover available features without reinstalling the skill or loading the full reference.

**Response (200):**
```json
{
  "version": "0.4.0",
  "capabilities": [
    { "name": "publish", "summary": "Upload static files to the web instantly", "endpoints": [...] },
    { "name": "vanity-artifact-urls", "summary": "Paid persistent artifacts can request a custom artifact subdomain at creation time", "endpoints": ["POST /api/v1/artifact"], "tools": ["drophere_publish_artifact", "drophere_create_static_site", "drophere_create_artifact"] },
    { "name": "collaboration", "summary": "Enable anchored comments, replies, moderation, and attachments", "endpoints": [...] },
    { "name": "artifact-tags", "summary": "Private artifact-level tags for knowledge discovery and agent search", "endpoints": [...], "tools": ["drophere_get_artifact_tags", "drophere_set_artifact_tags", "drophere_list_tags"] },
    { "name": "mcp", "summary": "Model Context Protocol wrapper over the REST/API and artifact store surfaces", "endpoints": [...], "tools": ["drophere_publish_artifact", "drophere_upload_file", "drophere_list_files", "drophere_get_file", "drophere_list_tags", "drophere_publish_uploaded_version", "drophere_save_uploaded_version", "drophere_deploy_saved_version"] }
  ],
  "docsUrl": "https://drophere.cc/skill/references/API.md",
  "markdownDocsUrl": "https://drophere.cc/skill/references/API.md",
  "htmlDocsUrl": "https://docs.drophere.cc/"
}
```

Cached for 1 hour (`Cache-Control: public, max-age=3600`).

---

## Handles

Handles provide a subdomain namespace: `handle.drophere.cc/location`.

### Handle vs. Vanity Artifact Slug

Both handles and vanity artifact slugs use the same `{name}.drophere.cc` subdomain namespace, but they are different products:

| Feature | URL shape | Purpose | Limits |
|---------|-----------|---------|--------|
| Vanity artifact slug | `https://client-demo.drophere.cc/` | One artifact gets the root subdomain directly | Paid persistent artifact, chosen only at creation time |
| Handle | `https://acme.drophere.cc/docs` | Account namespace that routes paths to one or more artifacts | One handle per account |

Decision rule for agents:

- User asks for `https://name.drophere.cc/` or `name.drophere.cc` for one artifact/site: create a persistent artifact with `slug: "name"`.
- User asks for `https://handle.drophere.cc/path`: use the existing handle plus a link, or claim a handle only if the user explicitly wants an account namespace.
- User asks for `example.com` or another non-Drophere hostname: use custom domains.

Do not claim or rename a handle when the user asks for a vanity artifact URL. Use the `slug` field on artifact creation instead.

The namespace is exclusive. A name already used by an artifact slug, retained vanity slug reservation, or handle cannot be claimed by the other mechanism. New generated artifact slugs also skip retained vanity reservations and handles, so there is no runtime precedence to choose for new claims. If a request conflicts, REST returns `409` with either `CUSTOM_SLUG_UNAVAILABLE` or `HANDLE_UNAVAILABLE`; agents should ask the user for the next name.

### Claim Handle

```
POST /api/v1/handle
```

**Auth:** Required

**Body:**
```json
{ "handle": "my-project" }
```

**Response (201):**
```json
{
  "handle": "my-project",
  "hostname": "my-project.drophere.cc",
  "namespace_id": "user-uuid"
}
```

**Validation:** 2-30 chars, lowercase alphanumeric + hyphens, no leading/trailing hyphens. Reserved words (`admin`, `api`, `www`, `app`, etc.) are blocked.

**Errors:**
| Status | Code | Error |
|--------|------|-------|
| 400 | `HANDLE_INVALID` | Invalid handle format |
| 409 | `HANDLE_ALREADY_SET` | The account already has one handle. The response includes the current `handle`, `hostname`, and `nextAction` pointing single-site root URL requests to artifact `slug`. |
| 409 | `HANDLE_UNAVAILABLE` | The handle name is already used by a handle, artifact slug, or retained vanity reservation |

### Get Handle

```
GET /api/v1/handle
```

**Auth:** Required

**Response (200):**
```json
{
  "handle": "my-project",
  "hostname": "my-project.drophere.cc",
  "namespace_id": "user-uuid",
  "links": [{ "location": "docs", "slug": "bold-canvas" }]
}
```

### Change Handle

```
PATCH /api/v1/handle
```

**Auth:** Required

**Body:**
```json
{ "handle": "new-name" }
```

**Response (200):**
```json
{
  "handle": "new-name",
  "hostname": "new-name.drophere.cc"
}
```

### Release Handle

```
DELETE /api/v1/handle
```

**Auth:** Required

**Response (200):**
```json
{ "success": true }
```

---

## Links

Links route paths under a handle or custom domain to artifacts.

### Create Link

```
POST /api/v1/links
```

**Auth:** Required

**Body:**
```json
{
  "location": "docs",
  "slug": "bold-canvas",
  "domain": "example.com"
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `location` | Yes | Path segment (e.g., `docs`, `blog`). Use empty string `""` for the bare root (`https://handle.drophere.cc/`). `__root__` is accepted as a compatibility alias and stored/returned as `""`. |
| `slug` | Yes | Target artifact slug |
| `domain` | No | Custom domain. If omitted, uses your handle |

A custom domain accepts link writes only after its hostname is verified and
serving. Creating or updating a link on a `pending`, `failed`, or otherwise
unverified domain returns **409** `DOMAIN_NOT_ACTIVE`. Deleting a link is always
allowed, so links are never stranded on a domain that loses verification.

**Response (201):**
```json
{ "namespace": "my-project", "location": "docs", "slug": "bold-canvas" }
```

**Root link recipe:** to serve an artifact at the bare handle URL, create a link with `location: ""`:

```bash
curl -X POST https://drophere.cc/api/v1/links \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{ "location": "", "slug": "bold-canvas" }'
```

That makes `https://my-project.drophere.cc/` resolve to the artifact. Add a second link such as `location: "docs"` only when you also want `https://my-project.drophere.cc/docs`.
For a custom-domain root, the canonical create/update and legacy `__root__`
cleanup run in one current-registration-locked database mutation. Cleanup
requires the canonical write to match successfully, so stale cleanup cannot
remove a root link from a replacement registration.

On a shared connected-domain child, members can list and mutate only routes
they created, only while their current sharing grant remains valid, and only
to artifacts they own. The connector can manage every route. When the
connector edits a member-created route, route management transfers to the
connector. Revocation does not remove an existing route or stop serving it.

### List Links

```
GET /api/v1/links
```

**Auth:** Required

**Response (200):**
```json
{
  "links": [
    { "location": "", "slug": "bold-canvas", "namespace": "my-project", "namespaceType": "handle" },
    { "location": "docs", "slug": "bold-canvas", "namespace": "my-project", "namespaceType": "handle" }
  ]
}
```

Root links are listed with canonical `location: ""`, never `__root__`.

### Get Link

```
GET /api/v1/links/:location
GET /api/v1/link?location=docs
```

**Auth:** Required. Use `__root__` in the URL path when reading the root link because a path parameter cannot be empty, or use the query-style `/api/v1/link?location=` form for an empty location. The response returns canonical `location: ""`.

**Response (200):**
```json
{ "location": "docs", "slug": "bold-canvas" }
```

### Update Link

```
PATCH /api/v1/links/:location
PATCH /api/v1/link
```

**Auth:** Required

Use `PATCH /api/v1/links/__root__` to update the root link in path style, or `PATCH /api/v1/link` with `location` in the JSON body.

**Body:**
```json
{ "location": "docs", "slug": "new-slug" }
```

**Response (200):**
```json
{ "success": true }
```

### Delete Link

```
DELETE /api/v1/links/:location
DELETE /api/v1/link?location=docs
```

**Auth:** Required. Optional query param `?domain=example.com` for domain-scoped links. Use `DELETE /api/v1/links/__root__` to delete the root link in path style, or the query-style `/api/v1/link?location=` form for an empty location.

**Response (200):**
```json
{ "success": true }
```

---

## Domains

Agents can manage the full lifecycle with `drophere_register_domain`,
`drophere_list_domains`, `drophere_get_domain`, `drophere_refresh_domain`,
`drophere_detach_domain`, and `drophere_delete_domain`. These tools use the
same authenticated operations and return the same success and error fields as
the REST endpoints below. For one-time wildcard setup and automatic exact
children, use `drophere_connect_domain`, `drophere_list_connected_domains`,
`drophere_get_connected_domain`, `drophere_refresh_connected_domain`, and
`drophere_disconnect_domain`. Prefer `drophere_publish_to_connected_domain`
to register an exact child and route an existing artifact in one operation;
the low-level `drophere_register_domain` and link tools remain available.

### Connect a domain for automatic subdomains

Connect a registrable root domain once, then register exact one-label child
hostnames without making another DNS change. V1 rejects delegated subzones so
subzone control cannot monopolize the root owner's registrable-wide authority.
Existing and future exact DNS records remain under the DNS owner's control and
take precedence over the wildcard.

```
POST /api/v1/domain-connections
```

**Auth:** Required

**Body:**
```json
{ "domain": "example.com" }
```

`baseDomain` is accepted as an alias for `domain`.

Unlimited Pro accounts may hold up to 5 non-retired connected root
authorities. Creation and retry are serialized per account; retrying an
already-counted root remains available at the limit. A new sixth root returns
`409 CONNECTED_DOMAIN_LIMIT_REACHED`.

**Response (201):**
```json
{
  "id": "b38ab24c-76e3-4c16-b822-87bb8d350d58",
  "domain": "example.com",
  "base_domain": "example.com",
  "registrable_domain": "example.com",
  "state": "pending",
  "method": "manual",
  "ready": false,
  "txt_verified": false,
  "wildcard_verified": false,
  "child_count": 0,
  "dns_verified_at": null,
  "authority_valid_until": null,
  "dns_instructions": [
    {
      "type": "TXT",
      "name": "_drophere-connect.example.com",
      "value": "PUBLIC_VERIFICATION_TOKEN"
    },
    {
      "type": "CNAME",
      "name": "*.example.com",
      "value": "fallback.drophere.cc",
      "proxied": false
    }
  ],
  "last_error": "Waiting for the ownership TXT and DNS-only wildcard CNAME to propagate."
}
```

The public TXT token binds the external domain to the authenticated Drophere
account. The wildcard must be a DNS-only CNAME to the returned target. Drophere
checks a random, unclaimed hostname rather than relying on a literal wildcard
lookup. A foreign wildcard CNAME or an address-only wildcard produces
`state: "conflict"` and is never replaced automatically.

#### DNS provider setup

Copy the exact record names, public TXT token, and wildcard target returned by
Drophere. On Cloudflare, open **DNS → Records**, add the TXT with Name
`_drophere-connect`, add the CNAME with Name `*`, and set the CNAME to
**DNS only** (grey cloud) with TTL Auto. The orange-cloud Proxied setting hides
the required CNAME and produces a wildcard conflict. Then call
`POST /api/v1/domain-connections/:domain/refresh`.

Other providers use the same returned values, but may require either the short
record names or the complete names. Disable any proxy or CDN option for the
wildcard. Existing exact DNS records override the wildcard and do not need to
change. If a wildcard already exists, do not create a duplicate or replace it
blindly. Providers without wildcard CNAME support can use exact custom
hostnames instead.

Different accounts may hold pending candidates for the same registrable root;
an unproven candidate does not disrupt the serving owner. Activation is
serialized after both DNS proofs pass. A successful new proof retires the prior
authority and activates a new immutable connection ID and TXT token. Retired
rows remain as tombstones for old child foreign keys. Only one non-retired
active or disconnecting authority can exist. A fully serving standalone direct
child owned by another account blocks activation. Pending, failed, unbound,
deeper, and connected children tied to a retired, expired, or mismatched parent
cannot squat the authority.

### List connected domains

```
GET /api/v1/domain-connections
```

**Auth:** Required

**Response (200):**
```json
{
  "domain_connections": [
    {
      "domain": "example.com",
      "registrable_domain": "example.com",
      "state": "active",
      "ready": true,
      "txt_verified": true,
      "wildcard_verified": true,
      "dns_verified_at": "2026-07-25T06:00:00.000Z",
      "authority_valid_until": "2026-07-27T06:00:00.000Z",
      "child_count": 3,
      "live_child_count": 1,
      "provisioning_child_count": 1,
      "attention_child_count": 1,
      "access_role": "owner",
      "sharing": {
        "mode": "private",
        "email_domain": null,
        "eligible_email_domain": "example.com",
        "version": 0,
        "members": []
      }
    }
  ]
}
```

The list contains roots owned by the authenticated account plus active roots
shared with it. A shared member receives `access_role: "member"`, sees only
their own child count, and does not receive ownership tokens, DNS instructions,
DNS readback, observed records, or the selected-member list.

Child counts are explicit lifecycle classifications. `live_child_count`
requires the exact bound hostname, active TLS, and a currently valid parent.
`provisioning_child_count` includes only bound pending children that the
automatic refresh worker can safely advance. `attention_child_count` includes
everything else, including uncertain creates awaiting registration recovery,
failed or unbound rows, deletion work, and children whose parent authority is
not valid. It is not inferred as total minus live.

### Share a connected domain

```
PATCH /api/v1/domain-connections/:domain
```

**Auth:** Required; connected-domain owner only

**Body:**
```json
{
  "sharingMode": "email_domain",
  "memberEmails": [],
  "expectedSharingVersion": 0,
  "emailDomainConfirmation": "example.com"
}
```

`sharingMode` is:

- `private` — only the connector account and its agents;
- `selected` — the owner plus up to 50 existing Drophere accounts at the
  owner's exact non-consumer email domain;
- `email_domain` — every current or future verified Drophere account at the
  connector's exact non-consumer account email domain, for any connected root
  owned by that connector. DNS proves ownership of the shared root; Drophere
account verification establishes each member's email.

Before enabling `email_domain`, read the latest owner response, show the user
the full current-and-future audience, and obtain explicit confirmation. Send
the exact server-provided `sharing.eligible_email_domain` as
`emailDomainConfirmation`. The API rejects a missing or different value; do
not derive this value from browser storage, the connected root, or user input.
The field is `null` when account-domain sharing is unavailable.

The connector remains the owner of the root, exact provider hostnames,
namespace, quota usage, and cleanup. Agents inherit their authenticated user's
permissions. A member can create and manage only exact children and routes
they created, and may route only artifacts they own. The owner can manage or
delete every child and takes control of a route when editing it.

`expectedSharingVersion` is the last observed `sharing.version`. A stale value
returns `409 CONNECTED_DOMAIN_SHARING_CHANGED` with current state. Revoking
access immediately blocks new child and route mutations, but already-provisioned
sites keep serving until the owner removes them. Sharing is unavailable for
consumer email domains such as Gmail, and selected addresses must already be
verified Drophere accounts at the owner's exact account domain.

### Get or refresh a connected domain

```
GET  /api/v1/domain-connections/:domain
POST /api/v1/domain-connections/:domain/refresh
```

**Auth:** Required

Refresh performs authoritative TXT, CNAME, A, and AAAA readback through the
configured DNS-over-HTTPS resolver. It uses a two-minute fenced claim, persists
the observation, and returns the same connected-domain shape. Concurrent
refresh or disconnect operations return
`409 CONNECTED_DOMAIN_OPERATION_IN_PROGRESS`. Resolver failures return
`502 CONNECTED_DOMAIN_DNS_ERROR`. Successful proof renews the configured
authority lease (48 hours by default). A dedicated two-minute trigger
revalidates at most 6 connections in the 24-hour renewal window through the
same token/generation lease. Each row consumes four DNS-over-HTTPS requests and
up to three Neon HTTP requests; with the batch lookup, a full batch uses at
most 43 of the Workers Free 50-subrequest limit and allows about 4,320 renewal
attempts per day. Least-recently-checked rows run first,
then nearest expiry, so failures rotate behind unchecked due work while
remaining eligible for a later pre-expiry retry. The token fences mutation but
does not suspend otherwise fresh authority. An authoritative negative TXT or
wildcard result retires an active authority immediately. A resolver transport
failure records the attempt and clears the refresh claim for retry on a later
scheduled run, but never extends the last successful lease. Edge serving and REST/MCP
`serving_ready` both require a non-retired parent whose lease has not expired.

A separate odd-minute trigger atomically selects at most 1 exact connected
child with `FOR UPDATE SKIP LOCKED` and advances `last_checked_at` before any
external work. This rotates a failed attempt behind other due children and
prevents overlapping runs from selecting the same oldest row. Bound pending
hostnames use the authenticated refresh path. Expired `provisioning` or
`provisioning_uncertain` create leases use the protected idempotent registration
path, which re-proves the exact provider ID/nonce/parent binding before
persistence. Both paths retain their existing lifecycle and authority fences.
The more expensive registration-retry path sets the conservative batch ceiling
at 41 subrequests, below the Workers Free limit. No browser or agent polling is
required.

### Disconnect a connected domain

```
DELETE /api/v1/domain-connections/:domain
```

**Auth:** Required

**Response (200):**
```json
{
  "success": true,
  "domain": "example.com",
  "dns_records_unchanged": true,
  "already_disconnected": false
}
```

Every exact child registration must be removed first; otherwise the endpoint
returns `409 CONNECTED_DOMAIN_HAS_CHILDREN` with `child_count`. Disconnect uses
a fenced database claim and never deletes or changes external DNS records.
Repeating DELETE after a lost success response returns 200 with
`already_disconnected: true`.

Connected-domain errors use the standard `{ "error", "code" }` shape:

| HTTP | Code | Meaning |
|---|---|---|
| 400 | `DOMAIN_REQUIRED`, `INVALID_HOSTNAME`, `CONNECTED_DOMAIN_REQUIRES_REGISTRABLE_DOMAIN`, `CONNECTED_DOMAIN_CHILD_INVALID`, `DROPHERE_HOSTNAME_RESERVED` | Input is absent, malformed, unsupported, or outside the one-label/base-domain policy |
| 400 | `CONNECTED_DOMAIN_SHARING_MODE_INVALID`, `CONNECTED_DOMAIN_SHARING_VERSION_REQUIRED`, `CONNECTED_DOMAIN_SHARING_EMAIL_DOMAIN_UNSUPPORTED`, `CONNECTED_DOMAIN_SHARING_EMAIL_DOMAIN_CONFIRMATION_REQUIRED`, `CONNECTED_DOMAIN_MEMBERS_INVALID`, `CONNECTED_DOMAIN_MEMBER_EMAIL_DOMAIN_MISMATCH`, `CONNECTED_DOMAIN_MEMBER_ACCOUNT_NOT_FOUND` | Sharing input, audience confirmation, or account eligibility is invalid |
| 404 | `CONNECTED_DOMAIN_NOT_FOUND` | The authenticated owner has no matching connection |
| 409 | `CONNECTED_DOMAIN_LIMIT_REACHED` | The connector account already has 5 non-retired connected roots |
| 409 | `CONNECTED_DOMAIN_SHARING_CHANGED` | Sharing changed after the caller's last read; refresh and retry with the current version |
| 409 | `CONNECTED_DOMAIN_AUTHORITY_CONFLICT`, `CONNECTED_DOMAIN_AUTHORITY_EXPIRED`, `CONNECTED_DOMAIN_USE_CONNECTION`, `CONNECTED_DOMAIN_CHILD_REGISTRATION_CONFLICT` | Exact-host or connected-authority ownership conflicts, or an expired proof lease |
| 409 | `CONNECTED_DOMAIN_NOT_READY`, `CONNECTED_DOMAIN_WILDCARD_CONFLICT`, `CONNECTED_DOMAIN_CHILD_DNS_CONFLICT` | DNS proof is incomplete or points elsewhere |
| 409 | `CONNECTED_DOMAIN_OPERATION_IN_PROGRESS`, `CONNECTED_DOMAIN_REFRESH_SUPERSEDED`, `CONNECTED_DOMAIN_RETRY_REQUIRED`, `CONNECTED_DOMAIN_DISCONNECT_RETRY_REQUIRED`, `CONNECTED_DOMAIN_HAS_CHILDREN` | A fenced lifecycle operation must finish or be retried |
| 502 | `CONNECTED_DOMAIN_DNS_ERROR` | Authoritative DNS-over-HTTPS readback failed |
| 503 | `CONNECTED_DOMAINS_NOT_CONFIGURED` | Resolver or wildcard target configuration is missing |

### Publish an artifact to a connected-domain child

```
POST /api/v1/artifact/:slug/connected-domain
```

**Auth:** Required

**Body:**
```json
{
  "connectedDomain": "madridhome.cc",
  "label": "monthly-closing",
  "location": ""
}
```

This is the preferred idempotent operation after a root is connected. It
validates artifact ownership and current connected-domain access, registers
and provisions the exact child hostname, upserts the requested route, and
reads both records back before returning. Cloudflare's exact Custom Hostname
and certificate are internal provisioning details; the user does not visit
their DNS provider again. Shared-domain members may publish only their own
artifacts to children and routes they own.

**Response while TLS is provisioning (202):**
```json
{
  "domain": "monthly-closing.madridhome.cc",
  "connectedDomain": "madridhome.cc",
  "label": "monthly-closing",
  "location": "",
  "slug": "fair-ford",
  "siteUrl": "https://monthly-closing.madridhome.cc/",
  "operationState": "provisioning",
  "servingReady": false,
  "message": "Connected hostname is registered and routed. TLS is provisioning automatically; no DNS change is required."
}
```

The same response is `200` with `operationState: "live"` and
`servingReady: true` only after authoritative provider hostname and TLS state
are active. `operationState: "provisioning"` is returned only after durable
readback proves an exact provider ID and binding nonce in a scheduler-eligible
pending state.

If provider create may have committed but its response was lost, the route is
saved and the API truthfully returns `202` with
`operationState: "registration_retry"`, `automaticRetry: true`, and the
provisioning lease timestamp in `retryAfter`. The odd-minute worker retries the
same protected registration after that lease expires. Do not describe this
state as TLS provisioning or live. Persisted readback reconciliation is limited
to ambiguous provider-create responses, an active provisioning lease, or an
already-registered idempotent child. Deterministic registration failures such
as an exact DNS conflict are returned without changing the route. Rows that are
neither durably bound nor safe for scheduled registration retry return
`409 CONNECTED_DOMAIN_PUBLISH_ATTENTION_REQUIRED` with
`operationState: "attention_required"` and `servingReady: false`.

Do not report any 202 response as live. A 522 on an unregistered
wildcard child does not mean the connected root DNS is broken: inspect
`GET /api/v1/domain-connections/:domain`, then call this operation. Partial
route failures return the persisted child hostname plus a `domainRegistered`
boolean derived from durable exact-provider binding, the current operation and
retry metadata, and `retryable: true`; retrying the same request is safe.

### Add Custom Domain

```
POST /api/v1/domains
```

**Auth:** Required

**Body:**
```json
{ "domain": "docs.example.com" }
```

To create an exact child under an active connected domain:

```json
{
  "connectedDomain": "example.com",
  "domain": "alvaroiscool"
}
```

`domain` may be the single label or the fully qualified child hostname. A
connected child must be exactly one label below its base domain. Drophere
refreshes the parent DNS proof, requires the child to inherit the expected
wildcard CNAME, and creates an exact Cloudflare custom hostname using HTTP
validation. Provider completion is fenced on the still-active DNS-proven
parent; a lost fence first claims the still-current local attempt, then
performs provider-first cleanup. A superseded request cannot delete its
successor's provider hostname. A verified parent may convert a same-owner
standalone child, reparent a child whose old authority is retired or expired,
or reclaim a foreign direct child. When a superseded standalone or connected
child has a stored provider hostname ID, Drophere first leases the exact old
registration, proves the exact ID and hostname plus any available metadata,
and deletes it provider-first. A foreign standalone child whose authoritative
provider hostname and SSL statuses are active remains a conflict even when
local cached statuses are stale; a same-owner standalone child can be converted
without losing its links. Only confirmed deletion or authoritative `404` advances the atomic
reparent and new provider create; a timeout returns
`502 CONNECTED_DOMAIN_CHILD_CLEANUP_RETRY_REQUIRED` and preserves the old
fail-closed state for retry. Stale local `active` flags do not create authority.
Expired refresh and deletion claims are retired by the same locked conversion.
If Cloudflare reports a hostname bound to that exact
superseded Drophere nonce and, for a connected child, the immutable old parent
connection ID, Drophere deletes it provider-first and retries with the
connected binding. Fully serving, provider-verified foreign children
remain conflicts and are never taken over. Superseded cleanup claims have
expiring leases, so a stopped worker cannot strand the hostname. A same-owner
prior namespace remains durably fenced until the successor provider binding is
persisted. If the new parent authority is lost after provider cleanup, Drophere
clears the deleted binding and active statuses before returning. A same-owner
standalone keeps its namespace and links in that fail-closed state instead of
deleting them. A late same-owner superseded provider writeback
converts the preserved provider identity into local-only recovery identity
after cleaning its own provider record, so it cannot erase that fallback
before the successor is durable. Its response includes `registration_mode:
"connected_subdomain"`, `dns_managed_by_connection: true`, and
`dns_instructions: null`; no additional DNS change is required.

Unlimited Pro accounts may hold up to 20 exact custom hostname rows across
standalone registrations and connected children. Pending, failed, uncertain,
and shared-member-created children count until their row is deleted. Shared
children count against the connector account, not the member. Admission is
serialized per connector in the same transaction as insert or ownership
transfer. A provider-bound takeover reserves its destination slot before
external cleanup, and that in-progress reservation is included in quota usage.
Retries of an already-counted hostname remain available at or above the limit.
A new exact hostname over the limit returns
`409 CUSTOM_HOSTNAME_LIMIT_REACHED` before provider creation.

**Standalone response (201):**
```json
{
  "domain": "docs.example.com",
  "status": "pending",
  "ssl_status": "pending",
  "provider_status": "pending",
  "provider_ssl_status": "pending_validation",
  "provider_configured": true,
  "serving_ready": false,
  "registration_mode": "standalone",
  "connected_domain": null,
  "connected_domain_label": null,
  "dns_managed_by_connection": false,
  "dns_instructions": {
    "type": "CNAME",
    "name": "docs.example.com",
    "value": "fallback.drophere.cc",
    "note": "Point docs.example.com to fallback.drophere.cc."
  },
  "ownership_verification": {
    "type": "txt",
    "name": "_cf-custom-hostname.docs.example.com",
    "value": "..."
  },
  "ssl_validation_records": [],
  "verification_errors": [],
  "last_error": null,
  "last_checked_at": "2026-07-24T12:00:00.000Z"
}
```

**Connected-child response (201):**
```json
{
  "domain": "alvaroiscool.example.com",
  "status": "pending",
  "ssl_status": "pending",
  "provider_status": "pending",
  "provider_ssl_status": "pending_validation",
  "provider_configured": true,
  "serving_ready": false,
  "registration_mode": "connected_subdomain",
  "connected_domain": "example.com",
  "connected_domain_label": "alvaroiscool",
  "dns_managed_by_connection": true,
  "dns_instructions": null,
  "ownership_verification": null,
  "ssl_validation_records": [],
  "verification_errors": [],
  "last_error": null
}
```

Connected children request HTTP validation from Cloudflare, but
`ownership_verification` is provider-returned diagnostic data and may be
`null`, TXT-shaped, or HTTP-shaped. Treat `registration_mode`,
`dns_managed_by_connection`, and `dns_instructions` as the stable Drophere
discriminators.

Do not register `*.drophere.cc` names here. A request such as `drophelloworld.drophere.cc` returns `400` with `code: "DROPHERE_HOSTNAME_RESERVED"` and `suggestedSlug: "drophelloworld"`; create a persistent artifact with that `slug` instead.
New registrations reject Unicode and punycode IDNs. Read, refresh, detach, and
delete continue to accept ASCII punycode hostnames for lifecycle compatibility
with preexisting rows.

Registration calls Cloudflare for SaaS and persists the returned hostname,
certificate, ownership, and DCV state. When Cloudflare custom metadata is
available, a local nonce is mirrored there and must match before Drophere
adopts or deletes the provider record. Pay-as-you-go accounts without custom
metadata automatically use the exact Cloudflare hostname ID returned by the
successful create and persisted on the registration. Later reads and deletes
must match that stored ID and exact hostname; Drophere never adopts or deletes
a metadata-less record discovered only by name. Provisioning uses a short database lease: concurrent live
claims are rejected, while a crashed claim becomes safely retryable. Each claim
has a fencing token and captures the current applied refresh generation, so an expired
request cannot overwrite newer provisioning completion or newer verified
provider evidence. A request timeout does not prove that Cloudflare cancelled
the server-side create. Ambiguous outcomes remain `provisioning_uncertain`,
retain their registration claim, and reject deletion even after the lease
expires. A later retry claims the row first, then clears that uncertainty only
after an authoritative provider read proves the binding. Metadata-backed
registrations use hostname plus nonce. A metadata-less create whose successful
response is lost has no safe provider-ID proof and remains fail-closed for
operator cleanup rather than being adopted by hostname.
When an authoritative provider read explicitly reports that the Cloudflare
zone has no fallback origin, authenticated registration and refresh repair the
account-level setting to the environment-defined
`CF_CUSTOM_HOSTNAMES_CNAME_TARGET`, then re-read the same exact provider ID.
The repair target is never derived from the requested customer hostname.
If the exact provider ID is created but the database binding fence changes
before Drophere can persist it, Drophere deletes that exact provider record and
returns `409 CUSTOM_DOMAIN_PROVISIONING_RETRY_REQUIRED` with
`retryable: true`. Retry the same registration request; do not create or delete
a hostname directly at the provider. The same response is returned if authority
changes while Drophere clears an exact provider ID already proven absent; that
row remains `provisioning_uncertain` and immediately retryable.
A domain
does not serve until its bound provider record
exists and both local and raw provider hostname/SSL statuses are `active`.
Connected children additionally require their parent to remain active,
TXT/wildcard verified, and free of a disconnect claim on every edge read.
`serving_ready` applies that same parent-authority check in registration,
list, get, and refresh responses, including the equivalent MCP tools.
Apex domains require DNS-provider CNAME
flattening or Cloudflare's separate apex-proxying product; they are not
universally supported by an ALIAS record.

### List Domains

```
GET /api/v1/domains
```

**Auth:** Required

**Response (200):**
```json
{
  "domains": [
    {
      "domain": "docs.example.com",
      "status": "active",
      "ssl_status": "active",
      "serving_ready": true,
      "created_at": "2026-03-11T10:00:00.000Z",
      "links": [{ "location": "docs", "slug": "bold-canvas" }]
    }
  ]
}
```

### Get Domain

```
GET /api/v1/domains/:domain
```

**Auth:** Required

**Response (200):**
```json
{
  "domain": "docs.example.com",
  "status": "active",
  "ssl_status": "active",
  "serving_ready": true,
  "created_at": "2026-03-11T10:00:00.000Z"
}
```

### Refresh Domain Status

```
POST /api/v1/domains/:domain/refresh
```

**Auth:** Required

Reads the Cloudflare custom hostname, persists the provider readback, and
returns the same shape as Get Domain. Refresh does not rewrite cached link
snapshots, so it cannot resurrect a concurrently deleted or retargeted link.
Metadata-backed records require the registration nonce. Metadata-less records
require the exact provider hostname ID already persisted on the registration
and an exact hostname match. When no provider hostname ID is stored, hostname
search is discovery only; Drophere reads the discovered exact ID again and
requires matching custom metadata before persisting it.
Refresh takes an exclusive two-minute claim with a monotonic generation and
captures the registration's immutable namespace ID and binding nonce.
Concurrent refresh and deletion attempts return
`409 CUSTOM_DOMAIN_OPERATION_IN_PROGRESS`. Every success, terminal failure,
and transient-error writeback requires the exact refresh token and rejects a
domain already claimed for deletion. An expired refresh response therefore
cannot overwrite deletion state or a same-owner replacement registration.
Pending, unbound, or failed state is fail-closed and removes stale routing KV.
Provider or configuration failures return `502` or `503` with a stable error
code and remain visible in later authenticated reads.
Refresh returns `409 CUSTOM_DOMAIN_OPERATION_IN_PROGRESS` without contacting
Cloudflare while a provisioning token exists or the row is
`provisioning_uncertain`. Only `POST /api/v1/domains` can claim and reconcile
an uncertain create after its lease expires.

### Detach Local Domain Registration

```
POST /api/v1/domains/:domain/detach
```

**Auth:** Required

**Response (200):**
```json
{
  "success": true,
  "local_only": true,
  "provider_untouched": true
}
```

This recovery operation removes the domain registration, its local links, and
routing cache without creating, updating, or deleting any Cloudflare record.
It is available for a failed foreign binding and for authoritative absence
when no create outcome is uncertain. An expired `provisioning_uncertain` row is
preserved when provider lookup is absent; retry `POST /api/v1/domains` with the
same registration so Drophere can reconcile the exact binding. When the
provider record is discovered by hostname, Drophere performs an authoritative
read of that exact record before detaching. A live provisioning or refresh
claim returns `409 CUSTOM_DOMAIN_OPERATION_IN_PROGRESS`. If the provider record
still has this registration's binding proof—custom metadata, or the persisted
provider ID plus exact hostname—detach returns
`409 CUSTOM_DOMAIN_PROVIDER_BINDING_MATCHES`; use normal deletion so provider
cleanup happens first. Provider errors leave local state intact for retry.

### Delete Domain

```
DELETE /api/v1/domains/:domain
```

**Auth:** Required

**Response (200):**
```json
{ "success": true }
```

For a legacy registration without a verified provider binding, the response is:

```json
{
  "success": true,
  "provider_cleanup_skipped": true
}
```

`provider_cleanup_skipped: true` means Drophere removed only its local
registration and routes. Drophere did not prove or delete a provider hostname
or its certificates. An operator must verify and remove any remaining provider
state; clients must never describe this response as confirmed provider
deletion.

Repeating DELETE after the local row is already absent returns:

```json
{ "success": true, "already_deleted": true }
```

This retry is idempotent, but it cannot prove the outcome of an earlier provider
operation. Clients must treat provider cleanup as unconfirmed and require an
operator check rather than claiming that the provider hostname or certificates
were deleted.

For a verified binding, Drophere removes the custom hostname and its
certificates at Cloudflare before deleting local links, database state, and KV.
If provider deletion fails, local ownership and routing state remain available
for a safe retry. Metadata-backed records require the registration nonce;
metadata-less records require the persisted provider ID plus exact hostname.
When the row has no stored provider hostname ID, hostname search is discovery
only: Drophere reads the discovered exact ID again and requires matching custom
metadata before sending the delete request.
If that binding no longer matches, Drophere marks the local domain failed and
purges routing KV without deleting the foreign provider record.
Deletion claims block new domain-link writes and provider refreshes while the
provider call is in progress. A live refresh claim blocks deletion. After
provider deletion, local links and the domain row are removed atomically,
preventing orphan routes from reappearing after re-registration.
Deletion returns `409 CUSTOM_DOMAIN_OPERATION_IN_PROGRESS` while a live
provisioning lease exists or while a create outcome remains
`provisioning_uncertain`. Provider request timeouts do not imply server-side
cancellation. After the lease expires, retry provisioning to reconcile the
exact provider binding; deletion becomes available only after that
uncertainty is cleared.
Domain routing cache is bound to the registration's immutable namespace ID and
provider nonce; legacy or mismatched snapshots fail closed and are invalidated.
Repeated deletes succeed; KV cleanup after the database deletion is best effort.

---

## Feedback

### Submit Feedback

Submit feedback about drophere. No authentication required.

```
POST /api/v1/feedback
```

**Auth:** None

**Body:**
```json
{
  "message": "upload URL expired before upload finished",
  "slug": "bold-canvas",
  "source": "skill"
}
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `message` | `string` | Yes | 1-2000 characters |
| `slug` | `string` | No | Related artifact slug (max 100 chars) |
| `source` | `string` | No | Where feedback came from, e.g. `"skill"`, `"api"`, `"manual"` (max 100 chars) |

**Response (201):**
```json
{ "received": true }
```

**Rate limit:** 10 per hour per IP.

---

## Slack Webhooks

These endpoints are called by Slack, not by regular API clients. Requests must include a valid Slack signature.

```
POST /api/slack/events
POST /api/slack/interact
```

`/api/slack/events` handles Slack URL verification, app mentions, and DM/group-DM message events. `/api/slack/interact` handles the message shortcut callback.

New Slack uploads expire after 30 days. Signed mentions and shortcuts share ten operations per user per hour and 100 per workspace per day. Each workspace can reserve 500 files and 1 GiB over the 37-day retention and cleanup window. Slack-hosted artifacts are anonymous. By default they are restricted to the workspace's configured email domains; a `--public` mention option can publish without that restriction.

---

## Key-Value Store

Per-artifact key-value storage, accessible from the artifact's own origin. No authentication required — designed for public read/write from hosted apps (e.g., game leaderboards).

Store data belongs to the artifact itself, not its reusable slug. Deleting an artifact and later creating another with the same slug does not transfer the deleted artifact's keys. Artifacts created before this isolation was introduced retain access to their existing keys.

All endpoints served from the artifact's subdomain: `{slug}.drophere.cc/_api/store/`. Also works via handles and custom domains.

### Get Value

```
GET /_api/store/:key
```

**Response (200):**
```json
{
  "value": [{ "name": "Alice", "score": 100 }],
  "metadata": { "updatedAt": "2026-03-13T10:00:00.000Z" }
}
```

**Errors:**
| Status | Code | Description |
|--------|------|-------------|
| 404 | `KEY_NOT_FOUND` | Key does not exist |
| 429 | `RATE_LIMITED` | Rate limit exceeded (300 reads/min per IP per artifact) |

### Put Value

```
PUT /_api/store/:key
Content-Type: application/json

[{ "name": "Alice", "score": 100 }]
```

Body must be valid JSON. The Worker stops reading on overflow at 100 KiB. Each Store allows up to 128 keys and 8 MiB of JSON, including writes through MCP. Replacements count the byte difference. Deletion and expiry release capacity. Service-wide limits are 100,000 writes and 1 GiB of submitted values per day. Exceeding a quota returns 429 (STORE_QUOTA_EXCEEDED). Retry a 503 (RETRY_WRITE) later.

**Response (200):**
```json
{ "ok": true, "key": "leaderboard" }
```

**Errors:**
| Status | Code | Description |
|--------|------|-------------|
| 400 | `INVALID_KEY` | Key fails validation |
| 400 | `VALUE_TOO_LARGE` | Body exceeds 100KB |
| 400 | `INVALID_JSON` | Body is not valid JSON |
| 400 | `INVALID_CONTENT_TYPE` | Missing `Content-Type: application/json` |
| 429 | `RATE_LIMITED` | Rate limit exceeded (30 writes/min per IP per artifact) |

### Delete Value

```
DELETE /_api/store/:key
```

**Response (200):**
```json
{ "ok": true }
```

**Errors:**
| Status | Code | Description |
|--------|------|-------------|
| 404 | `KEY_NOT_FOUND` | Key does not exist |
| 429 | `RATE_LIMITED` | Rate limit exceeded (30 writes/min) |

### List Keys

```
GET /_api/store
```

Optional query parameter: `?cursor=...` for pagination.

**Response (200):**
```json
{
  "keys": [
    { "name": "leaderboard", "metadata": { "updatedAt": "2026-03-13T10:00:00.000Z" } }
  ],
  "cursor": null
}
```

Returns up to 1000 keys. Rate-limited at the write tier (30/min).

### Key Validation

Keys must match: `^[a-zA-Z0-9._-:/]{1,480}$`

Valid: `score`, `game.level-1_data`, `leaderboard/level:1`
Invalid: empty string, spaces, `../etc/passwd`, unicode, `<script>`, keys > 480 chars

### CORS

All store responses include:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

`OPTIONS` requests return 204 with CORS headers (preflight support).

---

## MCP Server

drophere.cc exposes a native Model Context Protocol server at:

```
https://drophere.cc/mcp
https://drophere.cc/mcp/<apiKey>
```

Use the bearer-header form when the client supports custom headers:

```json
{
  "mcpServers": {
    "drophere": {
      "url": "https://drophere.cc/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

The path-token form is available for clients that cannot set headers. Treat that URL as a secret.

### MCP Publishing

For small static/text artifacts, prefer `drophere_publish_artifact`. It accepts file content strings (`path`, `contentText` or `content`, `contentType`) and computes byte sizes internally, so clients do not need to pre-count bytes or base64 each file. `drophere_create_static_site` remains available as a compatibility alias for the same one-shot flow. Successful one-shot responses include `shareable: true`, a canonical `artifact` summary, `nextActions`, `entrypointUrl`, `hasIndexHtml`, and `htmlDetected`.

Use `drophere_create_artifact` / `drophere_update_artifact` for large files, binary files, or incremental deploys. Their responses distinguish:

Pass an explicit `client_request_id` on create and update mutations when a request may be retried. Drophere commits that key with the artifact or version in PostgreSQL, so the same key and request body recover the committed result even when the short-lived KV retry cache is unavailable.

- `mcpUploads` — call `drophere_upload_file` with the listed args. Use `contentText` for text files or `contentBase64` for exact bytes.
- `directHttpUploads` — direct HTTP `PUT` fallback for clients that can upload raw bytes.
- `nextStep` — concise instruction for the client path to follow.
- `siteUrlStatus: "pending_until_finalize"` and `doNotShareUntilFinalized: true` — the returned URL is reserved but not live until publish/finalize succeeds.
- `shareable` — the simplest readiness signal for whether the URL can be returned to the user.
- `operationState` — `pending_upload`, `ready_to_finalize`, `saved`, or `active`.
- `nextRecommendedAction` / `nextActions` — tool names and args for the next safe MCP step.
- `cleanup` — a `drophere_discard_pending_version` recipe for unwanted pending manifests. Pass both the artifact `slug` and the exact pending `versionId` from the read/create response; stale version IDs are rejected and cannot discard a newer upload.

Call `drophere_get_artifact` to inspect a pending version before publishing. Its `pendingVersion.files[]` entries include `manifestBytes`, `uploadedBytes`, `uploaded`, `sizeMatches`, and `ready`; `pendingVersion.readyToFinalize` flips true when the version can be published.

After publishing, use `drophere_list_files` to inspect the live manifest and `drophere_get_file` to read back deployed content. `drophere_get_file` returns `contentText` for UTF-8 text files and `contentBase64` for binary files, truncating large files in the tool response.

Status fields are intentionally distinct: `status` is the artifact row lifecycle, `operationState` is the MCP workflow state, and `siteUrlStatus` is public serving readiness.

After uploading every required file, call `drophere_publish_uploaded_version`.
`drophere_finalize_artifact` remains available as the compatibility name. For a
review-first release, call `drophere_save_uploaded_version`, inspect version
history, then call `drophere_deploy_saved_version` with the observed
`expectedCurrentVersionId`. The same deploy tool rolls back to older saved
versions.

For a bad pending version, update with a corrected manifest or call `drophere_discard_pending_version` with the exact observed `slug` and pending `versionId`. A stale version ID is rejected. If the artifact has saved versions but no live version, discard preserves those saved versions and removes only the expected pending upload. Delete the whole artifact only when removal is intended.

### MCP Tools

| Area | Tools |
|------|-------|
| Search/read | `drophere_search`, `drophere_fetch`, `drophere_list_artifacts`, `drophere_get_artifact`, `drophere_list_artifact_versions`, `drophere_list_files`, `drophere_get_file`, `drophere_get_artifact_access` |
| Library | `drophere_list_library_items`, `drophere_update_library_item`, `drophere_create_library_collection`, `drophere_list_library_collections`, `drophere_add_library_item_to_collection`, `drophere_suggest_library_routes`, `drophere_find_related_library_items` |
| Artifact write | `drophere_publish_artifact`, `drophere_create_static_site`, `drophere_create_artifact`, `drophere_update_artifact`, `drophere_publish_uploaded_version`, `drophere_save_uploaded_version`, `drophere_deploy_saved_version`, `drophere_finalize_artifact`, `drophere_claim_artifact`, `drophere_duplicate_artifact`, `drophere_refresh_uploads`, `drophere_update_artifact_metadata`, `drophere_discard_pending_version`, `drophere_delete_artifact` |
| Tags | `drophere_get_artifact_tags`, `drophere_set_artifact_tags`, `drophere_list_tags` |
| Edit grants | `drophere_create_edit_grant`, `drophere_list_edit_grants`, `drophere_revoke_edit_grant` |
| Editors | `drophere_add_editor`, `drophere_list_editors`, `drophere_remove_editor` |
| Upload | `drophere_upload_file` |
| Access | `drophere_set_artifact_access`, `drophere_set_artifact_password`, `drophere_unset_artifact_password` |
| Collaboration | `drophere_set_collaboration`, `drophere_list_comments`, `drophere_add_comment`, `drophere_update_comment`, `drophere_delete_comment` |
| Handles/links | `drophere_set_handle`, `drophere_get_handle`, `drophere_delete_handle`, `drophere_set_link`, `drophere_get_link`, `drophere_list_links`, `drophere_delete_link` |
| Custom domains | `drophere_publish_to_connected_domain`, `drophere_register_domain`, `drophere_list_domains`, `drophere_get_domain`, `drophere_refresh_domain`, `drophere_detach_domain`, `drophere_delete_domain` |
| Variables | `drophere_set_variable`, `drophere_list_variables`, `drophere_delete_variable` |
| KV store | `drophere_kv_get`, `drophere_kv_set`, `drophere_kv_list`, `drophere_kv_delete` |

API-key rotation is deliberately not exposed via MCP.

---

## Visit Counters

Artifacts expose same-origin visit counts for public display and an owner API for dashboards.

### Embeddable Script

```html
<p><span data-drophere-visits="total">0</span> visits</p>
<p><span data-drophere-visits="today">0</span> today</p>
<script src="https://drophere.cc/c/visits.js" defer></script>
```

The script fetches `/_drophere/visits` from the artifact host and fills matching elements. Metrics: `total`, `today`, `last7d`, `unique7d`.

### Same-Origin Endpoint

```
GET /_drophere/visits
```

Inherits the artifact's password and email access gates.

**Response (200):**
```json
{
  "total": 12483,
  "today": 142,
  "last7d": 1109,
  "unique7d": 734
}
```

### Owner API

```
GET /api/v1/artifact/:slug/visits
```

**Auth:** Required (must own the artifact)

Returns the same JSON shape as `/_drophere/visits`.

---

## Download as Markdown

Artifact HTML can opt into agent-friendly Markdown downloads. This is off by default.

Enable at create time:

```json
{
  "files": [...],
  "viewer": { "markdownDownload": true }
}
```

Enable later:

```json
{
  "viewerMetadata": { "markdownDownload": true }
}
```

When enabled, append `?format=md` to any artifact HTML path:

```
GET https://bold-canvas.drophere.cc/?format=md
GET https://bold-canvas.drophere.cc/docs/guide.html?format=md
```

Markdown sources (`.md`, `.markdown`, or `text/markdown`) are served verbatim with attachment headers. HTML sources are converted best-effort.

Limits and errors:

| Status | Meaning |
|--------|---------|
| 404 | `markdownDownload` is not enabled or the source file does not exist |
| 413 | HTML input exceeds 2 MB |
| 415 | Source is neither HTML nor Markdown |
| 429 | Conversion rate limit exceeded (30/min/IP/slug) |

---

## Error Format

Errors always include a human-readable `error` string. Feature-specific errors may also include a stable machine-readable `code` and additional `details`.

```json
{
  "error": "Human-readable error message",
  "code": "OPTIONAL_STABLE_MACHINE_READABLE_CODE",
  "details": "Optional additional context"
}
```

## Common Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad request (invalid input) |
| 401 | Authentication required or invalid |
| 403 | Forbidden (wrong owner / invalid claim token) |
| 404 | Resource not found |
| 409 | Conflict (duplicate slug, handle, etc.) |
| 410 | Gone (artifact expired) |
| 413 | Upload too large (file or artifact size limit exceeded) |
| 429 | Rate limit exceeded |
| 503 | Service temporarily unavailable |

## Content Serving

Artifacts are served at `https://{slug}.drophere.cc/`. The edge worker handles:

- **Direct slug access:** `{slug}.drophere.cc` serves the artifact
- **Handle routing:** `{handle}.drophere.cc/{location}` resolves via links
- **Custom domains:** `{domain}/{location}` resolves via links
- **Auto-viewer:** If no `index.html`, renders a rich preview (image viewer, gallery, PDF viewer, code viewer, etc.)
- **index.html:** If present, served as the entry point for the site
- **SPA routing:** When `spaMode: true` is set in viewer metadata, unmatched paths serve `index.html` instead of 404 — enabling React, Vue, SvelteKit, and other SPA frameworks. Static assets are still served normally.
- **Artifact icons:** Conventional root icon files are served from the artifact manifest before the Drophere brand fallback
- **Proxy routes:** Requests to `/_proxy/*` are forwarded to upstream APIs per `.drophere/proxy.json` manifest
- **Password protection:** Password-protected artifacts show a password form before serving any content

### Artifact Favicons and App Icons

To give an artifact its own browser-tab or app icon, include one or more of
these files at the artifact root. They are available to every artifact; no paid
plan or metadata setting is required.

| Manifest path | Content type |
|---------------|--------------|
| `favicon.ico` | `image/x-icon` |
| `favicon.svg` | `image/svg+xml` |
| `apple-touch-icon.png` | `image/png` |
| `site.webmanifest` | `application/manifest+json` |

Add each icon to the create or update manifest with the exact path and content
type, then upload and finalize it like any other artifact file. For a direct
artifact subdomain or an artifact linked at its hostname root, use root-absolute
links:

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
```

For an artifact mounted at a non-root handle or custom-domain location, include
the route prefix instead. For example, a site at `/portfolio/` should link to
`/portfolio/favicon.svg`, or use the relative URL `favicon.svg` from that
trailing-slash page. A root-absolute `/favicon.svg` always addresses the
namespace root, not the artifact mounted below `/portfolio`.

Browsers can discover conventional icon paths automatically when the artifact
is mounted at the hostname root. Non-root mounts need explicit route-prefixed
or relative links. Direct, handle, and custom-domain requests all pass through
normal password, access, and expiry gates. A missing conventional host-root
file falls back to Drophere's branded asset. SPA mode never uses `index.html`
as the fallback for a missing conventional icon path.
