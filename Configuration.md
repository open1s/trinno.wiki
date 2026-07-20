# Configuration

## Config File Location

Trinno uses `~/.bos/conf/config.toml` (BrainOS core) and `~/.bos/conf/app.toml` (Trinno-specific).

## BrainOS Core Config

```toml
[general]
name = "TRINNO"
version = "1.4.21"
environment = "release"

[global_model]
model = "gpt-4o"
base_url = "https://api.openai.com/v1"
api_key = "sk-..."

[agent]
max_iterations = 100
timeout_seconds = 30

[logging]
level = "trace"
console = false

[sandbox]
enabled = false
```

## Multiple LLM Providers

```toml
[llm.minimax]
model = "nvidia/minimaxai/minimax-m2.7"
base_url = "https://integrate.api.nvidia.com/v1"
api_key = "nvapi-..."

[llm.glm]
model = "nvidia/z-ai/glm-5.2"
base_url = "http://127.0.0.1:11436/v1"

[llm.deepseek]
model = "nvidia/deepseek-ai/deepseek-v4-pro"
base_url = "http://127.0.0.1:11436/v1"
```

## Proxy Configuration

```toml
[proxy]
http_proxy = "http://127.0.0.1:9981"
https_proxy = "http://127.0.0.1:9981"
```

## Remote Skills

Trinno can load skills from remote git repos:

```toml
[[skills_registry.skills]]
name = "Awesome-Journal-Skills"
description = "Research paper skills"
repo = "https://gitee.com/open1s/Awesome-Journal-Skills.git"
ref = "main"
```

## MCP Servers

VS Code MCP servers are configured in `~/.bos/conf/app.toml`:

```toml
[[mcp.servers]]
name = "devel"
type = "stdio"
command = "npx"
args = ["-y", "chrome-devtools-mcp@latest", "--slim", "--headless"]

# HTTP MCP server
[[mcp.servers]]
name = "hello"
type = "http"
url = "http://127.0.0.1:8000/mcp"
```

MCP status is shown in the VS Code status bar.

## Trinno Workspace

Set workspace root via `trinno.chat.trpWorkspace` setting, or let Trinno auto-detect it as the first folder containing 3+ phase directories.

## Next Steps

- See [Development](Development) for build configuration
- See [Home](Home) for feature overview