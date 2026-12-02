# Ghahook Agent

Ghahook lets an MCP client call tools exposed by a Ghahook-enabled Grasshopper plugin running in Rhino. This repository bundles the .NET 8 stdio server and two skills for using Ghahook tools and reviewing Grasshopper integration points.

- [Claude Code](#claude-code)
- [Cursor](#cursor)
- [VS Code Copilot Chat](#vs-code-copilot-chat)
- [Local Llama](#local-llama)
- [Verify a live tool call](#verify-a-live-tool-call)

## Before you start

Install the [.NET 8 runtime](https://dotnet.microsoft.com/download/dotnet/8.0) on the machine that runs the client, and verify that `dotnet --list-runtimes` lists `Microsoft.NETCore.App 8.0.x`. The client must be able to find `dotnet` on its PATH. In Rhino, open Grasshopper and activate an unlocked component from a Ghahook-enabled plugin. For the sample, load `Ghahook.Example.gha` with its dependencies in Rhino 8 in modern .NET mode, then place **Ghahook → Demo → Ghahook Example** on the active canvas. The sample component comes from the Ghahook source project.

The MCP client starts `dotnet Ghahook.Server.dll` and sends MCP requests over stdin and stdout. That process talks to the Rhino bridge over IPv4 loopback at `127.0.0.1:47831`. The two processes must share the same loopback. Keep the entire bundled `server/` directory together. For a different port, set the same `GHAHOOK_PORT` in Rhino's environment before launching it and in the stdio process's environment. With a marketplace plugin, set the variable before starting the client so its child process can inherit it. In a manual config, change the string in `env` and restart the server. An explicit Rhino.Compute worker port takes precedence on the bridge side.

For manual Windows setups, run these PowerShell commands. The examples below use `C:/Ghahook-Agent`. Substitute your actual absolute checkout path if you clone elsewhere. Merge the shown server entry into any existing config.

```powershell
git clone https://github.com/ParN126/Ghahook-Agent.git C:/Ghahook-Agent
dotnet --list-runtimes
Test-Path C:/Ghahook-Agent/plugins/ghahook/server/Ghahook.Server.dll
```

## Claude Code

```powershell
claude plugin marketplace add ParN126/Ghahook-Agent
claude plugin install ghahook@ghahook
claude
```

The catalog is [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json). Claude Code loads [`plugins/ghahook-claude/.claude-plugin/plugin.json`](plugins/ghahook-claude/.claude-plugin/plugin.json) and the package's root [`.mcp.json`](plugins/ghahook-claude/.mcp.json). It launches `dotnet` with `${CLAUDE_PLUGIN_ROOT}/server/Ghahook.Server.dll`. Use `/mcp` to see the connection and `/ghahook:ghahook` to load the walkthrough. Refresh the marketplace and update the plugin.

```powershell
claude plugin marketplace update ghahook
claude plugin update ghahook@ghahook
```

Start a new session or run `/reload-plugins` in the current one. The native package targets Claude Code. [Claude Code plugin commands](https://code.claude.com/docs/en/plugins/cli-reference).

## Cursor

The catalog is [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json). Cursor loads [`plugins/ghahook-cursor/.cursor-plugin/plugin.json`](plugins/ghahook-cursor/.cursor-plugin/plugin.json) and the package's root [`mcp.json`](plugins/ghahook-cursor/mcp.json), then launches `dotnet` with `${CURSOR_PLUGIN_ROOT}/server/Ghahook.Server.dll`. Use a local desktop workspace.

### Personal GitHub import

In Cursor desktop, open **Customize → Plugins → Import from GitHub**, enter the repository URL, and install **Ghahook**. In versions that offer the Agent slash command, you can paste this into the Agent input:

```text
/add-plugin https://github.com/ParN126/Ghahook-Agent
```

Approve the plugin and enable its MCP entry in **Customize → MCP** if prompted. Cursor support has reported that personal GitHub imports can stay pinned to the original commit even after Update, Reinstall, or re-import. If your import shows an old version or fails to index, use the manual setup below. [Cursor's report on personal GitHub updates](https://forum.cursor.com/t/plugin-update-version-management-how-are-installed-plugins-updated/166454/8).

### Team admin import and refresh

In [Cursor Dashboard → Plugins & MCPs](https://cursor.com/dashboard/plugins), open **Team marketplaces → New marketplace → Import from a repository** (also labeled **Add Marketplace → Import from Repo**). Paste `https://github.com/ParN126/Ghahook-Agent`, select `main` if asked, review **Ghahook**, and save marketplace access and installation settings. Members find the plugin under **Customize** in the desktop app. Use **Refresh** in the marketplace settings to re-index the repo, or grant the Cursor GitHub App access to the repository and turn on **Enable Auto Refresh**. Have users reload their Cursor windows after the dashboard picks up a new version. [Cursor team marketplace announcement](https://cursor.com/changelog/2-6).

### Manual Cursor stdio setup

Save this as project `.cursor/mcp.json` or user `~/.cursor/mcp.json` (`%USERPROFILE%\.cursor\mcp.json` on Windows). This is also the complete LM Studio configuration below. Enable Ghahook in Cursor's MCP settings. If you've enabled the bundled server, disable it before enabling this entry to avoid duplicate tools. To update the manual installation, run `git -C C:/Ghahook-Agent pull --ff-only` and reload Cursor. [Cursor MCP documentation](https://cursor.com/docs/context/mcp).

```json
{
  "mcpServers": {
    "ghahook": {
      "command": "dotnet",
      "args": ["C:/Ghahook-Agent/plugins/ghahook/server/Ghahook.Server.dll"],
      "env": { "GHAHOOK_PORT": "47831" }
    }
  }
}
```

## VS Code Copilot Chat

Open a local VS Code window, select the **Copilot** harness and **Agent** mode in Chat, then open **Chat: Open Customizations → MCP Servers** to manage Ghahook. Use either native file below. Enter the absolute path visible to that session.

- User configuration is `$COPILOT_HOME/mcp-config.json`, or `~/.copilot/mcp-config.json` (`%USERPROFILE%\.copilot\mcp-config.json` on Windows) if unset. The setup picker calls it **Global → Copilot Global**.
- Workspace configuration is `.mcp.json` at the workspace root. Enable `chat.mcp.workspaceRootConfig.enabled` to offer that destination in guided setup, or edit the file directly.

```json
{
  "mcpServers": {
    "ghahook": {
      "type": "stdio",
      "command": "dotnet",
      "args": ["C:/Ghahook-Agent/plugins/ghahook/server/Ghahook.Server.dll"],
      "env": { "GHAHOOK_PORT": "47831" },
      "tools": ["*"]
    }
  }
}
```

For an editor-managed connection, use **MCP: Open Workspace Folder MCP Configuration** to edit `.vscode/mcp.json`, or **MCP: Open User Configuration** for the current VS Code profile's `mcp.json`. This form uses `servers`. VS Code's legacy Local harness uses it directly, and the editor can forward eligible entries to a Copilot session. Choose one configuration path to avoid registering the same server twice. [VS Code MCP configuration reference](https://code.visualstudio.com/docs/agents/reference/mcp-configuration).

```json
{
  "servers": {
    "ghahook": {
      "type": "stdio",
      "command": "dotnet",
      "args": ["C:/Ghahook-Agent/plugins/ghahook/server/Ghahook.Server.dll"],
      "env": { "GHAHOOK_PORT": "47831" }
    }
  }
}
```

**Execution host.** The Copilot harness launches native stdio entries where the session runs. For WSL, Remote SSH, or a Dev Container, that can be the Linux distro, SSH host, or container. A path visible in WSL under `/mnt/c` does not by itself give a Linux process the Windows Rhino loopback. An SSH host's or container's `127.0.0.1` likewise refers to its own environment. For Windows Rhino, use a Windows-hosted Copilot session in a local VS Code window. If using the editor-managed connection in a remote window, local user-profile stdio entries run locally, while remote user and workspace entries can run remotely. Forwarded entries need working paths and loopback on the destination harness. [VS Code remote MCP guidance](https://code.visualstudio.com/docs/agents/run/manage-mcp-servers#remote-workspaces-and-dev-containers).

**Skills.** From your workspace root, copy both intact skill folders into the workspace's `.github/skills/` directory. They provide instructions for the agent and work alongside the configured server.

```powershell
New-Item -ItemType Directory -Force .github/skills | Out-Null
Copy-Item C:/Ghahook-Agent/plugins/ghahook/skills/ghahook,C:/Ghahook-Agent/plugins/ghahook/skills/ghahook-integration .github/skills -Recurse -Force
```

[VS Code Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills).

## Local Llama

### LM Studio on Windows

1. Install [LM Studio](https://lmstudio.ai/download) 0.3.17 or newer. In model search, choose `lmstudio-community/Meta-Llama-3.1-8B-Instruct-GGUF`, select **Q4_K_M** (about 4.92 GB), and load it in Chat. Look for the hammer icon for native tool use and keep the model's default tool-capable template. [LM Studio's supported tool-use models](https://lmstudio.ai/docs/developer/openai-compat/tools#supported-models).
2. In Chat, open the right sidebar's **Program → Install → Edit mcp.json**. Paste the complete [manual Cursor JSON](#manual-cursor-stdio-setup) into `%USERPROFILE%\.lmstudio\mcp.json`, or merge the `ghahook` entry. Save and enable Ghahook for the chat. [LM Studio MCP setup](https://lmstudio.ai/docs/app/mcp).
3. Ask the model to call the tool and approve the displayed arguments. LM Studio runs inference, starts the Ghahook stdio process, and calls the tool. A separate local API server is unnecessary.

### Continue in VS Code with Ollama

Install [Ollama](https://ollama.com/download) and start the Ollama app. Run the following in a local VS Code terminal on the Rhino machine. If Ollama is running only as a CLI and its server is stopped, run `ollama serve` in a separate terminal first.

```powershell
code --install-extension Continue.continue
ollama pull llama3.1:8b
ollama list
```

Open the Continue sidebar and use the gear next to **Local Config** to edit `%USERPROFILE%\.continue\config.yaml` on Windows or `~/.continue/config.yaml` on macOS and Linux. A complete minimal config is shown below.

```yaml
name: Ghahook Local
version: 1.0.0
schema: v1
models:
  - name: Llama 3.1 8B
    provider: ollama
    model: llama3.1:8b
    apiBase: http://127.0.0.1:11434
    roles: [chat]
    capabilities: [tool_use]
mcpServers:
  - name: Ghahook
    type: stdio
    command: dotnet
    args:
      - C:/Ghahook-Agent/plugins/ghahook/server/Ghahook.Server.dll
    env:
      GHAHOOK_PORT: "47831"
```

Select **Ghahook Local**, choose **Llama 3.1 8B** and **Agent** mode, then approve the call if prompted. Ollama runs the model and returns its requested calls to Continue. The Continue extension launches and calls the Ghahook stdio server, so its extension host needs access to the DLL and Rhino loopback. [Continue MCP configuration](https://docs.continue.dev/customize/deep-dives/mcp) · [Ollama Llama 3.1](https://ollama.com/library/llama3.1:8b).

## Verify a live tool call

With the sample component active, run this from the Rhino host. Use your configured port if different.

```powershell
curl.exe --noproxy "*" http://127.0.0.1:47831/tools
```

Refresh the client's tools or reconnect the Ghahook server. In an Agent chat, ask it to discover the full name beginning with `sample_scale.` and call that tool with `{"values":[1,3]}`. Inspect the actual tool call result for `[2,6]`. The suffix identifies the component instance and can change.

With the component locked or off the active canvas, refresh again. The sample tool should disappear. With Rhino closed, a connection refusal from `curl` is expected, and the stdio server can still start and return an empty tool list. If the client tries a cached tool while the bridge is down, the call reports a bridge connection error. Reopen Rhino or unlock the component and refresh discovery.

Each package carries its own [license](plugins/ghahook/LICENSE) and [third-party notices](plugins/ghahook/third-party).
