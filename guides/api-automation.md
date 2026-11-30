# Guide 22 — Automating Devin through the API

**Goal:** create, steer, and observe Devin sessions from code — provision a least-privilege service user, drive the v3 REST API, manage org knowledge, and schedule recurring sessions.
**Level:** intermediate · **Time:** ~40 minutes to first scripted session
**Source:** [API reference](https://docs.devin.ai/api-reference/overview) + [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) + [Common flows](https://docs.devin.ai/api-reference/common-flows) · official docs verified November 30, 2026

> **Evidence status:** source-backed operating guide from official documentation. Every endpoint below is quoted from the v3 API reference; run costs are your plan's normal session ACUs.

## When to use it

Use the API when the caller is a *system*, not a person:

- **Fleet automation** — a scheduler or queue that opens sessions on events your integrations don't cover (Guide 6 covers built-in triggers; the API covers everything else).
- **External orchestration** — your own tooling decides what runs, when, and with what prompt; Devin is the execution layer (the V2EX operator's Devin-over-CLIs pattern, in reverse).
- **Resource-as-code** — knowledge notes, automations, and secrets provisioned by script across orgs instead of clicked through the UI.
- **Session analytics** — pull session status, messages, and attachments into your own dashboards.

Do **not** use it when an automation (Guide 6) or a Bot (Guides 1–4) already covers the trigger — the API is the layer of last resort, and every session it opens bills like a manual one.

## The mental model

```text
service user (API identity, Member role)
        ↓
cog_ API key  +  org id
        ↓
v3 REST calls  →  sessions / messages / knowledge / automations
        ↓
sessions run exactly like UI-started ones — same ACUs, same workspace
```

A service user is a non-human org member with an API key. Its sessions appear in the org like anyone else's; attribution defaults to the service user unless you impersonate a real user (Admin only).

## Step 1 — Provision a least-privilege service user

In **Settings → Devin API → Service users**:

1. **Provision service user** with a descriptive name (`ci-pipeline`, `monitoring-bot`).
2. Pick the role — there are no per-permission checkboxes, only roles:
   - **Member** — create/manage sessions and most org resources (knowledge, secrets). *Use this for almost everything.*
   - **Admin** — adds org settings, membership, and `ImpersonateOrgSessions`. Only when you must manage settings or attribute sessions to real users.
3. **Expiration** defaults to 30 days (7 / 90 / Never where allowed). A shorter expiration bounds how long a leaked key stays useful — prefer 30 or 90 and calendar the rotation.

Copy the `cog_…` key immediately — it is shown once. Store it as an env var or in your secrets manager; never in the repo.

## Step 2 — First session

```bash
export DEVIN_API_KEY="cog_your_key_here"
export DEVIN_ORG_ID="your_org_id"   # top of Settings → Devin API

curl -X POST "https://api.devin.ai/v3/organizations/$DEVIN_ORG_ID/sessions" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Create a simple Python script that prints Hello World"}'
```

The response carries `session_id` and a `url` you can open in the web app — the session is real, visible, and billable like any other.

```bash
# Steer it
curl -X POST ".../sessions/$SESSION_ID/messages" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Please also add unit tests"}'
```

## Step 3 — Poll and retrieve output

Poll `GET .../sessions/$SESSION_ID` until `status` reaches `exit`, `error`, or `suspended`. For produced files, list `GET .../sessions/$SESSION_ID/attachments`, then download each via the attachment endpoint — it returns a `307` to a short-lived URL:

```bash
curl -L ".../organizations/$DEVIN_ORG_ID/attachments/$ATTACHMENT_ID/$ENCODED_NAME" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -o "$ATTACHMENT_NAME"
```

The `url` field in the attachment listing is a *web-app* URL — it needs a browser sign-in, not your API key. The download endpoint is the scriptable path.

## Step 4 — Knowledge and context as code

```bash
curl -X POST ".../organizations/$DEVIN_ORG_ID/knowledge/notes" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -H "Content-Type: application/json" \
  -d '{"name": "Coding standards", "trigger": "When writing code",
       "body": "Use TypeScript strict mode. Run lint before committing."}'
```

Notes support list/get/update/delete — treat them like infrastructure: version them in a repo, apply them via CI. This is how fleets keep conventions synchronized without hand-editing every org.

## Step 5 — Recurring sessions via automations

The API path for cron is the **automations** endpoint with a `schedule:recurring` trigger taking an iCalendar `RRULE` (evaluated in UTC):

```bash
# Weekdays 13:00 UTC ≈ 9 AM Eastern (DST)
'{"trigger": "schedule:recurring", "rrule": "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=13;BYMINUTE=0", ...}'
```

Requires the `ManageOrgAutomations` permission (Member does not have it — this one needs Admin or a custom enterprise role).

## The deprecated surface — do not build on it

| Endpoint | Status | Use instead |
| --- | --- | --- |
| `POST /playbooks` | `410` on accounts created after Oct 24, 2026 with no playbooks; writes migrate to Skills | [Skills](skills-and-plugins.md) |
| `POST /schedules` | `403` since Sep 24, 2026 on migrated orgs | `/automations` with `schedule:recurring` |
| Attachment `url` field | web-app sign-in required | `GET /attachments/{id}/{name}` download endpoint |

## Session attribution

API-created sessions belong to the service user — they will not appear in your personal session list. To run as a real user, pass `"create_as_user_id": "user_…"` in the create body; it needs the Admin role's `ImpersonateOrgSessions` permission. Audit trail note: impersonated sessions are still traceable to the service user that created them.

## The SDK alternative

For TypeScript, prefer the official **`@cognition-ai/sdk`** (beta): one `createDevin` session API that drives both cloud and local CLI sessions, plus a typed `devin.api` REST client — you get types and retries instead of hand-rolled fetch. Companion packages exist for Cloudflare Agents and AI SDK integrations. The REST layer in this guide is what the SDK wraps; know both.

## Verify it

- [ ] Service user exists with **Member** role and an expiration ≤90 days
- [ ] `GET /v3/self` returns your service user identity
- [ ] A script-created session appears in the org's session list and returns `status`
- [ ] A follow-up API message lands in the same session (visible in the web app)
- [ ] An attachment downloads via the `307` endpoint, not the `url` field
- [ ] The `cog_` key is in a secrets manager, not a repo or CI log

## Pitfalls

- **Defaulting to Admin.** Member covers sessions + knowledge + secrets. Admin adds org settings and impersonation — a bigger blast radius for a leaked key.
- **Ignoring expiration.** The key silently dies at 30 days by default; production cron jobs that don't calendar rotation will fail on a random Tuesday.
- **Using the attachment `url`.** It 401s/redirects to sign-in for API keys — only the download endpoint works headlessly.
- **Building on `/playbooks` or `/schedules`.** Both are deprecated surfaces returning `410`/`403` on modern orgs.
- **Expecting sessions in your own list.** They belong to the service user; use `create_as_user_id` (Admin) if a human needs to see them as theirs.
- **Treating the API as free orchestration.** Every session it opens is a full Devin session on your plan — a buggy retry loop can burn a weekly quota unattended.

## Knowledge check

1. Why prefer Member over Admin for a CI service user? *(Member can create sessions and manage resources — Admin adds org settings and user impersonation, which widens what a leaked key can do for zero benefit in CI.)*
2. Your cron job worked for a month then started returning 401s. First suspect? *(Service-user key expiration — default is 30 days.)*
3. Why does downloading `attachment.url` with your API key fail? *(That URL requires a web-app session, not Bearer auth — the `GET /attachments/{id}/{name}` endpoint exists for scripts and redirects 307 to a signed URL.)*
4. When is the API the wrong tool? *(When a built-in trigger exists — automations and Bots already cover schedules, Slack/GitHub/Linear events, and ongoing ownership; the API is for everything else.)*

## Sources

- [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) — service users, roles, first session
- [Common flows](https://docs.devin.ai/api-reference/common-flows) — auth → session → attachments → knowledge → automations, with Python
- [API overview](https://docs.devin.ai/api-reference/overview) — session attribution and `create_as_user_id`
- [Automations endpoint](https://docs.devin.ai/api-reference/v3/automations/post-organizations-automations) — `schedule:recurring` + RRULE semantics
- [API release notes](https://docs.devin.ai/api-reference/release-notes) — `/schedules` and `/playbooks` deprecation dates
- [@cognition-ai/sdk](https://docs.devin.ai/sdk) — official TypeScript SDK (beta) wrapping this surface

## Changelog

- 2026-11-30 — Initial guide from official API documentation (v3). Independent reproduction evidence pending; the curl paths are quoted verbatim from the docs.
