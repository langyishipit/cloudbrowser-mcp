# Cloudbrowser for Google Antigravity

View the names and statuses of browsers in your Cloudbrowser workspace and check browser runtime usage. The plugin connects to Cloudbrowser's hosted MCP service. It provides inventory and usage views.

## Set up

1. In Cloudbrowser, create an [API token](https://cloudbrowser.tv/docs/api-tokens) with only the `browsers:read` scope.
2. From the Cloudbrowser MCP repository root, run `agy plugin install ./plugins/antigravity`.
3. In `/plugin`, enable Cloudbrowser and paste the token into its credential field.

Ask Antigravity to list your running browsers or summarize current billing-period usage. The plugin configures only `list_browsers` and `cloudbrowser_get_usage`. Cloudbrowser validates the token and workspace membership on each request.

The token is sent to `https://cloudbrowser.tv/mcp` using the Bearer header. You can revoke it in Cloudbrowser's API Tokens settings.

The plugin files in this directory use the [MIT License](LICENSE). Cloudbrowser branding belongs to Cloudbrowser.
