# CiteHere MCP

Connect an AI assistant to [CiteHere](https://citehere.com/mcp/) to inspect AI citations, check crawler access and compare competitor keywords. This repository contains connection examples and the public manifest for the hosted service.

[Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/com.citehere%2Fcitehere/versions/latest) · [Server manifest](server.json) · [CLI on npm](https://www.npmjs.com/package/citehere)

## Connect remotely

Choose one client. Sign in through CiteHere when prompted. The hosted server uses Streamable HTTP and OAuth. You do not need the CLI for a remote connection.

| Setting | Value |
| --- | --- |
| Registry name | `com.citehere/citehere` |
| Server URL | `https://citehere.com/api/v1/geo/mcp` |
| Authentication | CiteHere workspace OAuth |

### Claude Code

Run this from the project where you want to use the connector.

```sh
claude mcp add --transport http --scope project citehere https://citehere.com/api/v1/geo/mcp
```

### Codex

```sh
codex mcp add citehere --url https://citehere.com/api/v1/geo/mcp
codex mcp login citehere
```

### Cursor

Merge the `citehere` entry from [cursor.json](examples/cursor.json) into the `mcpServers` object in your project's `.cursor/mcp.json`. Keep existing entries. Reload the client and authorize access.

## Verify access without spending credits

Ask your assistant to run this first.

> Call only CiteHere’s list_projects tool. Show the projects I can access. Do not create projects or start new checks.

An empty list is a valid result for a new workspace. The available tools depend on your permissions. With existing monitoring data, try the following.

> Use list_runs and get_observations to inspect the latest saved run for my selected project. Separate brand mentions from links to my domain. Show the source URLs and identify missing evidence. Use saved answers only.

For a technical audit, replace `example.com` with a site you manage.

> Use audit_site_geo_seo for example.com with includeCrawl set to true and includeSearch set to false. Report crawler access and canonical URL issues. Skip paid tools.

Live answer collection and search data may use workspace credits. Ask for the scope and maximum cost before approving a paid operation. See [pricing](https://citehere.com/pricing/) and the [measurement guide](https://citehere.com/methodology/).

## Local stdio option

Use this if your client requires stdio. Node.js 22 or newer and an internet connection are required. The CLI handles sign-in and transport locally. CiteHere runs the tools in the cloud.

```sh
npm install -g citehere
citehere login
citehere status
citehere tools
```

Merge [local-stdio.json](examples/local-stdio.json) into your client's configuration. If the application cannot find the command, use its absolute path. Enable only one connection per session to avoid duplicate tools.

## Troubleshooting

- An unauthenticated HTTP request returns 401. Complete OAuth from the client and confirm the workspace.
- If the tool list is incomplete, check the account permissions and reconnect. Avoid putting tokens or login links in shared files.
- Before retrying a timed-out paid request, inspect your workspace for a completed run.

[CLI guide](https://citehere.com/cli/) · [REST API](https://citehere.com/rest-api/) · [Citation test cases](https://citehere.com/research/ai-citation-test-cases/) · [Contact CiteHere](https://citehere.com/contact/)
