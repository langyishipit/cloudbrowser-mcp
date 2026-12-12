# Connect Cloudbrowser MCP to Rho

Cloudbrowser MCP exposes browser and workspace tools for a hosted Chrome session. This guide verifies discovery with a read-only token. For browser navigation or lifecycle actions, use the token scopes required by the specific tool. [Cloudbrowser MCP reference](https://cloudbrowser.tv/docs/mcp)

1. In the Cloudbrowser Console, create an [API token](https://cloudbrowser.tv/docs/api-tokens) with `browsers:read` and an expiry suitable for your test.
2. Add the following server to `~/.rho/config.toml`.

```toml
[mcp.servers.cloudbrowser]
transport = "streamable_http"
url = "https://cloudbrowser.tv/mcp"
headers_from_env = { Authorization = "CLOUDBROWSER_RHO_AUTHORIZATION" }
```

3. Set `CLOUDBROWSER_RHO_AUTHORIZATION` in the environment that starts Rho. Its value is the complete `Bearer <token>` header value. Keep it out of the configuration file and your command history. [Rho MCP configuration](https://matthewyjiang.github.io/rho/integrations/mcp)
4. Check that the server connects and lists the tools.

```sh
rho mcp show cloudbrowser --connect
```

The server advertises its catalog at discovery time. A tool appearing in the list does not grant that tool's scope. With the read-only token, start with `cloudbrowser_get_capabilities` or `list_browsers`. Revoke a disposable token after testing.
