# Cloudbrowser MCP

Cloudbrowser MCP runs supported Playwright tools in a persistent Chrome browser in your Cloudbrowser workspace. A collaborator can follow the same browser in Live View when you share access.

- [Cloudbrowser MCP setup guide](https://cloudbrowser.tv/docs/mcp)
- [API tokens and scopes](https://cloudbrowser.tv/docs/api-tokens)
- [Live View sharing guide](https://cloudbrowser.tv/docs/viewing)
- [Rho setup guide](docs/rho.md)

The Streamable HTTP endpoint is `https://cloudbrowser.tv/mcp`. Use a Cloudbrowser token with the MCP audience, or register a compatible client for OAuth with PKCE. Use `browsers:read` for listing browsers and `browsers:operate` for supported Playwright operations. The hosted Playwright bridge accepts web navigation to HTTP and HTTPS destinations.

This repository contains the public MCP Registry metadata. The service runs at Cloudbrowser.TV.
