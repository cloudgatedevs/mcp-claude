# Cloudgate Builder

Connect Claude to `https://api.cloudgate.dev/mcp` over native HTTP and OAuth. The
skill library covers focused development and operations workflows through the Cloudgate MCP tool catalog.

## Skills

The plugin includes eleven discoverable skills: one general entry point and ten focused
workflows. The same focused skills ship in the hosted, local and Claude packages.

| Skill | Purpose |
| --- | --- |
| [Cloudgate tools](skills/cloudgate-build/SKILL.md) | Discover capabilities and coordinate work across domains |
| [Building Apps](skills/cloudgate-build-app/SKILL.md) | Build Cloudgate websites, customer apps and PWAs |
| [Building APIs](skills/cloudgate-build-api/SKILL.md) | Build Cloudgate controllers and workflow APIs |
| [Building Agents](skills/cloudgate-build-agents/SKILL.md) | Configure Cloudgate AI agents and their tasks |
| [Setting Up App SSO](skills/cloudgate-setup-sso/SKILL.md) | Register and configure public or server SSO apps |
| [Security](skills/cloudgate-security/SKILL.md) | Review and harden Cloudgate access and security |
| [Audit Logs](skills/cloudgate-audit-logs/SKILL.md) | Investigate Cloudgate activity and entity changes |
| [Running Tests](skills/cloudgate-run-tests/SKILL.md) | Run app checks and Cloudgate API regression tests |
| [Monitoring and Alerts](skills/cloudgate-monitoring-alerts/SKILL.md) | Inspect Cloudgate health and configure alerts |
| [Support](skills/cloudgate-support/SKILL.md) | Investigate tickets and prepare support responses |
| [Building Tech Docs](skills/cloudgate-tech-docs/SKILL.md) | Write technical guides and Cloudgate API docs |

Use a skill directly by its name or describe the outcome naturally. Skills guide the
existing MCP tools; they do not grant permissions or install missing server operations.
The local plugin uses the local server and the hosted plugins keep their hosted connection.
Refresh/update the plugin after these repository changes are published, then start a new
conversation so the client loads the expanded skill list.

## Full Cloudgate access

This plugin uses `/mcp` to expose all tools implemented by the Cloudgate MCP server:
workflows and databases; OpenAPI imports and Auto Proxy; test automation and sample
requests; selectors and code snippets; WebSockets and schedules; metrics and logs;
identity, API keys and security settings; and API documentation. The platform catalog
adds web apps/builds/releases/domains, app store, files and worksheets, AI agents,
support, payments, reports, maintenance, collaboration and tenant administration.

Calls run as your signed-in user in your tenant. Agent Edit, feature permissions,
subscription checks and log masking still apply. Tool availability does not grant
additional permissions. MFA enrollment/recovery, provider checkout and local desktop
actions retain their native interactive flows.

Use `discover_cloudgate_tools` to find feature operations, `get_cloudgate_tool_schema`
for their input contracts, and `execute_cloudgate_tool` to run them. Writes default
to validation without execution; apply authorized changes with `dry_run=false`.
The platform catalog requires the corresponding backend release as well as this
plugin update. If a failed write reports `mayHaveApplied=true`, inspect its state
before retrying. File transfers are bounded at 16 MiB; native limits may be lower.

## Product development

Product development starts with `get_product_build_model`: choose an API, web app or
mobile web app. Templates are an optional way to build faster; you can also start
with your own project from scratch. When you are considering templates, the assistant
presents their demos/screenshots and included features before you choose. An explicit
from-scratch request goes directly to the custom-project path. Both paths use an
isolated cloud workspace for editing, live preview, checks and release preparation.
Mobile uses responsive web with bottom navigation.
The backend and Build runtime must include the product-development release. Linked app
identity, existing permissions and release policies remain required. Browser opening
depends on the client; preview links are the fallback. Browser checks require Playwright/Chromium.

## Cloudgate npm SDKs

The skill includes a [practical SDK reference](skills/cloudgate-build/references/client-sdks.md)
for `@cloudgatedevs/cloudgate-client` (framework-independent API/auth/WebSockets) and
`@cloudgatedevs/cloudgate-client-react` (native platform APIs, React back office and widgets).
It covers imports, configuration, authentication, custom UI, version-matched widget
discovery and verification. SDK choice is independent of template choice. The updated
backend also returns SDK guidance in `get_product_build_model` for clients without this skill.

## Database and identity coverage

The catalog includes key selector creation and restoration, native identity settings,
email configuration, users/roles, and tenant administration. Omitted identity and secret
selector credentials preserve saved values; explicit empty strings clear them.
Database creation supports SQLite, managed SQL Server, and PostgreSQL/MySQL/SQL Server
connection records. SQL uses the selected provider's dialect; MongoDB is unsupported.
Remote connection creation does not provision remote database infrastructure.

## Updating from workflow-only access

Refresh the marketplace, update the plugin, and start a new conversation so the client
reloads its MCP configuration. The installed URL must end in `/mcp`, not
`/mcp/workflow`. For a manually configured connection, change its URL too. Reconnect
and complete OAuth sign-in if prompted. Ask to list schedules or inspect metrics to
check that tools beyond workflows are available. The plugin and connection names
stay the same.

## What you can do

- **Projects & endpoints** — list, create, update, and delete projects (controllers) and
  endpoints (actions/workflows).
- **Workflow graphs** — inspect and edit workflow node graphs: HTTP request nodes, Python
  function nodes, database nodes, decisions, and more.
- **Databases** — create SQLite and managed SQL Server databases, register PostgreSQL/MySQL/SQL Server connections, inspect schemas, create tables, and run provider-native SQL.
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

Product starters now distinguish Business Workspace, Business App, Customer App and Website.
The two business starters share the business SDK. SSO integration examples and complete
App Store products are presented separately; availability comes from the live catalog.
