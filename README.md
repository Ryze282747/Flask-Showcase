# Flask LSP

An offline-first Flask Language Server Protocol implementation for Acode. Improve your Flask development workflow with Flask-aware code intelligence, Python workspace analysis, and native Language Server integration directly through Acode.

## Features

- **Native Acode Language Server integration** — provides Flask-aware language intelligence through Acode's native Language Server API.
- **Offline-first architecture** — runs through a bundled language server worker without requiring a separately installed language server.
- **Flask route analysis** — analyzes Flask route definitions and maintains route information across workspace documents.
- **Endpoint analysis** — provides information about Flask endpoints and their definitions.
- **Blueprint analysis** — detects and analyzes Flask blueprint-related code.
- **Jinja template diagnostics** — provides diagnostics for supported template documents.
- **Python workspace indexing** — analyzes Python modules, symbols, references, imports, and dependencies.
- **Flask extension detection** — recognizes imports from eight commonly used Flask extensions.
- **Code intelligence** — supports completion, hover, go to definition, find references, document symbols, workspace symbols, and signature help.
- **Workspace synchronization** — responds to document changes and workspace folder updates.
- **Flask commands** — registers commands for inspecting routes, endpoints, blueprints, and server status.
- **Bundled language server** — includes the worker bundle required to run Flask LSP locally.

## Language Server Features

Flask LSP provides language intelligence through Acode's native Language Server integration.

| Feature | Support |
|---|---|
| Text Document Synchronization | Yes |
| Completion | Yes |
| Hover | Yes |
| Go to Definition | Yes |
| Find References | Yes |
| Document Symbols | Yes |
| Workspace Symbols | Yes |
| Signature Help | Yes |
| Diagnostics | Yes |
| Workspace Folder Synchronization | Yes |
| Code Actions | Not currently supported |
| Document Formatting | Not currently supported |
| Range Formatting | Not currently supported |
| Rename | Not currently supported |
| Folding Ranges | Not currently supported |
| Selection Ranges | Not currently supported |

## Flask Analysis

Flask LSP provides analysis for common Flask application structures.

### Routes

Analyzes Flask route definitions and maintains route information across workspace documents.

### Endpoints

Provides endpoint-related information for Flask applications.

### Blueprints

Detects and analyzes Flask blueprint-related code.

### Application Analysis

Analyzes Python documents and maintains workspace information used by Flask-related language features.

### Templates

Provides diagnostics for supported Jinja and HTML template documents.

## Supported Flask Extensions

Flask LSP recognizes imports from eight commonly used Flask extensions.

| Extension | Python Module |
|---|---|
| Flask-SQLAlchemy | `flask_sqlalchemy` |
| Flask-Migrate | `flask_migrate` |
| Flask-Login | `flask_login` |
| Flask-Mail | `flask_mail` |
| Flask-WTF | `flask_wtf` |
| Flask-CORS | `flask_cors` |
| Flask-JWT-Extended | `flask_jwt_extended` |
| Flask-RESTful | `flask_restful` |

Extension detection is based on Python import analysis. Flask LSP does not install extensions or manage their dependencies.

## Flask Commands

Flask LSP registers the following Language Server Protocol commands.

| Command | Description |
|---|---|
| `flask.showRoutes` | Shows Flask route information. |
| `flask.showEndpoints` | Shows Flask endpoint information. |
| `flask.showBlueprints` | Shows Flask blueprint information. |
| `flask.showServerStatus` | Shows Flask LSP server status. |

Command availability depends on whether the Acode client exposes the corresponding Language Server command functionality.

## Supported File Types

Flask LSP analyzes Python documents and supported template documents.

### Python

- `.py`
- `.pyw`

### Jinja / HTML Templates

- `.html`
- `.htm`
- `.xhtml`
- `.jinja`
- `.jinja2`
- `.j2`

## Requirements

- Acode with the required Language Server API.
- Acode support for the worker runtime used by the plugin.
- Python project or Flask application for Flask-specific analysis.
- Node.js 20 or newer for development and building the project.

**Important:** Flask LSP provides editor language-server functionality only. It does not install Python, Flask, Flask extensions, or other application dependencies.

## Installation

### Install through Acode

1. Open Acode.
2. Navigate to the Plugin Manager.
3. Find Flask LSP if it is available in the plugin listing.
4. Install and enable the plugin.

## Getting Started

1. Install Flask LSP in Acode.
2. Enable the plugin.
3. Open a Python project or Flask application.
4. Open a supported Python file.
5. Allow the language server to initialize.
6. Use Acode's native language-server features while editing your project.

Flask LSP analyzes documents and workspace information locally. Feature availability depends on the capabilities supported by the Acode client.

## Offline Architecture

Flask LSP uses a bundled worker-based architecture.

- The Acode plugin registers the language server through Acode's native Language Server API.
- The language server runs through a bundled worker.
- Python and Flask analysis is performed locally.
- Workspace indexing uses local project information.
- No separately installed Flask LSP server is required.

The core language-server analysis does not require a remote language-server service.

## Project Structure

The project is organized into the following main areas.

| Directory | Description |
|---|---|
| `src/` | Acode plugin entry point, registration, and worker runtime integration. |
| `server/flask-lsp/` | Language server implementation. |
| `server/flask-lsp/protocol/` | Language Server Protocol handling. |
| `server/flask-lsp/analysis/` | Python parsing, indexing, and analysis. |
| `server/flask-lsp/features/` | Language-server feature providers and diagnostics. |
| `server/flask-lsp/flask/` | Flask-specific analysis. |
| `server/flask-lsp/extensions/` | Flask extension detection and analysis. |
| `tests/` | Automated tests. |
| `docs/` | Project documentation. |
| `dist/` | Generated plugin and worker bundles. |

## Troubleshooting

### Flask LSP is not initializing

- Make sure Flask LSP is installed and enabled.
- Confirm that your Acode version provides the required Language Server API.
- Confirm that the required worker runtime is available.
- Check the Acode console for initialization errors.
- Restart or reopen the editor if the language server does not initialize.

### Language-server features are not appearing

- Make sure the language server has initialized.
- Confirm that the active document is supported.
- Check whether the requested feature is implemented and enabled.
- Check the Acode console for errors.

### Flask diagnostics are not appearing

- Confirm that the document has been opened and synchronized with the language server.
- Check that the document contains Flask-related code.
- Allow the document analysis to complete.
- Check the Acode console for diagnostic errors.

### Flask extensions are not detected

- Confirm that the extension is imported in the Python source.
- Check that the import uses the expected Python module name.
- Remember that extension detection does not install or verify third-party packages.

### Workspace information is incomplete

- Make sure the project is opened as a workspace in Acode.
- Allow workspace indexing to complete.
- Check that the relevant Python files are accessible to the plugin.

## Project Information

| Property | Value |
|---|---|
| Plugin Name | Flask LSP |
| Plugin ID | `com.zylle.flasklsp` |
| Author | Zylle |
| Version | 1.0.0 |
| License | Proprietary |
| Platform | Acode |
| Minimum Acode Version Code | 1002 |
| GitHub | [Ryze282747](https://github.com/Ryze282747) |

## Author

**Zylle**

Developer of Flask LSP and other Acode plugin projects.

- GitHub: [Ryze282747](https://github.com/Ryze282747)
- Instagram: [ryzexlsv](https://www.instagram.com/ryzexlsv)
- Acode Profile: [Zylle Mojica](https://acode.app/profile/31227)

## Other Plugins

Check out my other Acode projects:

### Flask Snippets

A comprehensive Flask and Python snippet collection for Acode. Write Flask applications faster with 342 built-in snippets, native autocomplete integration, custom snippets, and Python/Jinja support.

- GitHub: [Ryze282747/FlaskSnippets](https://github.com/Ryze282747/FlaskSnippets)
- Plugin ID: `dev.zylle.flasksnippets`
- Version: 1.0.0

### More Projects

Explore my other Acode plugins and projects through my profile:

[Acode Profile](https://acode.app/profile/31227)

## Contributing

Flask LSP is a proprietary project.

Suggestions, bug reports, and feature requests are welcome.

If you find a problem or have an idea that could improve Flask LSP, you can contact the author through the links in the Author section.

Contributions, modifications, redistribution, or publication of derivative works require prior written permission from the author.

## License

Flask LSP is proprietary software. All rights are reserved by the author.

No permission is granted to copy, modify, distribute, sublicense, or publish this software or derivative works without prior written permission from the author.

See the [LICENSE](LICENSE) file for the full terms.