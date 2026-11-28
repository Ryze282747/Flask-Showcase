# Changelog

All notable changes to Flask LSP are documented in this file.

## [1.0.0] - 2026-11-28

### Added

#### Language Server Protocol
- Native Acode Language Server integration.
- Offline, bundled language server runtime.
- Headless operation without additional editor UI.
- JSON-RPC communication through the language server worker.
- LSP initialization and capability negotiation.
- Document lifecycle handling:
  - `textDocument/didOpen`
  - `textDocument/didChange`
  - `textDocument/didClose`
- Workspace folder lifecycle handling.
- Server shutdown and disposal handling.
- Document synchronization and version tracking.

#### Python Language Intelligence
- Internal Python source parsing and syntax analysis.
- Python document indexing.
- Symbol indexing and lookup.
- Reference indexing.
- Python module and dependency indexing.
- Workspace-aware source analysis.
- Document and workspace symbol support.
- Cross-document symbol and reference lookup.

#### LSP Features
- Code completion.
- Hover information.
- Go to definition.
- Find references.
- Document symbols.
- Workspace symbols.
- Signature help.
- Diagnostics.
- Workspace-aware language intelligence.

#### Flask Analysis
- Flask application analysis.
- Flask route detection.
- Route decorator analysis.
- Route and endpoint indexing.
- Endpoint name detection.
- Blueprint detection.
- Blueprint registration analysis.
- Flask-aware source analysis.
- Flask route and endpoint information retrieval.

#### Flask Extension Detection and Analysis
- Extension import detection.
- Extension identification through Python module imports.
- Per-document extension analysis.
- Extension analysis storage and retrieval.
- Extension statistics.
- Automatic extension analysis during document indexing.
- Extension analysis cleanup when documents close or are removed.

#### Supported Flask Extensions
- Flask-SQLAlchemy (`flask_sqlalchemy`)
- Flask-Migrate (`flask_migrate`)
- Flask-Login (`flask_login`)
- Flask-Mail (`flask_mail`)
- Flask-WTF (`flask_wtf`)
- Flask-CORS (`flask_cors`)
- Flask-JWT-Extended (`flask_jwt_extended`)
- Flask-RESTful (`flask_restful`)

#### Extension Analysis Modules
- Dedicated analyzer modules for each supported extension.
- Centralized extension detection.
- Extension analysis manager.
- Extension analyzer registration and lookup.
- Document-level extension analysis results.

#### Diagnostics
- Diagnostic engine.
- Python syntax diagnostic support.
- Diagnostic provider registration.
- Extension diagnostics integration.
- Document-aware diagnostic context.
- Diagnostic handling during document analysis.

#### Workspace Management
- Workspace folder registration and removal.
- Workspace indexing.
- Incremental document indexing.
- Workspace document tracking.
- File removal handling.
- Workspace re-indexing.
- Workspace-specific indexing cancellation.
- Index generation tracking.
- Protection against stale indexing results.
- Per-file mutation tracking.
- Index statistics.

#### Flask Commands
- `flask.showRoutes`
- `flask.showEndpoints`
- `flask.showBlueprints`
- `flask.showServerStatus`

#### Supported Source and Template Files
- Python source files: `.py`
- Python source files: `.pyw`
- HTML templates: `.html`
- HTML templates: `.htm`
- XHTML templates: `.xhtml`
- Jinja templates: `.jinja`
- Jinja templates: `.jinja2`
- Jinja templates: `.j2`

#### Architecture
- Modular language server implementation.
- Dedicated protocol layer.
- Language server worker runtime.
- Workspace analysis and indexing system.
- Internal Python syntax analysis.
- Flask-specific analysis modules.
- LSP feature providers.
- Extension analyzer modules.
- Diagnostic provider architecture.
- Offline-first design without requiring a separately installed language server.

### Notes
- Flask LSP complements Acode's existing Python language support with Flask-specific intelligence.
- The language server is bundled with the plugin and is designed to operate without an external server process or internet connection.
- Available language features depend on the capabilities advertised by the server and supported by the Acode client.
- Code actions, rename, document formatting, and other unimplemented LSP features are not advertised as supported.

---

## License

Flask LSP is proprietary software. All rights reserved.