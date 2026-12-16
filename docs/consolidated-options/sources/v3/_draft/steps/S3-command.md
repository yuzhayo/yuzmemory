# S3 - Command

Goal: the commander can see and control everything without touching the database.
Depends on: S2 passed.
Protocol: `..\02-protocol.md`.

Screens built here: Memory, Agents and Projects, Health. (Inbox and Skills come with their backends in S4.)

## Commander demo (about 5 minutes)

1. Open `http://127.0.0.1:8300`, log in with the owner token.
2. Search a memory, read its source and history, edit it (new version appears).
3. Delete a memory; then `yuzmem search` no longer finds it.
4. Create an agent (token shown once), then revoke it; the revoked token is refused by the API.
5. Health screen: press Backup now; a new file appears in `data\backups\`.

## Tasks

| ID | Task | Done when |
|---|---|---|
| S3.0 | Write `scripts\demo-s3.ps1` first | Runs and fails until S3 is built |
| S3.1 | Owner auth: owner token created at setup (shown once, stored as hash); login page sets a signed cookie (HttpOnly, SameSite=Strict); CSRF token on every state-changing form | Tests: no login redirects to login; wrong token rejected; POST without CSRF gets 403 |
| S3.2 | App shell: Jinja base layout, vendored htmx and one CSS file (no external URLs at runtime), navigation, empty and error states | Every page returns 200; a test finds no non-loopback `http(s)://` URL in any rendered page |
| S3.3 | Health screen: status, db version, counts, last backup time, disk free, Backup now button | Test passes; the button creates a backup file with a matching hash |
| S3.4 | Memory screen: search, filters, detail with source and history chain, edit (new version), archive, delete with confirmation | Tests for each action; after delete the API search does not return the item |
| S3.5 | Agents and Projects screen: list and create agents (token shown once), set project access, revoke, create project | Tests pass; a revoked token gets 401 from the API |
| S3.6 | Accessibility basics: every input has a label, every button has text, keyboard focus visible, contrast checked by hand once | Template test finds no unlabeled input or empty button |
| S3.7 | Close the step | `demo-s3.ps1` and tests green, `docs\MAP.md` correct, tag `step-3-pass`, vault updated, report sent, STOP |

Optional browser end-to-end test: `optional.md` O8.
