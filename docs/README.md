# Stytch Migration

Reads Stytch B2C users, one page at a time, and prepares them for import into Gate.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)
9. [Where to go next](#9-where-to-go-next)

## 1. Quick start

There is no SDK code example. Send each request as an HTTP `POST` with a JSON body and `Authorization: Bearer <operator-token>` to `<gateway-url>/@<project-slug>/extensions/stytch-migration/v1<path>`, in this order.

| Step | Path | Body | Then |
|---|---|---|---|
| 1 | `/runs/start` | `{}` | Keep the `run_id` of the answer. |
| 2 | `/runs/step` | `{ "run_id": "<run-id>" }` | Repeat until the answer says `done`. |
| 3 | `/runs/platform-register` | `{ "run_id": "<run-id>" }` | Registers the run with the platform. |
| 4 | `/runs/platform-sync` | `{ "run_id": "<run-id>" }` | Repeat until the answer says `done`. |
| 5 | `/runs/platform-status` | `{ "run_id": "<run-id>" }` | Reads the counts. |
| 6 | `/runs/finish` | `{ "run_id": "<run-id>", "outcome": "completed" }` | Ends the run. |

Starting a run:

```sh
curl -X POST "$GATEWAY_URL/@$PROJECT_SLUG/extensions/stytch-migration/v1/runs/start" \
  -H "Authorization: Bearer $OPERATOR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{}'
```

One curl example for each route you call: [`/runs/start`](snippets/illustrative/runs_start.sh), [`/runs/step`](snippets/illustrative/runs_step.sh), [`/runs/status`](snippets/illustrative/runs_status.sh), [`/runs/finish`](snippets/illustrative/runs_finish.sh), [`/runs/platform-register`](snippets/illustrative/runs_platform_register.sh), [`/runs/platform-sync`](snippets/illustrative/runs_platform_sync.sh), [`/runs/platform-status`](snippets/illustrative/runs_platform_status.sh). Their variables are listed under [Placeholders](#8-placeholders).

## 2. What it does and does not do

- Extracts Stytch users (id, primary email and status) and records any user that cannot be translated as an inconsistency.
- Registers the run with the platform and sends it the id and email of each extracted user, so the platform can do the import.
- Stytch is passwordless first. The user search returns no password hash, so this extension offers no hash import. Migrated users continue to sign in without a password until you ask them to set one.
- Stytch B2B organizations and members are not migrated. Only the consumer (B2C) API is read.

### Routes

All routes take a JSON `POST` body and are served by one function, `bff`.

| Route | What it does |
|---|---|
| `/runs/start` | Starts a run. The body takes no `password_handling`. |
| `/runs/step` | Extracts one page of the source. Call it again until the answer says `done`. |
| `/runs/status` | Reads a run: phase, counts and expiry. |
| `/runs/finish` | Ends a run as `completed` or `failed` and sets the seven-day expiry. |
| `/runs/platform-register` | Registers the run with the platform. It never registers twice. |
| `/runs/platform-sync` | Sends the ids and emails of the extracted users to the platform, 200 per call. |
| `/runs/platform-status` | Reads the platform side of a run: counts only. |
| `/runs/purge-expired` | Deletes expired runs and their rows. Called only by the platform's daily `purge-expired-runs` schedule. |

`/runs/step`, `/runs/status`, `/runs/finish` and the three platform routes take `run_id`. `/runs/finish` also takes `outcome` (`completed` or `failed`) and an optional `reason`. A `completed` outcome needs a run whose phase is `translated`.

## 3. Requirements

- A credential role named `stytch-api` (shape `http_basic`), bound to your Stytch project id and secret.
- The host `api.stytch.com` (the live environment). The extension never holds or sees the credential.
- A project with the extension installed and consent given for the permissions in section 4.
- A token the gateway accepts for the extension's routes.
- The runtime: one sandbox function, `bff`, on `bun`, with runtime tier `wasm`.

## 4. Install and configure

Bind the credential in section 3 to the role `stytch-api`.

### Permissions

`egress authenticated_send` on `stytch-api`, and read and write access to the extension's own tables.

### Settings

None. Feature flags (project scope, on by default unless noted): `enable_shadow_mode`, `enable_passkey_migration`, `enable_totp_migration`, `enable_sso_migration`, and `enable_b2b_mode` (off).

The manifest declares one schedule, `purge-expired-runs`, which runs daily.

## 5. Troubleshooting

A failed call answers with an HTTP status and `{ "error": { "code": "<CODE>" } }`. The answer carries no vendor message.

| You see | Cause | Fix |
|---|---|---|
| 400 `STYTCH_MIGRATION_VALIDATION_ERROR` | A body field is missing or not valid. Sending `password_handling` to `/runs/start` is one case. | Send the body shown in section 1. |
| 404 `STYTCH_MIGRATION_RUN_NOT_FOUND` | No run has that `run_id`. Expired runs are deleted. | Start a new run. |
| 409 `STYTCH_MIGRATION_RUN_STATE_INVALID` | The run is not in a phase that allows the call. | Read `/runs/status` and follow the order in section 1. |
| 401 `STYTCH_MIGRATION_SECRET_INVALID` | Stytch refuses the credential (401 or 403). | Bind a valid project id and secret to `stytch-api`. |
| 429 `STYTCH_MIGRATION_RATE_LIMIT` | Stytch rate limit. | Wait, then call `/runs/step` again. |
| 502 `STYTCH_MIGRATION_API_ERROR` | Stytch answers another non-success status or an unreadable body. | Call `/runs/step` again. |
| 503 `STYTCH_MIGRATION_CREDENTIAL_BROKER_UNAVAILABLE` | The request carried no platform context for the authenticated send. No request was made. | Call the route through the gateway. |
| 409 `STYTCH_MIGRATION_PLATFORM_REFUSED` | The platform refused the request. | A refused registration writes nothing at the platform and can be sent again once the cause is fixed. |
| 502 `STYTCH_MIGRATION_PLATFORM_UNAVAILABLE` | The platform did not answer. | Send the call again. |
| 409 `STYTCH_MIGRATION_NEEDS_OPERATOR` | The outcome of a registration is unknown. The run is never registered again. | An operator checks whether the platform has the run. |
| 500 `STYTCH_MIGRATION_INTERNAL_ERROR` | An unexpected failure. | Read `/runs/status`, then retry the call. |

## 6. What it stores and where it sends data

Tables: `stytch_migration_runs`, `stytch_extracted_users`, `stytch_inconsistencies`.

- `stytch_extracted_users` holds the Stytch user id, primary email and status. It is keyed by email for erasure.
- `stytch_inconsistencies` holds the user id, email, the field in question and a severity. It is keyed by email.
- `stytch_migration_runs` holds no personal data.

A run ends `completed` or `failed`. Seven days later the schedule deletes it and its rows. A run that is never finished is deleted when its 30-day ceiling passes.

Emails are stored trimmed and lower-cased. A user that cannot be translated and has no email is counted and gets no inconsistency row.

**Outbound.** Source requests go through the platform's authenticated send to `api.stytch.com`, under the role `stytch-api`. The extension sends the platform the run's password handling and credential role at registration, then the id and email of each extracted user, on the project's `auth-migrations` routes.

## 7. Limits

| Limit | Value |
|---|---|
| Source page per `/runs/step` | 200 users |
| Users per `/runs/platform-sync` call | 200 |
| Finished run kept | 7 days |
| Unfinished run kept | 30 days |
| Expired runs deleted per purge | at most 1000 |
| `reason` on `/runs/finish` | 1 to 64 characters from `A-Z`, `0-9` and `_` |

## 8. Placeholders

| Placeholder | Meaning |
|---|---|
| `<gateway-url>` | The base URL of the project's gateway. |
| `<project-slug>` | The project's slug. |
| `<operator-token>` | A token the gateway accepts for the extension's routes. |
| `<path>` | A route path from section 2. |
| `<run-id>` | The `run_id` that `/runs/start` returns. |
| `<CODE>` | An error code from section 5. |
| `$GATEWAY_URL` | The base URL of the project's gateway. |
| `$PROJECT_SLUG` | The project's slug. |
| `$OPERATOR_TOKEN` | A token the gateway accepts for the extension's routes. |
| `$RUN_ID` | The `run_id` that `/runs/start` returns. |

## 9. Where to go next

- [Examples](snippets/illustrative/)
