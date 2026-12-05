# Databox skills

The ten Databox CLI skills come from [Databox CLI v1.1.0](https://github.com/databox/databox-cli/tree/v1.1.0/skills). They provide agent instructions for the hosted Databox analytics API. Each includes the upstream MIT license.

Install Node.js 18 or newer, then install the Windows-compatible CLI and its npm dependencies:

```powershell
npm install --global databox-cli@1.1.0
databox --version
```

Run `databox auth login` in your own terminal to enter a Databox API key. Keep keys in local credential storage. The hosted [Databox MCP](https://developers.databox.com/docs/mcp/overview) uses its own OAuth authorization.

Register the MCP server in the user configuration:

```powershell
claude mcp add --scope user --transport http databox https://mcp.databox.com/mcp
```

Then select the server in Claude Code's `/mcp` menu and complete the OAuth sign-in.

The `databox-warehouse` skill covers [Doctacon Databox](https://github.com/Doctacon/databox), a separate data warehouse. Clone that project and follow its installation guide for the version you use. Keep warehouse credentials and datasets out of this repository.
