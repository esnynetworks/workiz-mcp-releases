# ESNY Workiz Connector — hosted release notes

Source updates and hosted deployments are listed separately. [Setup and access](SETUP.md) · [Webhook guide](WEBHOOKS.md)

## 3.0.0 — source update

- **API tooling:** Generated read and write tools, automated validation
  before deployment, and support for OpenAPI 3.0/3.1 inputs including
  `oneOf`, `anyOf` and `discriminator`. Workiz REST remains v2.
- **Webhooks:** [Receiver OpenAPI contract, Postman collection and n8n workflow](integrations/README.md).
  Activation still requires an owner in Workiz.
- **Documentation gaps:** The Help Center lists four webhook families.
  The API spec adds calls and tasks.
  Despite documented GET parity, the webhook schemas omit job/lead
  `attachments` and job line-item `customFields`.

This update does not change hosted permissions or announce a new installer.

## 2.1.2 — December 13, 2026

- Job and lead team lookups now combine paginated results into one roster.
- Interactive sign-in uses Google when configured, rather than sending
  users to the ordinary Workiz dashboard. Claude-managed authorization
  remains a separate option.
- The separate Azure webhook receiver is live. Connected companies can
  list and inspect deduplicated event receipts through two optional
  read-only tools. Delivery requires a rule activated by the Workiz owner.
- The hosted MCP and the receiver are separate deployments. An integration
  can read event metadata without receiving the server's source code.

## 2.1.1 — December 13, 2026

- Added a webhook planner and six guided workflows: automation design,
  setup, diagnostics, payload analysis, monitoring and event reporting.
- Documented 26 trigger choices across jobs, leads, estimates, invoices,
  calls and tasks. The planner distinguishes supported rules from missing
  requirements and gives the remaining manual steps.
- Improved client approval information for technician replacements and
  added automated startup and deployed-version checks.

## 2.1 — December 2026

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

## 2.0 — November 2026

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
