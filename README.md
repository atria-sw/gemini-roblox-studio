# gemini-roblox-studio

Connect Google Gemini CLI to Roblox Studio through the Studio MCP server,
so Gemini can inspect and edit your place: read scripts, list parts, and
make changes while Studio is open.

## Requirements

- Windows PC with Roblox Studio installed and the MCP server enabled
  (Studio settings -> Assistant -> MCP server).
- Gemini CLI installed and signed in.

## Setup

1. Open Roblox Studio and load your place.
2. Register the Studio MCP server with Gemini CLI (PowerShell):

```powershell
gemini mcp add roblox-studio cmd.exe /c %LOCALAPPDATA%\Roblox\mcp.bat
```

   Or copy `settings.example.json` into your Gemini CLI settings
   (`~/.gemini/settings.json`) and merge the `mcpServers` entry.

3. Start Gemini CLI in your project folder:

```powershell
gemini
```

4. Check the connection inside Gemini CLI:

```
/mcp
```

   You should see `roblox-studio` with its tools listed.

## Example prompts

- "Read ReplicatedStorage.PartData and summarize the part definitions."
- "Explain how the rocket punch and magnet arm scripts work."
- "Find every unanchored part in Workspace and list them."
- "Add a checkpoint pad after the second jump and anchor it."

## Notes

- The MCP server runs locally inside Roblox Studio. Nothing is exposed to
  the network, and no tunnel is needed for Gemini CLI on the same PC.
- Keep Studio open with your place loaded while Gemini works; save with
  Ctrl+S after changes you want to keep.
- For hosted clients that only speak HTTP (claude.ai, ChatGPT), use the
  companion bridge: https://github.com/atria-sw/roblox-studio-mcp-bridge

## License

MIT
