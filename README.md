# ESNY Workiz Connector

ESNY Networks hosts a private Model Context Protocol (MCP) integration for
Workiz. Approved teams can use their existing AI workspace to look up jobs,
check inventory, review messages and invoices, and find Workiz help articles.
This public repository contains documentation, version notices and
credential-free integration templates. It does not contain the server.

**Hosted service: v2.1.2 · December 13, 2026**

- [What changed in the hosted service](CHANGELOG.md)
- [Hosted 2.0](CHANGELOG.md#20--november-2026) · [2.1 expansion](CHANGELOG.md#21--december-2026) · [2.1.2 update](CHANGELOG.md#212--december-13-2026)
- [Connect through Claude, ChatGPT or another MCP client](SETUP.md)
- [Webhook automation and event history](WEBHOOKS.md)
- [Connector v3.0.0 update](CHANGELOG.md#300--source-update) · [Receiver OpenAPI, Postman and n8n files](integrations/README.md)

## Access and downloads

Ask your workspace administrator for access to **ESNY Workiz Connector**.
Hosted users do not need GitHub access, source code or a local installer.
Workspace installation and account authorization are separate steps.
Availability depends on the tools and account permissions your team enables.

There is **no public installer** here. GitHub's **Code → Download ZIP**
downloads the documentation and templates, not the connector. For a local installation,
request an approved package from ESNY Networks.

## Why the version numbers can differ

The [desktop update feed](latest.json) tracks published installer releases.
The release links inside it require private repository access. It is not a
live status endpoint. Hosted updates run on Azure and can ship before a new
installer is published. The version displayed on a workspace plugin can also
differ from the server version.

This is an independent integration by [ESNY Networks](https://www.esny.net).
For Workiz's own documentation, see the [developer reference](https://developer.workiz.com/)
and [Help Center](https://help.workiz.com/).
