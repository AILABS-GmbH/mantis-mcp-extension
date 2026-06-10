# Contributing

Thanks for your interest in improving the Mantis MCP Extension!

## Getting started

```bash
git clone https://github.com/AILABS-GmbH/mantis-mcp-extension.git
cd mantis-mcp-extension
```

No Composer, no dependencies — plain PHP 8. Run it against the bundled mock
of the Mantis 1.2.8 core (no Mantis installation needed):

```bash
MANTIS_MCP_CORE_PATH="$PWD/tests/mock-mantis-core.php" php -S 127.0.0.1:8095 -t .
```

## Before opening a pull request

1. **Lint** every PHP file:
   ```bash
   find . -name '*.php' -print0 | xargs -0 -n1 php -l
   ```
2. **Smoke-test** against the mock core (see README): `tools/list` with
   `jdoe:secret` must list 6 tools; a request without credentials must return
   401 and **no** `Set-Cookie` header.
3. Keep changes focused and describe the motivation in the PR description.

## Coding conventions

- **Language:** all code, comments, error messages, commits and docs in
  **English**.
- **PHP 8.x**, `declare(strict_types=1)`, PSR-12 formatting. Classes live in
  the `MantisMcp\Extension` namespace under `lib/` and are loaded via plain
  `require` in `index.php` (no autoloader — the target host has no Composer).
- **Mantis 1.2.8 compatibility is the hard constraint.** Only call core
  functions that exist in the MantisBT 1.2.8 source, and verify signatures
  against that source — not against current MantisBT docs. Mirror any new
  core call in `tests/mock-mantis-core.php`.
- **Never echo errors.** The response stream is JSON-RPC; all errors go
  through the logger and the Hardening error handler.
- **No cookies, no sessions, no tokens.** Authentication is HTTP Basic Auth
  per request via `auth_attempt_script_login()`.

## Adding a new tool

1. Create a class in `lib/Tools/` extending `AbstractTool`.
2. Implement `name()`, `description()`, `inputSchema()`, `execute()` —
   enforce the appropriate Mantis access threshold inside `execute()`.
3. `require` and register it in `index.php`.
4. Extend `tests/mock-mantis-core.php` so the tool is testable.
5. Add a row to the tool table in the README.
6. Keep tool names/schemas in sync with
   [mantis-mcp-server](https://github.com/AILABS-GmbH/mantis-mcp-server).

## Reporting security issues

Please do **not** open public issues for security vulnerabilities — report
them privately to the maintainers.

## License

By contributing, you agree that your contributions will be licensed under the
[MIT License](LICENSE).
