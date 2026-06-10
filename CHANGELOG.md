# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-06-10

### Added
- Initial release, extracted from
  [AILABS-GmbH/mantis-mcp-server](https://github.com/AILABS-GmbH/mantis-mcp-server)
  into its own repository.
- MCP endpoint (JSON-RPC 2.0 over POST, stateless) running inside a MantisBT
  1.2.x installation at `/api/mcp/`, bootstrapping Mantis' own `core.php`.
- Per-user authentication via HTTP Basic Auth against Mantis' account
  database (`auth_attempt_script_login`); no cookies, sessions or tokens.
- Two-phase PHP 8 hardening around the PHP-5-era Mantis core (error display
  off + output buffering before core load; PHP-8-safe error handler replacing
  Mantis' HTML handler after).
- Tools: `mantis_list_projects`, `mantis_list_issues`, `mantis_get_issue`,
  `mantis_create_issue`, `mantis_update_issue`, `mantis_add_note` — all
  enforcing Mantis' own access thresholds.
- JSON Lines file logging with secret redaction.
- Apache `.htaccess` (routing, Authorization forwarding for CGI/FastCGI,
  deny rules for `lib/`, `logs/`, `tests/`).
- Mock of the MantisBT 1.2.8 core API surface for testing without a Mantis
  installation (`tests/mock-mantis-core.php`).

[1.0.0]: https://github.com/AILABS-GmbH/mantis-mcp-extension/releases/tag/v1.0.0
