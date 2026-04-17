# Privacy Policy

**Last updated:** 2026-04-17

This privacy policy describes how the MyGems Pinterest Uploader ("the app", "pinup") handles data. The app is a desktop CSV-to-Pinterest bulk-upload tool authored and operated by the individual user who installed it. It is not a hosted service and has no server side.

## Who runs this app

The app runs entirely on the end user's own Windows machine. There is no central service, no backend, no analytics collection endpoint, and no shared infrastructure. Each installation is fully self-contained.

## What data the app handles

The app handles three categories of data, all of them locally:

1. **Pinterest OAuth tokens** — obtained via the standard Pinterest OAuth 2.0 authorization-code-with-PKCE flow when the user runs `pinup connect`. The scopes requested are `boards:read`, `pins:read`, and `pins:write`. Tokens identify only the account owner who granted consent.
2. **Pinterest account and board metadata** — the user's account id and handle, and the list of boards + sections the user has on Pinterest. Fetched via Pinterest's public v5 API.
3. **Pin content the user chooses to publish** — rows the user imports from their own CSV file (title, description, destination link, media URL, board name, optional tags and alt text). The app does not originate this content; the user supplies it.

The app does not collect or transmit device fingerprints, usage telemetry, crash reports, advertising identifiers, contacts, files outside the app's data folder, or any data belonging to anyone other than the authenticated Pinterest account owner.

## Where data is stored

All persistent state lives under the current Windows user profile at:

```
%LOCALAPPDATA%\PinterestUploader\
├── app.db          SQLite database: import batches, pin records, board mappings, audit trail
├── secrets\        OAuth tokens, encrypted with Windows DPAPI (current-user scope)
├── logs\           Local log files; access tokens are redacted before write
└── config.json     User-supplied Pinterest client id and sandbox/production flag
```

OAuth tokens are encrypted at rest via the Windows Data Protection API (DPAPI) scoped to the current Windows user, so they are only decryptable from the same Windows user account on the same machine. On non-Windows operating systems the DPAPI code path falls back to an in-memory secret store that is discarded when the process exits; tokens are never written to disk unencrypted.

Log files redact known-sensitive values (access tokens are registered with the log redactor at connect time). Log files are rotated locally and never uploaded.

## Where data is sent

The app communicates with exactly one external service: Pinterest's v5 API, at `https://api.pinterest.com/` (or `https://api-sandbox.pinterest.com/` when sandbox mode is enabled). Traffic consists of:

- OAuth authorization and token exchange (PKCE flow; a short-lived loopback HTTP listener on `127.0.0.1` receives the OAuth redirect).
- Reading the user's boards and sections.
- Creating pins on the user's own boards.
- Optional `HEAD` probes to the `mediaUrl` values in the user's CSV, to verify the images are reachable before attempting to publish. This fetches only the URLs the user put in their own CSV and only in `validate` mode without the `--offline` flag.

The app does not send any data to servers operated by the app author or by third parties other than Pinterest itself.

## Scope of access

The Pinterest scopes the app requests are the minimum needed to do its job:

- `boards:read` — list the user's boards so CSV rows can be mapped to board ids.
- `pins:read` — read pin state (used by the reconciler to confirm whether a pin succeeded after a crash between API call and local write).
- `pins:write` — create pins on the user's own boards.

The app never reads or writes pins, boards, or profile data belonging to any account other than the one that granted consent.

## Data sharing

The app does not share, sell, rent, license, disclose, or transmit user data to any third party. There is no ad network, no analytics provider, no crash reporter, and no usage beacon.

## Data retention and deletion

Because all data is local, retention and deletion are under the user's direct control:

- **Revoke Pinterest access**: run `pinup disconnect <accountId>`, which calls Pinterest's token-revoke endpoint and removes the token from the local secret store. You can additionally revoke access from the Pinterest web UI at Settings → Apps.
- **Delete all local data**: close any running `pinup` processes and delete `%LOCALAPPDATA%\PinterestUploader\`. Re-running `pinup health` recreates an empty state.

No data is retained anywhere else, because no data is sent anywhere else.

## Children

The app is an administrative tool for adults managing their own Pinterest accounts. It is not directed at children under 13 and does not knowingly process children's data.

## Changes

Material changes to this policy will be reflected in a commit to the project repository with the `Last updated` date above bumped accordingly. The latest version is always the copy at the top of `main`.

## Contact

For questions about this policy or the app's data handling:

- Email: buzunov.olek@gmail.com
- Repository: the source tree containing this file; open an issue for public questions.
