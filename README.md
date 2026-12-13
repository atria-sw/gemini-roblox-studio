# gemini-roblox-studio

Connect Google Gemini (CLI) to Roblox Studio through the Studio MCP server.

## Setup

1. Open Roblox Studio and enable the MCP server (Assistant settings).
2. Register it with Gemini CLI:

```powershell
gemini mcp add roblox-studio cmd.exe /c %LOCALAPPDATA%\Roblox\mcp.bat
```

3. Start Gemini CLI in your project folder and ask it to inspect the place.

## Notes

- The MCP server runs locally inside Roblox Studio; nothing is exposed to
  the network.
- Keep Studio open with your place loaded while Gemini works.

## License

MIT
