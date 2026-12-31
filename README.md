# PySandbox

PySandbox is a Modal app that serves a FastMCP server over Streamable HTTP. It exposes one tool, `run_python`, which runs Python in a Modal Sandbox with optional `pip` packages and an optional GPU.

The Modal app name is `PySandbox`. The web image uses Python 3.12 and installs `fastapi==0.115.14`, `fastmcp==2.12.0`, and `pydantic>=2.0`. The FastMCP server name is `Dynamic Python MCP (pip install + GPU + Google Drive)`. Startup logs `Starting PySandbox MCP` plus `APP_VERSION` (`2026-12-12-repo-named-app`).

## MCP endpoint

The ASGI function `web` mounts the MCP app at `/mcp/<MCP_PATH_TOKEN>` with `transport="streamable-http"` and `stateless_http=True`.

`MCP_PATH_TOKEN` is read from the environment, stripped, and must be at least 24 characters. If it is missing or shorter, startup raises `RuntimeError`. The token is not printed.

After deploy, Modal assigns the hostname for the `web` function. The MCP URL is that host plus `/mcp/<MCP_PATH_TOKEN>`.

The web function timeout is 600 seconds. At most 5 containers run at once (`max_containers=5`).

## Tool: `run_python`

| Parameter | Type | Default | Behavior |
|-----------|------|---------|----------|
| `code` | string | required | Passed to the sandbox as `python -c <code>`. |
| `packages` | list of strings | none | If set, installed on the sandbox image with `pip_install`. |
| `timeout_seconds` | int | 300 | Sandbox lifetime. Non-integers become 300. Clamped to 10–86400. With `wait=True`, also capped at 540. |
| `python_version` | string | `"3.12"` | Python version for the sandbox `debian_slim` image. |
| `gpu` | string | CPU | Looked up in the GPU map after `upper()` and `strip()`. Unknown names return an error listing accepted keys. |
| `wait` | bool | `true` | `true` waits for stdout/stderr. `false` starts the sandbox and returns immediately. |

Each call builds a fresh `debian_slim` sandbox image. The `google-drive` Modal secret is attached to every sandbox. The sandbox entrypoint is the submitted code, so the sandbox stops when that process exits or when `timeout_seconds` is reached.

### `wait=True`

The server waits up to the remaining portion of 540 seconds from the start of the call (at least 5 seconds). It then reads stdout and stderr, appends a non-zero exit code when present, and returns the text. Empty output becomes `(no output)`. Output longer than 20,000 characters is replaced with `...[truncated]...` plus the last 20,000 characters. The sandbox is terminated afterward.

If the wait hits the 540 second cap, the tool returns a timeout message. Other failures return the error text, clipped to 3,000 characters.

### `wait=False`

The tool detaches from the sandbox and returns `sandbox_id`, `timeout_seconds`, and the GPU (or `cpu`). Logs are on the Modal dashboard.

If sandbox creation fails, the tool returns the error text clipped to 3,000 characters.

## Limits

| Limit | Value |
|-------|-------|
| Minimum `timeout_seconds` | 10 |
| Maximum `timeout_seconds` | 86400 |
| `wait=True` cap | 540 seconds |
| Returned output | last 20,000 characters |
| Sandbox start / run error text | 3,000 characters |
| Web function timeout | 600 seconds |
| Concurrent web containers | 5 |
| Minimum `MCP_PATH_TOKEN` length | 24 |

## GPU options

Accepted `gpu` values and the Modal GPU string they map to:

| Requested value | Modal GPU |
|-----------------|-----------|
| `T4` | `T4` |
| `L4` | `L4` |
| `A10` | `A10G` |
| `A10G` | `A10G` |
| `A100` | `A100` |
| `A100-40GB` | `A100-40GB` |
| `A100-80GB` | `A100-80GB` |
| `L40S` | `L40S` |
| `H100` | `H100` |
| `H100!` | `H100!` |
| `H200` | `H200` |
| `B200` | `B200` |

`A10` is an alias for `A10G`. Omit `gpu` to run on CPU.

## Secrets and environment variables

| Name | Where it is used |
|------|------------------|
| Modal secret `mcp-path-token` | Attached to the `web` function. Must provide `MCP_PATH_TOKEN`. |
| Environment variable `MCP_PATH_TOKEN` | Secret URL path for the MCP endpoint. Minimum 24 characters after strip. |
| Modal secret `google-drive` | Attached to each sandbox created by `run_python`. Not attached to `web`. |
| GitHub Actions secrets `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` | Used by `.github/workflows/deploy.yml` to authenticate the Modal CLI. |

## Deploy to Modal

Modal secrets `mcp-path-token` and `google-drive` must already exist in the Modal workspace. Then:

```bash
modal deploy modal_dynamic_mcp.py
```

GitHub Actions workflow `Deploy to Modal` (`.github/workflows/deploy.yml`) runs on push to `main` and on `workflow_dispatch`. It checks out the repo, installs Python 3.12, installs `modal>=1.5,<2`, and runs `modal deploy modal_dynamic_mcp.py` with `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET`.

## Project structure

```
.
├── modal_dynamic_mcp.py          # Modal app, MCP server, and run_python
├── README.md
└── .github/workflows/deploy.yml  # Deploy to Modal on main / manual dispatch
```
