# Installing the Constructable MCP server

These notes are for an AI agent, such as Cline, that is setting up this server for a user.

## What this server is

Constructable is a remote MCP server. There is nothing to clone, build, or run locally: no package, no command, no environment variables, and no API key.

- Address: https://api.constructable.ai/mcp
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE and dynamic client registration. The user signs in to their Constructable account in the browser. A Constructable account is required.

## Steps

1. Open the MCP settings file (`cline_mcp_settings.json`).
2. Add this entry inside `mcpServers`, keeping any servers already there:

```json
{
  "mcpServers": {
    "constructable": {
      "type": "streamableHttp",
      "url": "https://api.constructable.ai/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. Do not add a `headers` block; the client gets a token through OAuth.
4. Complete the sign-in when the client opens it, then select **Confirm** on **Connect MCP client**.
5. To check it works, call `list_organizations`.

## Using it well

- Call `list_organizations` first, and pass the returned organization UUID as `organization_id` on every other tool.
- Use `search_constructable_schema` before writing GraphQL so field names are real.
- Run `mutate_graphql` only after the user clearly asks for a change. Keep write tools out of `autoApprove`.

More detail: https://constructable.ai/api-docs/mcp
