# Install BeachFinder MCP in Cline

Install BeachFinder as a remote, read-only MCP server. Do not clone or run this repository: it contains public directory metadata and documentation only. The production server is hosted by BeachFinder.

## Required configuration

Use the following MCP server entry:

```json
{
  "mcpServers": {
    "beachfinder": {
      "type": "streamableHttp",
      "url": "https://getbeachfinder.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

No authentication header, API key, command, package install or environment variable is required.

## Cline IDE setup

1. Open the MCP Servers panel.
2. Open Remote Servers.
3. Set the server name to `BeachFinder`.
4. Set the URL to `https://getbeachfinder.com/mcp`.
5. Select `Streamable HTTP`, not legacy SSE or STDIO.
6. Add and enable the server.

If editing Cline's MCP configuration directly, merge the `beachfinder` object above under the existing `mcpServers` object. Preserve every unrelated server entry.

## Cline CLI setup

Run `cline mcp`, choose **Add server**, select the remote Streamable HTTP transport, use the URL `https://getbeachfinder.com/mcp`, and leave headers empty.

## Verification

After connection:

1. Confirm that BeachFinder tools are listed.
2. Call `search_beaches` with a destination such as `Nice` and a limit of `3`.
3. Confirm the result contains BeachFinder URLs and no authentication error.
4. Try: `Compare current available conditions at three beaches around Miami and link every BeachFinder page.`

All tools are public, read-only and rate limited. Do not add credentials. BeachFinder returns planning signals and never declares swimming safe; official closures, flags, lifeguards and local authorities take priority.
