# Workiz webhooks and event history

[Overview](README.md) · [Hosted setup](SETUP.md) · [Version history](CHANGELOG.md)

The hosted connector helps plan automations. A separate Azure receiver
accepts events for configured companies. A plan, a saved rule, a received
event and a completed downstream action are four different things.

## Example: notify dispatch of missed calls

Ask the assistant:

> Prepare a rule for missed calls. Check whether Workiz supports the exact
> trigger and tell me what the account owner still needs to do.

The planner checks the trigger and suggests **Call → is missed → post
webhook immediately**. Verify the option is available in your account.
Receiving the event does not itself notify dispatch; that requires a
separately configured destination.

## Activate a rule

1. Have your administrator provision the receiver for your company and
   confirm that the destination is approved to receive the record.
2. In Workiz, open **Settings → Integrations → Developer → v2**. Check
   existing webhooks for an equivalent rule, including paused rules.
3. Choose **Create new → Webhook**, enter a title, and select the exact
   record, event and conditions. Supported families include jobs, leads,
   invoices, estimates, calls and tasks. Availability varies by account.
4. The account owner enters the private receiver URL and matching webhook
   Auth key directly in Workiz. Do not use the MCP server URL, a GitHub
   link or a Workiz API key. Review the rule before **Add automation**.
5. After a naturally occurring matching event, check **Developer → View
   Logs → Type → Webhook**. Confirm both the HTTP result and receiver
   receipt. Verify any downstream action separately.

## Read receipts

Authorized connections can use `workiz_list_webhook_events` and
`workiz_get_webhook_event` where enabled. Other approved systems can use
the receiver's authenticated HTTPS feed. The receiver keeps deduplicated
event metadata for 14 days, not entire CRM records. It is not a complete
log of attempted or failed deliveries.

Workiz's [webhook instructions](https://help.workiz.com/hc/en-us/articles/39192462158993)
describe manual setup. The [public REST reference](https://developer.workiz.com/)
documents outbound payloads, not operations to create or edit webhook rules.
