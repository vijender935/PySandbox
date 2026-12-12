# Deployment map — PySandbox → Modal

## Canonical mapping

| Item | Value |
|------|--------|
| **GitHub repo** | `vijender935/PySandbox` |
| **Modal app name** | `PySandbox` |
| **Entry file** | `modal_dynamic_mcp.py` |
| **Deploy command** | `modal deploy modal_dynamic_mcp.py` |
| **CI** | `.github/workflows/deploy.yml` (push to `main` + workflow_dispatch) |
| **Web function** | `web` (ASGI / Streamable HTTP MCP) |

App name matches the repo name. Do not deploy under other names from this repo.

## Secrets (Modal dashboard)

| Secret name | Keys | Used by |
|-------------|------|--------|
| `mcp-path-token` | `MCP_PATH_TOKEN` (min 24 chars) | Web endpoint path (secret URL) |
| `google-drive` | Drive OAuth / SA JSON as configured | Sandbox only (not the web function) |

## GitHub Actions secrets

| Name | Purpose |
|------|--------|
| `MODAL_TOKEN_ID` | Modal CLI auth |
| `MODAL_TOKEN_SECRET` | Modal CLI auth |

## MCP URL shape

```text
https://<workspace>--pysandbox-web.modal.run/mcp/<MCP_PATH_TOKEN>
```

(Exact hostname is shown in the Modal dashboard after deploy.) Without the path token the MCP path does not exist (404). Never commit the token.

## Related Modal apps (other repos)

| Modal app | Repo |
|-----------|------|
| `GPUAlchemy` | `vijender935/GPUAlchemy` |
| `OmniRecall` | `vijender935/OmniRecall` |

Legacy names (`dynamic-python-mcp`, `gpu-agent`, `multimodal-rag-search`, `rag-search-mcp`) are retired — stop them after the renamed apps are live.
