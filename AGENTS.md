# AGENTS.md

Guidance for AI coding agents (and humans) working in this repository.

## What this project is

An **MCP (Model Context Protocol) endpoint deployed inside a MantisBT 1.2.x
installation** at `<mantis>/api/mcp/`. It bootstraps Mantis' own `core.php`
(database from `config_inc.php`, core business APIs) and authenticates every
request via **HTTP Basic Auth** against Mantis' user database. Transport:
JSON-RPC 2.0 over HTTP POST, stateless. The web-exposed entry point is
[`index.php`](index.php).

It exists because MantisBT 1.2.x has **no REST API** and its bundled SOAP API
(nusoap) is **broken under PHP 8**.

## Golden rules

1. **Mantis 1.2.8 is the compatibility target.** Only call core functions
   that exist in the MantisBT 1.2.8 source and match their signatures there.
   Do not trust current MantisBT documentation — verify against the 1.2.8
   source (github.com/mantisbt/mantisbt, tag `release-1.2.8`). Mirror every
   new core call in `tests/mock-mantis-core.php`.
2. **English only.** Code, comments, log/error strings, commits, docs.
3. **No HTML / no stray output.** The response stream is JSON-RPC.
   [`lib/Hardening.php`](lib/Hardening.php) disables error display BEFORE
   `core.php` loads (preCore) and replaces Mantis' HTML error handler AFTER
   (postCore). Keep that two-phase order intact.
4. **No cookies, sessions or tokens.** Auth is Basic Auth per request via
   `auth_attempt_script_login()`. `session.use_cookies=0` is set before the
   core loads because Mantis 1.2.x calls `session_start()` — never remove it.
5. **Respect Mantis permissions.** Every mutating tool checks the configured
   access threshold (`report_bug_threshold` etc.); listing goes through
   Mantis' permission-aware filter engine. New tools must do the same.
6. **Fail safe.** Mantis signals business errors via `trigger_error()`; the
   Hardening handler converts them to `MantisCoreError`, which the dispatcher
   turns into tool `isError` results. Never let them escape as fatals.
7. **Never leak secrets.** Passwords must not appear in logs or responses;
   the Logger redacts known secret keys.

## Architecture map

| Path                  | Responsibility                                          |
|-----------------------|---------------------------------------------------------|
| `index.php`           | Composition root: hardening, core bootstrap, auth, run. |
| `lib/Hardening.php`   | Two-phase runtime hardening around the old core.        |
| `lib/BasicAuth.php`   | Credential extraction (incl. CGI/FastCGI) + Mantis login.|
| `lib/Dispatcher.php`  | Stateless JSON-RPC / MCP method dispatch.               |
| `lib/Logger.php`      | JSON Lines file logger with secret redaction.           |
| `lib/AbstractTool.php`| Validation + Mantis enum/BugData helpers for tools.     |
| `lib/Tools/*`         | One class per MCP tool, direct Mantis core calls.       |
| `tests/mock-mantis-core.php` | Mock of the 1.2.8 core surface for local testing. |

## How to verify changes

```bash
find . -name '*.php' -print0 | xargs -0 -n1 php -l     # must be clean
MANTIS_MCP_CORE_PATH="$PWD/tests/mock-mantis-core.php" php -S 127.0.0.1:8095 -t .
```

Then: `tools/list` with `-u jdoe:secret` returns 6 tools; no credentials →
401 with `WWW-Authenticate: Basic` and **no `Set-Cookie`**; `viewer:viewpw`
must be denied on `mantis_create_issue` (access check); an unknown category
must produce a tool error, not a 500.

## Keep in sync

Tool names and input schemas must stay identical to the standalone server
[AILABS-GmbH/mantis-mcp-server](https://github.com/AILABS-GmbH/mantis-mcp-server)
so MCP clients can switch deployments transparently.

## Out of scope / do not

- Do not add Composer dependencies or an autoloader — the target is a managed
  host where this folder is dropped into the Mantis webroot.
- Do not patch Mantis core files; all PHP 8 shielding happens on our side.
- Do not commit `config.php`, log files, or anything under `logs/`.
