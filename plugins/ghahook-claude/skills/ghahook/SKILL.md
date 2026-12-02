---
name: ghahook
description: Discover and invoke C# tools exposed by a Grasshopper plugin through the local Ghahook MCP bridge in Rhino or Rhino.Compute. Use it to run the Ghahook.Example walkthrough on desktop Rhino.
---

# Use Ghahook tools

1. Find the Ghahook port for the target Rhino process or Compute worker. The default is `47831`. Check the bridge with `curl --noproxy "*" http://127.0.0.1:47831/tools`, substituting the configured port. Connection refusal usually means the bridge has yet to start or the port is wrong. An empty array means the bridge is up but has no active tools.
2. On desktop Rhino, check that the correct Grasshopper document is active and that it has an unlocked component from the opted-in plugin. In Rhino.Compute, check that the worker has a live `ActivateForCompute` registration. Run the MCP server on the same host as the bridge.
3. Use the Ghahook stdio server registered by your installed plugin. For manual setup, adapt [mcp.example.json](mcp.example.json) to your client using the absolute path to the published `Ghahook.Server.dll`. Keep its dependencies alongside the DLL and match the client process's `GHAHOOK_PORT` to the bridge. The MCP client starts the server.
4. Fetch the current MCP tool list. Use the full name returned by discovery, including any instance suffix, and send named arguments matching the schema. Refresh discovery after changing the Grasshopper canvas or after an inactive-tool error. A timeout can leave an invocation running. Check the outcome before retrying a call that changes state.

Rhino 7 on Windows requires a net48 build of the consuming plugin with Ghahook 0.3.0 or later and its NuGet runtime dependencies. The standalone MCP server runs under .NET 8.

## Example usage

1. Load `Ghahook.Example.gha` with its companion DLLs in Rhino 8 running in modern .NET mode. For a local Windows Debug build, the repository output is `examples/Ghahook.Example/bin/Debug/net7.0-windows/`. If Rhino was launched from Visual Studio and already loads that build, use that session. For a manual installation, copy the plugin and its dependencies together into the Grasshopper Libraries folder and restart Rhino.
2. Open Grasshopper and place an unlocked **Ghahook Example** component from **Ghahook → Demo** on the active canvas. It needs no wiring.
3. Open a chat in the MCP client with the Ghahook server enabled. Run the server on the same host as Rhino and use their shared bridge port, which defaults to `47831`.
4. Refresh the MCP tool list and find the full instance-specific name starting with `sample_scale.`. Invoke it with `{"values":[1,3]}` and check that the result is `[2,6]`. If the tool is missing, check the active canvas and query the bridge's `/tools` endpoint as described above.
