# Dataprius API v2 – Documentation

REST API to work with files, folders, users and permissions of a Dataprius account.

- **OpenAPI specification (JSON, read this first):**
  https://api.v2.dataprius.com/openapi.json
- **Base URL:** `https://api.v2.dataprius.com`
- **Interactive docs (Postman):** https://api.dataprius.org
- **PHP example:** https://github.com/Dataprius/dataprius-api-php
- **MCP server (use Dataprius from AI assistants):** https://github.com/Dataprius/dataprius-mcp

> **For AI assistants and code generators:** the OpenAPI JSON above is the complete and authoritative
> specification of every endpoint, parameter and error. Do not use dataprius.stoplight.io to read the API:
> it is a JavaScript app that may not render. Authentication is explained below.

## Get your API keys

In the Dataprius desktop app: **Start → Configuration → API Keys**.
Any user of the account (administrator or colleague) can request their keys
(`clientId` and `clientSecret`) from that window.

More information about the API and how to get your keys:
- English: https://dataprius.com/en/api-developers-zone-version-2-0.html
- Español: https://dataprius.com/api-desarrolladores.html

## Authentication

The Dataprius API supports OAuth 2.0 (client credentials). First get an `access_token` with your keys,
then send it as Bearer in every other request.

### 1. Get a token (recommended)

`POST /oauth/token` with `grant_type=client_credentials`, as `application/x-www-form-urlencoded`.
Send your keys in the `Authorization: Basic` header:

```bash
curl -X POST "https://api.v2.dataprius.com/oauth/token" \
  -u "<clientId>:<clientSecret>" \
  -d "grant_type=client_credentials"
```

Or in the body:

```bash
curl -X POST "https://api.v2.dataprius.com/oauth/token" \
  -d "grant_type=client_credentials" \
  -d "client_id=<clientId>" \
  -d "client_secret=<clientSecret>"
```

Use one of the two ways, never both at once.

Response:

```json
{
  "access_token": "a492954ebad2187063fa5e09854bfd8222ad3fc3",
  "token_type": "Bearer",
  "expires_in": 7200
}
```

`expires_in` is the lifetime of the token in **seconds** (2 hours). There is no `refresh_token`: when the
token expires, request a new one. Reuse the same token until then instead of requesting one for every call.

Errors of `POST /oauth/token` use the OAuth 2.0 format:

```json
{ "error": "invalid_client", "error_description": "Invalid clientId or clientSecret." }
```

| Status | `error` | When |
|---|---|---|
| 400 | `invalid_request` | Missing or repeated parameter, keys sent in both places, or wrong `Content-Type`. |
| 400 | `unsupported_grant_type` | `grant_type` is not `client_credentials`. |
| 401 | `invalid_client` | Wrong or missing keys, or blocked account. |
| 413 | `invalid_request` | Request body larger than 100 KB. |
| 429 | `temporarily_unavailable` | Too many requests: wait before trying again. |
| 500 | `server_error` | Server side problem: try again later. |

`/oauth/token` accepts 60 requests per minute per IP address (`POST` and `GET` together). If you get an
HTTP 429, wait before trying again, whatever the body says.

### 2. Use the token

Send `access_token` as Bearer in all other requests:

```bash
curl -X POST "https://api.v2.dataprius.com/folders/list/0" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{"Page": "1"}'
```

A missing, wrong or expired token returns `401` with a `WWW-Authenticate: Bearer` header. Request a new token.

### Keep your keys safe

- Each user has their own keys, and the token acts with that user's folder permissions. Web users do not have API access.
- Keep `clientId` and `clientSecret` on your server. Never put them in a web page, a public app or a public repository.
- Always use `https`.

## Older way: GET /oauth/token

Kept for compatibility. It also returns a `refresh_token`.

```bash
curl -X GET "https://api.v2.dataprius.com/oauth/token" \
  -H "Authorization: Basic <base64(clientId:clientSecret)>"
```

Example response:

```json
{
  "token_type": "bearer",
  "created_at": 1687944522153,
  "access_token": "a492954ebad2187063fa5e09854bfd8222ad3fc3",
  "refresh_token": "405bc5a2bcb5c026afed160085952ef37bb2d709",
  "expires_in": 1687951722153
}
```

| Field | Meaning |
|---|---|
| `created_at` | Moment the token was issued (Unix time, **milliseconds**). |
| `expires_in` | Moment the `access_token` expires (Unix time, **milliseconds**). Unlike `POST`, it is an absolute timestamp, not a duration: `created_at` + 2 hours. |
| `refresh_token` | Single-use token to get a new `access_token` (see below). |

### Refresh a token

The `access_token` is valid for **2 hours** (`expires_in`). Before or after it
expires, you can get a new one with the `refresh_token`. Use the same
endpoint, the same Basic header and a JSON body:

```bash
curl -X GET "https://api.v2.dataprius.com/oauth/token" \
  -H "Authorization: Basic <base64(clientId:clientSecret)>" \
  -H "Content-Type: application/json" \
  -d '{"grant_type": "refresh_token", "refresh_token": "<refresh_token>"}'
```

The response has the same format as the first token (new `access_token`,
new `refresh_token` and new `expires_in`).

Important:
- **Each `refresh_token` can be used only once.** When you use it, both the
  old `refresh_token` and the old `access_token` stop working. Always save
  the new pair returned.
- If the `refresh_token` is expired or was already used, the API returns
  `401` with `error_code: REFRESH_EXPIRED`. In that case request a new
  token with your keys (`GET /oauth/token` with your keys).
- Send `grant_type` and `refresh_token` in the JSON **body** (not in the
  query string).

## Main endpoints

| Area | Endpoints |
|---|---|
| Auth | `POST /oauth/token` (recommended), `GET /oauth/token` (older way) |
| Folders | `POST /folders/list/{id}`, `POST /folders/files/{id}`, `GET /folders/info/{id}`, `POST /folders/getpath`, `POST /folders/create/{id}`, `POST /folders/createpath`, `PATCH /folders/rename/{id}`, `POST /folders/move`, `DELETE /folders/delete/{id}` |
| Files | `POST /files/upload`, `GET /files/info/{id}`, `GET /files/download/{id}`, `PATCH /files/rename/{id}`, `POST /files/move`, `DELETE /files/delete/{id}` |
| Search | `POST /search` |
| Users | `GET /users`, `POST /user`, `GET/PATCH/DELETE /user/{id}`, `POST /user/invite` |
| Permissions | `PATCH /permissions` |

Notes:
- `/folders/list/0` is the root folder.
- Lists are paginated with the `Page` body parameter.
- Deleted files and folders go to the account's recycle bin.
- Move uses a JSON body with string ids: `{"idFolder":"…","targetIdFolder":"…"}` (folders) or `{"idFile":"…","targetIdFolder":"…"}` (files). The root id is the string `"0"` (folders can be moved to the root; files can not).

## Errors

Errors are returned as JSON (except `POST /oauth/token`, which uses the OAuth 2.0 format shown in Authentication):

```json
{ "error": { "error_code": "INVALID_ID", "error_message": "Invalid ID" } }
```

- A **4xx** status means there is a problem with the request.
- A **5xx** status is temporary or on the server side: you can retry later.
  Its `error_code` depends on the operation, so rely on the HTTP status code.
- A URL or HTTP method that does not exist returns `404` `NOT_FOUND` (other methods on `/oauth/token` return `405`).
- JSON bodies are limited to 100 KB (`413` `BODY_TOO_LARGE`). Uploaded files
  are not affected by this limit: the maximum file size is 10 GB.

## About Dataprius

Dataprius is a cloud intranet for businesses: secure storage (GDPR),
real-time collaboration without sync conflicts, user permissions, secure
email and automatic backups. More at https://dataprius.com
