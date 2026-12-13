# Hosted setup

[Overview](README.md) · [Version history](CHANGELOG.md) · [Webhooks](WEBHOOKS.md)

Use the **ESNY Workiz Connector** provided by your organization. There is
no server download for hosted access. Only use a connection your administrator
approved. Never paste API keys, authentication codes or webhook secrets
into chat, issues or screenshots.

## Claude Team

1. Select your team workspace and open **Connectors**.
2. Find **ESNY Workiz Connector**. If your organization uses managed
   authorization, the connection can be automatic. Otherwise follow your
   administrator's sign-in instructions.
3. Start a new chat, enable the connector and try the checks below.
   If newly announced tools are missing, ask your administrator to refresh
   the connector's tools list before reinstalling.

## ChatGPT

1. Switch to your organization's workspace and open **Plugins**.
2. Find **ESNY Workiz Connector** in the workspace directory. Install it if
   your administrator hasn't already done so. Select **Connect** and complete
   the organization's authorization flow when prompted.
3. Start a new chat and select the connector with `@`. Dynamic tool discovery
   runs on an authorized connection; an installed plugin alone does not
   confirm data access. Contact your administrator if sign-in is unavailable.

## What gets deployed to ChatGPT?

The hosted server runs on Azure. GitHub Actions deploys the backend there,
not into ChatGPT. An existing ChatGPT plugin connects to the hosted service.
With [dynamic tools](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors#manage-dynamic-tools)
enabled, tool discovery uses each authorized connection and workspace policy.
An administrator may need to refresh or approve changed tools.

As of December 13, 2026, the [ChatGPT Admin API reference](https://chatgpt.com/public/admin/api-reference)
lists plugin lookup, deletion and release-skill listing, but no operation to
create, publish or install a workspace MCP plugin. Use the workspace Admin
Console for initial setup and installation policy.

Where supported, an administrator can opt into [GitHub marketplace sync](https://learn.chatgpt.com/docs/enterprise/plugin-management)
for plugin package updates. This is separate from backend deployment and
does not grant app permissions or connect member accounts. Check web
compatibility before switching: some imported MCP plugins are desktop-only.
This public documentation repository is not a plugin marketplace.

## Other MCP clients

Ask your administrator for the approved hosted HTTPS MCP endpoint and
authentication method. Local extensions are separate products, not required
for hosted use. The hosted service does not distribute server source code.

## Verify your connection

Ask the assistant:

> Use the connector's built-in overview to tell me the running server version.
> Check my profile and report only whether changes are allowed. Do not modify
> anything or display my account details.

Then try:

> Find the official Workiz instructions for creating a webhook. Give me
> the link and the remaining setup steps. Do not create a rule.

If a tool is missing, check the workspace, sign-in status, account
permissions and relevant Workiz add-ons. A correct answer from the built-in
help library does not by itself prove access to live CRM records.
