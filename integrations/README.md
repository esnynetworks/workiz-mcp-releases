# Workiz webhook receiver integrations

These files describe the receiver, not the Workiz CRM API. They contain no
working endpoint or credentials. Importing them does not enable a webhook,
install an MCP connector or grant access to an account.

- [OpenAPI 3.1 JSON](receiver.openapi.json) describes the receiver's HTTP
  contract. Its version follows the receiver, independently of the release
  bundle. It includes an **ingress POST** intended for Workiz only. Do not
  expose the whole specification as an agent's actions or run it as a test.
- [Postman Collection v2.1](receiver.postman_collection.json) contains only
  health, list and detail GET requests.
- [n8n workflow](receiver.n8n.json) is inactive and manual. It reads one
  page and reports its size and whether another page is available.

## Before connecting

Have the operator provide your approved HTTPS receiver origin and a
**different read-only bearer credential for each platform**. Credentials
select the company; there is no account selector. Replace
`https://receiver.invalid` privately, with no trailing slash or path.
Verify the destination before attaching a credential. Use only the
platform's credential store. Never put secrets in URLs, variables exported
with a collection, workflow JSON, chat, logs or shared examples. Do not use
the inbound Auth Key, a CRM API token or a CRM connector access token.
Treat event IDs and responses as private. Review execution history and
retention settings before reading data.

## Postman

1. Import the collection file into a private workspace. Set `baseUrl` to
   the approved origin. The health request uses **No Auth**; `ok` only
   means the process responds.
2. In a Postman client supporting local Vault, create `receiver-reader`
   with the reader token alone, without the `Bearer` prefix. Restrict the
   secret to the approved receiver host. The two event requests already
   reference `{{vault:receiver-reader}}`. Keep redirects disabled.
3. Send the list request. If `items` is nonempty, set `eventId` locally
   to one returned `id` (not `recordId`) before sending the detail request.
   Enable optional query parameters only when populated. Clear the local
   ID after use. Do not share a configured export or saved responses.

## n8n

1. Use **Import from File** in a private workflow. Keep it inactive.
   The template uses Manual Trigger, HTTP Request 4.2 and Edit Fields 3.4.
2. In **List events**, replace just the origin, keeping `/v1/events`.
   Select **Generic Credential Type → Bearer Auth**. Create or select an
   n8n credential with this platform's reader token, without the `Bearer`
   prefix. No credential is preselected in the file.
3. Execute manually. **Summarize page** returns `pageCount` and `hasMore`,
   not an all-time total. The HTTP node still sees the page. Do not pin
   its output or share execution data. There is no schedule, forwarding,
   messaging or CRM write.

## HTTP and MCP boundaries

- `GET /v1/events` returns metadata newest receipt first. Optional filters:
  `family` (`job`, `lead`, `estimate`, `invoice`, `call`, `task`), `since`
  (inclusive receipt timestamp with timezone), `limit` (1–100, default
  25) and `cursor`. Reuse `nextCursor` with the same company and filters
  until it is absent. An empty page is valid and does not prove delivery.
- `GET /v1/events/{id}` returns one receipt. Visibility expires after 14
  days. A missing, expired or inaccessible event returns 404. Neither
  read returns the raw Workiz snapshot.
- `POST /v1/hooks/workiz/{route}` is a **Workiz delivery destination**,
  not an automation client request. A company owner configures the
  assigned route and its dedicated inbound Auth Key privately in Workiz.
  New deliveries return 202; recognized duplicates return 200. Neither
  proves forwarding or guarantees retries. Do not send production test
  deliveries.
- `/mcp` on the receiver uses **Streamable HTTP** with a reader bearer
  and an MCP client. It exposes `workiz_list_webhook_events` and
  `workiz_get_webhook_event` only. It is described in `x-mcp-transport`,
  not modeled as REST. It is not a webhook destination or an OAuth
  endpoint. A separate CRM connector or OAuth bridge needs its own
  authorization and mapping; installing it does not provision a reader.

For 400 check filters, cursor and ID. For 401 check the credential's
purpose and binding with the operator. For 429 respect `Retry-After`;
for 503 defer reads. To disconnect, remove the platform credential and
have the operator revoke that reader. This does not disable a Workiz rule.
