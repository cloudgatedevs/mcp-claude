# Cloudgate Builder

Build and manage **Cloudgate** workflow-APIs directly from Claude. This plugin connects
Claude to your Cloudgate workspace over OAuth and adds the **`cloudgate-build`** skill, so
you can create and edit projects, endpoints, workflow graphs, databases, and more in plain
language.

## What you can do

- **Projects & endpoints** — list, create, update, and delete projects (controllers) and
  endpoints (actions/workflows).
- **Workflow graphs** — inspect and edit workflow node graphs: HTTP request nodes, Python
  function nodes, database nodes, decisions, and more.
- **Databases & data tables** — create SQLite databases, run SQL, and read/insert rows in
  data tables.
- **Templates & cookbook** — start from official platform templates and workflow recipes.
- **Operations** — metrics, action/HTTP logs, schedules, selectors, API keys, and security
  (IP rules, origin validation) — all from chat.

## Requirements

- A Cloudgate account at **[hub.cloudgate.dev](https://hub.cloudgate.dev)**.
- A Claude paid plan (Pro, Max, Team, or Enterprise).

No local runtime or Node.js is required — the connection is a hosted remote MCP server.

## Setup

1. Install the **Cloudgate Builder** plugin.
2. Start a chat and ask, for example, *"List my Cloudgate projects."*
3. Claude opens **hub.cloudgate.dev** for you to sign in and approve access.
4. Once approved, the Cloudgate tools become available and Claude completes your request.

## Authentication & privacy

- Sign-in uses **OAuth 2.1** (authorization code + PKCE) against the Cloudgate authorization
  server. Claude handles the redirect, token storage, and refresh.
- Every request is **scoped to the signed-in user** — Claude only ever sees the projects and
  data in your own tenant, acting as you.
- **No secrets or tokens** are stored in this plugin. Authorization happens entirely through
  the OAuth flow.
- To sign out or switch accounts, ask Claude to *"log out of Cloudgate"* (or use the
  `logout` / `reauthenticate` tools), then run any Cloudgate command to sign in again.

## Connection troubleshooting

This plugin already uses native HTTP and does not run `mcp-remote`. Keep that transport
when updating. The production issuer and protected-resource authorization server must
both be exactly `https://api.cloudgate.dev/`. After a plugin update, start a new
conversation and complete native OAuth sign-in if requested.

## Support

- Website: [cloudgate.dev](https://cloudgate.dev)
- Contact: dev@cloudgate.dev

© Cloudgate Dev LLC
