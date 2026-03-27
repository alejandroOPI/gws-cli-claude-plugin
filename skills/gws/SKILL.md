---
name: gws
description: This skill should be used when the user mentions "gws", "google workspace", "gmail cli", "drive cli", "sheets cli", "calendar cli", "docs cli", "contacts cli", "tasks cli", "gws schema", asks to query Google Workspace data, send emails, list files, read spreadsheets, manage calendar events, look up contacts, manage tasks, discover API schemas, or interact with Google services from the command line. Also applies when troubleshooting gws auth or setting up gws on a new machine.
---

# Google Workspace CLI (gws)

> **Repo**: https://github.com/googleworkspace/cli
> **Install**: `npm install -g @googleworkspace/cli`
> **Version**: 0.19.0+

## Auth Setup (New Machine)

### 1. Install

```bash
npm install -g @googleworkspace/cli
```

### 2. Configure OAuth Client

```bash
mkdir -p ~/.config/gws
```

Download your OAuth client secret JSON from the Google Cloud Console (APIs & Services > Credentials > OAuth 2.0 Client IDs > Download JSON) and save it to `~/.config/gws/client_secret.json`.

The file should have this structure:

```json
{
  "installed": {
    "client_id": "<YOUR_CLIENT_ID>.apps.googleusercontent.com",
    "client_secret": "<YOUR_CLIENT_SECRET>",
    "project_id": "<YOUR_PROJECT_ID>",
    "auth_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://oauth2.googleapis.com/token",
    "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
    "redirect_uris": ["http://localhost"]
  }
}
```

If the user already has a `client_secret.json` file (e.g., on their Desktop or from another machine), copy it into `~/.config/gws/client_secret.json`.

### 3. Authenticate (INTERACTIVE — requires browser)

Tell the user to run this themselves — it opens a browser for OAuth:

```bash
gws auth login
```

- Select the desired Google account in the account picker.
- The `--account` flag does NOT exist in v0.19.0 — just use `gws auth login` without it.
- The command starts a local HTTP server for the callback — it CANNOT run in background or via timeout.

### 4. Verify

```bash
gws auth status
```

Should show `auth_method: "oauth2"` and the authenticated `user` email.

Quick test:

```bash
gws gmail users messages list --params '{"userId": "me", "maxResults": 1}'
```

## Gotchas

- **Do NOT use `gws auth setup`** unless you want to create a brand new GCP project. If you already have a `client_secret.json`, just write it to `~/.config/gws/` and run `gws auth login`.
- **`--account` flag doesn't exist** in current version. Just run `gws auth login` and pick the account in the browser.
- **Login is interactive-only** — the local HTTP callback server must stay running while the user completes the browser flow. Never try to `timeout` or background it.
- **Credentials are encrypted** at `~/.config/gws/credentials.enc` using the system keyring.
- **If the wrong Google OAuth app loads** (e.g., "this app is blocked" or unrecognized consent screen), the `client_secret.json` likely has the wrong client ID. Replace it with the correct one from your organization.

## Command Syntax

```
gws <service> <resource> [sub-resource] <method> [flags]
```

### Flags

| Flag | Description |
|------|-------------|
| `--params <JSON>` | URL/query parameters |
| `--json <JSON>` | Request body (POST/PATCH/PUT) |
| `--upload <PATH>` | File to upload (multipart) |
| `--upload-content-type <MIME>` | MIME type for upload |
| `--output <PATH>` | Save binary response to file |
| `--format <FMT>` | Output: `json` (default), `table`, `yaml`, `csv` |
| `--api-version <VER>` | Override API version |
| `--page-all` | Auto-paginate (NDJSON output) |
| `--page-limit <N>` | Max pages (default: 10) |
| `--page-delay <MS>` | Delay between pages (default: 100ms) |

## Services & Common Commands

### Gmail

```bash
# List messages
gws gmail users messages list --params '{"userId": "me", "q": "from:someone@example.com", "maxResults": 10}'

# Get a message
gws gmail users messages get --params '{"userId": "me", "id": "MESSAGE_ID"}'

# Send email
gws gmail users messages send --params '{"userId": "me"}' --json '{"raw": "<base64-encoded-RFC2822>"}'

# List labels
gws gmail users labels list --params '{"userId": "me"}'
```

### Drive

```bash
# List files
gws drive files list --params '{"pageSize": 10, "q": "name contains '\''report'\''"}'

# Get file metadata
gws drive files get --params '{"fileId": "FILE_ID"}'

# Download file
gws drive files get --params '{"fileId": "FILE_ID", "alt": "media"}' --output ./downloaded-file.pdf

# List shared drives
gws drive drives list --params '{"pageSize": 10}'
```

### Sheets

```bash
# Get spreadsheet
gws sheets spreadsheets get --params '{"spreadsheetId": "SPREADSHEET_ID"}'

# Read range
gws sheets spreadsheets values get --params '{"spreadsheetId": "SPREADSHEET_ID", "range": "Sheet1!A1:D10"}'

# Write values
gws sheets spreadsheets values update --params '{"spreadsheetId": "SPREADSHEET_ID", "range": "Sheet1!A1", "valueInputOption": "USER_ENTERED"}' --json '{"values": [["a", "b"], ["c", "d"]]}'
```

### Calendar

```bash
# List upcoming events (replace timeMin with a current ISO 8601 timestamp)
gws calendar events list --params '{"calendarId": "primary", "maxResults": 5, "timeMin": "<ISO-8601-DATETIME>"}'

# Get event
gws calendar events get --params '{"calendarId": "primary", "eventId": "EVENT_ID"}'

# Create event (adjust start/end times as needed)
gws calendar events insert --params '{"calendarId": "primary"}' --json '{"summary": "Meeting", "start": {"dateTime": "<START_ISO_8601>"}, "end": {"dateTime": "<END_ISO_8601>"}}'
```

### Docs

```bash
# Get document
gws docs documents get --params '{"documentId": "DOC_ID"}'
```

### People / Contacts

```bash
# List contacts
gws people people connections list --params '{"resourceName": "people/me", "personFields": "names,emailAddresses", "pageSize": 10}'
```

### Tasks

```bash
# List task lists
gws tasks tasklists list --params '{"maxResults": 10}'

# List tasks in a list
gws tasks tasks list --params '{"tasklist": "TASKLIST_ID"}'
```

## Schema Discovery

Use `gws schema` to discover available parameters for any endpoint — this is a force multiplier for finding the right params without guessing:

```bash
gws schema drive.files.list
gws schema gmail.users.messages.list
gws schema sheets.spreadsheets.values.get
gws schema calendar.events.list --resolve-refs
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `GOOGLE_WORKSPACE_CLI_TOKEN` | Pre-obtained OAuth2 access token |
| `GOOGLE_WORKSPACE_CLI_CREDENTIALS_FILE` | Path to OAuth credentials JSON |
| `GOOGLE_WORKSPACE_CLI_CONFIG_DIR` | Override config dir (default: `~/.config/gws`) |
| `GOOGLE_WORKSPACE_CLI_KEYRING_BACKEND` | `keyring` (default) or `file` |

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | API error (Google returned an error) |
| 2 | Auth error (credentials missing/invalid) |
| 3 | Validation error (bad arguments) |
| 4 | Discovery error (could not fetch API schema) |
| 5 | Internal error |
