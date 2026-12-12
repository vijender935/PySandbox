# Deployment map — PySandbox → Modal

## Canonical mapping

| Item | Value |
|------|--------|
| **GitHub repo** | `vijender935/PySandbox` |
| **Modal app name** | `dynamic-python-mcp` |
| **Entry file** | `modal_dynamic_mcp.py` |
| **Deploy command** | `modal deploy modal_dynamic_mcp.py` |
| **CI** | `.github/workflows/deploy.yml` (push to `main` + workflow_dispatch) |
| **Web function** | `web` (ASGI / Streamable HTTP MCP) |

This is the **only** Modal app owned by this repo. Do not deploy other app names from here.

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
https://<workspace>--dynamic-python-mcp-web.modal.run/mcp/<MCP_PATH_TOKEN>
```

Without the path token the MCP path does not exist (404). Never commit the token.

## Related Modal apps (other repos — do not deploy from here)

| Modal app | Repo |
|-----------|------|
| `gpu-agent` | `vijender935/GPUAlchemy` |
| `multimodal-rag-search` | `vijender935/OmniRecall` |
| `rag-search-mcp` | **STOPPED / legacy** — replaced by `multimodal-rag-search` |
