# Changelog

## 0.4.0

- `api ls`, `api describe`, `api sample`, `api check`: look up any open endpoint, its required fields and scope, print a sample body, and check a body on your machine before sending.
- `api diff <old> [new]`: compares two OpenAPI files and lists what would break your code. Exits with code 1 when something breaks, so it can run in your CI.
- Short commands for every module: `gis parcels list --page-size 20`, `gis parcels get <id>`. The body is checked first; writes ask for confirmation in a terminal.
- `export <list> -o file.csv` saves a whole list and continues where it stopped; `import <list> file.csv --dry-run` checks every row, then sends each one once and writes the failed rows to `<file>.errors.csv`.
- `keys check` lists keys about to expire, keys without scopes, refused calls and unused scopes. `keys rotate <id> --grace 7d` creates a key with the same access and lets the old one end later.
- `logs tail <key>` follows the calls of one key. `webhooks replay --from <time>` sends the failed deliveries of a period again. `docs search <words>` searches endpoints and guides.
- A mistyped short command such as `gis parcelz list` now stops with an error and the list of commands. It is no longer sent to the assistant as a question.


## 0.3.4

- `-p` and `ai pest` on a terminal now render the answer: headings, bold, lists and tables. Piped or redirected output stays the raw text.

## 0.3.3

- Vietnamese help keeps technical terms in English (API key, session, scope, signature, secret, retry, exit code, permission mode, output format, sandbox), and argument placeholders are English everywhere (`/rename <name>`, `/attach <file>`, `/config [key value]`).

## 0.3.2

- Every file in a GitHub release now has a signed build provenance attestation: `gh attestation verify <file> --repo <owner/repo>`. Release notes list the install commands and how to verify a download.
- Security reports go through GitHub's private vulnerability reporting on this repository.

## 0.3.1

- Homebrew: NextFarm now has its own tap. Install with `brew install nextx-organization/nextfarm/nextfarm` (Scoop: `scoop bucket add nextfarm https://github.com/nextx-organization/homebrew-nextfarm`).
- `nextfarm ci policy list` shows the last 8 characters of each id (policies created together share the first ones); `show` and `revoke` accept either end and stop when a short id matches several policies.

## 0.3.0

- CI writes under a pre-approval policy. A `nextfarm login --ci` run now applies a proposed farm write on its own when a policy of that repository covers every line, has room under its record ceiling and has not expired (30 days at most); otherwise nothing is written and the run prints the link to confirm, as before. The server enforces this, not the CLI. Devices, irrigation, money and high-risk lines always need a person in the app. With `--json`, the result is under `proposals[0].applied`.
- `nextfarm ci policy request|list|show|revoke|kinds`. A request waits for someone who manages API keys; with that permission, `--approve` makes it active at once. Policies are also managed in the web app under Manage › API keys.
- Irrigation runs and irrigation schedule changes are treated as device actions: they are confirmed in the app only.
- `nextfarm -p` exits 0 when the proposed write went through in that run; exit 7 now means a write is still waiting for confirmation.

## 0.2.0

- Fix: the session no longer ends after 15 minutes. Refreshing the login sent the token under a key the NextFarm server ignores, so the CLI asked you to log in again.
- `nextfarm login --device`: log in on a machine with neither a browser nor the NextFarm app — enter the 8-letter code at id.nextfarm.vn/oauth/device on any other device.
- `nextfarm login --ci`: GitHub Actions and GitLab CI log in with the provider's OIDC token, no secret in the repository. Allow a repository and branch in the web app under Manage › API keys; each run gets a 15-minute session in your name. `nextfarm ci trust add|list|revoke` and `nextfarm ci example`.
- `nextfarm mcp serve --stdio` runs with `NEXTFARM_API_KEY` alone, so other assistants can use your farm tools without a login.
- `nextfarm api --help` shows a NextFarm request as its example.

## 0.1.0

First release.

- Chat with NextFarm AI on your farm's data in the terminal (`nextfarm`): slash commands, photo and document attachments, permission modes, confirmed writes with undo. Writes that touch devices, automation or money are confirmed in the NextFarm app only.
- Farm commands: `/sau-benh` (pest and disease from a photo), `/thoi-tiet` (weather), `/ban-tin` (morning brief), scheduled questions, farm memory; `ai apply|reject|undo` for proposals by id.
- Login: browser (PKCE), QR with the NextFarm app, API key (`NEXTFARM_API_KEY`).
- `-p` / `--json` / `--output-format stream-json` for scripts and agents.
- `tools`, `api`, `keys`, `webhooks` (including `listen --forward-to` and `verify`), `mcp install|serve`, `doctor`, `completion`, `update`, `init`.
- `--model`: run with your own model; farm tools come through MCP.
