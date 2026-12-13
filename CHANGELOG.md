# ESNY Workiz Connector — development and release notes

[Setup and access](SETUP.md) · [Webhook guide](WEBHOOKS.md)

## Development update — December 13, 2026

**Organization rollout.** We deployed the connector to ChatGPT Team, with
an OpenAI Admin API key used for workspace administration. Claude and
ChatGPT can share one Azure-hosted connector. We configured Google OAuth
once on the server for browser sign-in, so users sign in with Google
rather than Workiz. Members may still need to authorize their connections.
Claude-managed sign-in remains a separate option.

<a id="212--december-13-2026"></a>

### v2.1.2 — Live on Azure

- **API coverage:** The v2.1 series covers all 151 documented Workiz REST
  v2 operations: 62 reads and 89 permission-controlled writes. The 19
  additions cover inventory, messaging and job and invoice line items.
- **Product documentation:** We refreshed the search index for 565 Help
  Center articles across 30 categories, available in Claude and ChatGPT.
- **Webhook automation:** Six automation skills cover 26 trigger choices.
  Two read-only tools let authorized users in Claude and ChatGPT list and
  inspect event receipts for connected companies.
- **Azure receiver:** Each company's event data is isolated. The receiver
  filters duplicate deliveries and retains event metadata for 14 days.
- **Reliability:** Improved Google sign-in and fixed incomplete technician
  rosters by combining all result pages for jobs and leads.
- **Deployment:** GitHub Actions runs automated tests, authenticates to
  Azure without a stored password, builds the container and verifies the
  deployed version.

<a id="300--source-update"></a>

### MCP v3.0.0 — Development complete, pending deployment

Both read and write tools are now generated from the same OpenAPI 3
specification. This reduces manual updates when Workiz changes its API.

- Added OpenAPI 3.1 support alongside 3.0, including native webhook definitions.
- Added validation for inputs with multiple possible shapes using `oneOf`,
  `anyOf` and `discriminator`.
- Automated detection of changes to endpoints, schemas and webhook
  definitions. Before deployment, the pipeline tests both tool catalogs
  and checks them against the current API specification.
- Published the [Azure receiver's OpenAPI 3.1 specification](integrations/receiver.openapi.json)
  and [read-only Postman and n8n templates](integrations/README.md).

### Compatibility and webhook automation

**Workiz REST v2** is the API we call. **OpenAPI 3.0.0** is the format
Workiz uses to describe it. **MCP v3.0.0** is our connector version.
It supports both OpenAPI 3.0 and 3.1 without changing the Workiz endpoints.

**Webhook activation remains manual.** The connector can draft rules and
guide setup, but an account owner must activate them in Workiz. REST v2
does not expose rule-management endpoints.

**Upgrade note:** Stricter validation in **22 of 89 write tools** may
reject requests that v2.1.2 accepted. Check custom field values, timestamp
formats, text lengths and extra nested fields. All existing read-only tools
remain compatible, and write permission policies are unchanged.

## Earlier milestones

### 2.1.1 — December 13, 2026

- Added a webhook planner and six guided workflows: automation design,
  setup, diagnostics, payload analysis, monitoring and event reporting.
- Documented 26 trigger choices across jobs, leads, estimates, invoices,
  calls and tasks. The planner distinguishes supported rules from missing
  requirements and gives the remaining manual steps.
- Improved client approval information for technician replacements and
  added automated startup and deployed-version checks.

### 2.1 — December 2026

The 2.1.0 development milestone expanded the connector from 132 to **151
documented REST API operations** as checked on December 13: 62 reads and
89 changes. These counts are HTTP method/path combinations, not the number
of tools an individual user sees.

- **Inventory:** locations, stock levels, transfers and returns.
- **Conversations:** inbox search, message history, delivery status and
  permission-controlled SMS and email sending.
- **Jobs and invoices:** add, update and remove line items; support for
  technician expenses on job updates.
- **Help Center:** 565 indexed articles across 30 categories, including
  five new articles and five revisions.
- **Maintenance:** weekly checks for changes to Workiz API definitions,
  webhook payloads and Help Center content. Changes go through review.

Write actions require an authorized account and remain subject to client
permissions and operator restrictions. Some features require Workiz add-ons.

### 2.0 — November 2026

The 2.0.0 milestone expanded the local connector into a **hosted Azure
service** for teams. Members could connect without installing the server
or receiving a company API key.

- Added hosted OAuth, Claude-managed sign-in support, account selection
  by verified email or domain, and per-company keys stored in Azure Key Vault.
- Added performance pay, job and lead notes, item custom fields, invoice
  creation, estimate changes and estimate line items. The November 29
  reference contained 132 operations: 56 reads and 76 changes.
- Indexed 560 Help Center articles and improved FAQ and section search.
- Documented six outbound webhook families. At this stage the connector
  explained webhook setup; it did not receive events.

## Deployment and distribution

The hosted MCP deployment uses GitHub Actions, passwordless Azure federation,
automated tests, container builds and a health check for the expected version.
Workspace clients may need to refresh their tool list after an update.

The [desktop version feed](latest.json) tracks a different distribution
channel. **v1.7.0** was the latest published private installer release as of
December 13, 2026. A hosted release is not an installer download.
