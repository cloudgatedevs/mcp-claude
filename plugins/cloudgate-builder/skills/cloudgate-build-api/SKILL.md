---
name: cloudgate-build-api
description: Build or update Cloudgate controllers, API Actions, workflow graphs, database and external-service integrations. Use for tenant API MCP servers, publishing tools, managing collections and connecting AI clients to workflows.
---

# Building APIs

Read [platform operations](../cloudgate-build/references/platform-operations.md).
Cloudgate's user-facing terms are **Controller** and **Action**; tools retain names
such as `project_id`, `endpoint_id`, `list_projects` and `list_endpoints`.

## Give an AI client access through tenant API MCP

Keep the Builder OAuth connection for administration. Call
`list_cookbook_recipes(search="mcp")` and `get_cookbook_recipe(recipe_id="tenant-api-mcp")`.
This guide needs no template, clone or workflow edit.

1. Call `discover_cloudgate_tools(feature="tenant_api_mcp")`. For each available operation,
   read `get_cloudgate_tool_schema` before `execute_cloudgate_tool`. Start with
   `tenant_api_mcp.get` and `tenant_api_mcp.action_details` in the requested environment.
2. Review the Action revision, authentication, visibility, effect, input mappings and
   allowed response fields. Preserve workflow access checks. Use `tenant_api_mcp.publish`
   for an individual tool, `tenant_api_mcp.save_settings` for server settings or cookbook,
   and `tenant_api_mcp.save_collection` for a named toolset.
3. Stay within the user's scope for writes, publication and production access. Saving or
   removing a shared collection affects **both** environments. It never releases a workflow.
   Check affected connections before `tenant_api_mcp.remove`, `tenant_api_mcp.remove_collection`
   or `tenant_api_mcp.revoke`. Preview writes with `dry_run=true`, apply authorized changes
   with `dry_run=false`, then re-read the catalog.
4. Hand the AI client the returned tenant URL for the requested toolset and environment.
   Check for paused tools. The client uses the workflow's credentials or tenant IdP sign-in
   when required. Keep Builder tokens and caller secrets out of chat and cookbook text.

## Resolve the contract and existing resources

Identify the intended controller/action, method, inputs, response, caller identity
and sandbox/production target from the request and live state. List existing resources
before creating duplicates. Read `get_workflow_execution_model` and the action graph.
Use an existing cookbook or platform template when it fits the requested API; inspect
its structure first. OpenAPI imports use `get_import_agent_model` and an import preview.

## Edit safely without replacing unrelated behavior

- Check `get_workflow_edit_state`; use `begin_workflow_edit` for a published-only
  action. An authorized edit does not require making a duplicate controller.
- Prefer structured `add_*_workflow_node` tools. Discover valid node types rather
  than inventing MarketIds, scripts or graph fields.
- For a full graph update, fetch `get_workflow_graph(include_scripts=true)`, retain
  a recovery copy, preserve branches, SQL, scripts and bodies, then run
  `validate_workflow_json` before `update_endpoint`. A slim inspection graph is
  insufficient for replacement. Do not overwrite structured edits with a stale graph.
- For data, read `get_database_model`, search `list_databases`, and inspect tables
  and schema. Use `referenceId` with the selected provider. SQLite, PostgreSQL, MySQL
  and SQL Server have different dialects; do not impose SQLite syntax on remote SQL
  or replace an existing database with a new one. Remote registration is not provisioning.
- Preserve caller authorization and server-side secrets. Follow the identity model
  for IdP-authorized actions; do not trust a user ID supplied in a body/query as the
  authenticated identity. Do not remove authentication to make an integration test pass.

## Exercise the intended contract

Use [Running Tests](../cloudgate-run-tests/SKILL.md) for saved sample requests,
authentication checks and repeatable tests. Cover the relevant successful, invalid-input
and denied-access cases without triggering unrequested external actions.

Publish an authorized draft through the native tool. Publishing to the shared sandbox
and preparing a production candidate are different outcomes: an awaiting-review
production release need not stop sandbox verification. Inspect actual release state
and complete required approval flows before claiming production is live.

Return the verified action URL, environment, behavior and checks. Use returned gateway
URLs, including tenant/controller segments, rather than assembling a guessed URL.
For a product spanning app and API, attach the actual controller IDs through the
[product lifecycle](../cloudgate-build/references/product-lifecycle.md).
