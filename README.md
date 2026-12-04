# Cloudgate — Claude Plugin

This repository packages the **Cloudgate Builder** plugin for the Claude plugin directory.

It connects Claude to Cloudgate (`api.cloudgate.dev`) as a hosted remote MCP connector over
OAuth at `https://api.cloudgate.dev/mcp`, and adds eleven skills: a general entry point
and focused workflows for apps, APIs, agents, SSO, security, audit logs, testing,
monitoring/alerts, support and technical docs. Feature operations
are discovered on demand and retain the signed-in user's existing permissions. See the
[plugin guide](plugins/cloudgate-builder/README.md) for updating from workflow-only access.

App-user SSO setup is available through the `sso` feature in the platform catalog
and the Setting Up App SSO skill. This needs the corresponding Cloudgate server
release; updating a plugin alone does not install backend operations.

## Contents

```
.claude-plugin/marketplace.json        # marketplace manifest (root)
plugins/cloudgate-builder/
  .claude-plugin/plugin.json           # plugin manifest
  .mcp.json                            # remote MCP connector (type: http)
  README.md                            # plugin readme
  skills/*/SKILL.md                    # general entry point + ten focused skills
```

## Install

Add this marketplace in Claude (Customize → Plugins → Add marketplace → from a repository),
then install **cloudgate-builder**. Start a chat and ask to list your Cloudgate projects to
sign in.

© Cloudgate Dev LLC
