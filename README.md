# ArgoCD MCP Server — Read-Only Fork

A **read-only** [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for ArgoCD, enabling AI assistants to observe and debug ArgoCD applications through natural language — without any write access.

Forked from [severity1/argocd-mcp](https://github.com/severity1/argocd-mcp) with enhancements focused on **observability, safety, and developer experience**.

## Key Differences from Upstream

| Area | Original | This Fork |
|------|----------|-----------|
| **Write operations** | create, update, delete, sync | ❌ **Removed** — read-only only |
| **Logs** | ❌ Not available | ✅ `get_application_logs` |
| **Events** | ❌ Not available | ✅ `get_application_events` |
| **Manifests** | ❌ Not available | ✅ `get_application_manifests` |
| **Managed resources** | ❌ Not available | ✅ `get_managed_resources` |
| **Revision metadata** | ❌ Not available | ✅ `get_revision_metadata` |
| **Projects/Clusters/Repos** | ❌ Not available | ✅ `list_projects`, `list_clusters`, `list_repositories` |
| **Auth** | Static token only | ✅ Auto-login with username/password |

## Tools

### Application Observability

| Tool | Description | API Endpoint |
|------|-------------|-------------|
| `list_applications` | List/filter all applications | `GET /api/v1/applications` |
| `get_application_details` | Full app spec + sync/health status | `GET /api/v1/applications/{name}` |
| `get_application_resource_tree` | All K8s resources (pods, deployments, etc.) | `GET /api/v1/applications/{name}/resource-tree` |
| `get_application_logs` | Container logs with pod/container/tail/filter | `GET /api/v1/applications/{name}/logs` |
| `get_application_events` | Kubernetes events (crashes, backoff, pull failures) | `GET /api/v1/applications/{name}/events` |
| `get_application_manifests` | Rendered K8s manifests actually deployed | `GET /api/v1/applications/{name}/manifests` |
| `get_managed_resources` | Managed resources with sync status/diff | `GET /api/v1/applications/{name}/managed-resources` |
| `get_revision_metadata` | Author, date, commit message per revision | `GET /api/v1/applications/{name}/revisions/{rev}/metadata` |

### Infrastructure Visibility

| Tool | Description | API Endpoint |
|------|-------------|-------------|
| `list_projects` | All ArgoCD projects | `GET /api/v1/projects` |
| `list_clusters` | All registered Kubernetes clusters | `GET /api/v1/clusters` |
| `list_repositories` | All configured Git repos | `GET /api/v1/repositories` |

### System Information

| Tool | Description |
|------|-------------|
| `get_user_info` | Current authenticated user |
| `get_settings` | ArgoCD server settings (UI, OIDC, config) |
| `get_plugins` | Configured ArgoCD plugins |
| `get_version` | ArgoCD version + component versions |

**All tools use `GET` requests only — no POST, PUT, PATCH, or DELETE. The server cannot modify any ArgoCD resource.**

## Authentication

### Option 1: Username/Password Auto-Login (Recommended)

The server automatically authenticates at startup using the session API — no manual token rotation needed.

| Env Variable | Description |
|-------------|-------------|
| `ARGOCD_API_URL` | ArgoCD API endpoint (e.g. `https://argocd.example.com/api/v1`) |
| `ARGOCD_USERNAME` | ArgoCD username |
| `ARGOCD_PASSWORD` | ArgoCD password |
| `ARGOCD_VERIFY_SSL` | Set to `false` for self-signed certs |

### Option 2: Static Token

| Env Variable | Description |
|-------------|-------------|
| `ARGOCD_API_URL` | ArgoCD API endpoint |
| `ARGOCD_TOKEN` | ArgoCD API token |
| `ARGOCD_VERIFY_SSL` | Set to `false` for self-signed certs |

## Quick Start

```bash
# Clone
git clone https://github.com/M0-AR/argocd-mcp.git
cd argocd-mcp

# Install deps
uv sync

# Run with username/password
export ARGOCD_API_URL="https://argocd.example.com/api/v1"
export ARGOCD_USERNAME="admin"
export ARGOCD_PASSWORD="your-password"
export ARGOCD_VERIFY_SSL="false"
uv run server.py
```

## OpenCode Configuration

Add to `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "argocd": {
      "type": "local",
      "command": ["uv", "run", "--directory", "/path/to/argocd-mcp", "server.py"],
      "enabled": true,
      "env": {
        "ARGOCD_API_URL": "https://argocd.example.com/api/v1",
        "ARGOCD_USERNAME": "admin",
        "ARGOCD_PASSWORD": "your-password",
        "ARGOCD_VERIFY_SSL": "false"
      }
    }
  }
}
```

## Claude Desktop Configuration

```json
{
  "mcpServers": {
    "argocd": {
      "command": "/path/to/uv",
      "args": ["--directory", "/path/to/argocd-mcp", "run", "server.py"],
      "env": {
        "ARGOCD_API_URL": "https://argocd.example.com/api/v1",
        "ARGOCD_USERNAME": "admin",
        "ARGOCD_PASSWORD": "your-password",
        "ARGOCD_VERIFY_SSL": "false"
      }
    }
  }
}
```

## Development

```bash
# Install
uv sync

# Type checking
uv run -m mypy .

# Run
uv run server.py
```

### Project Structure

```
argocd-mcp/
├── api/
│   └── client.py          # HTTP client + auto-login
├── models/
│   └── applications.py    # Data models
├── tools/
│   ├── session.py         # User info tools
│   ├── applications.py    # App observability tools
│   ├── settings.py        # Server settings tools
│   └── version.py         # Version tools
├── server.py              # Main entry point
└── pyproject.toml         # Dependencies & config
```

## License

MIT — original project by [severity1](https://github.com/severity1/argocd-mcp).
