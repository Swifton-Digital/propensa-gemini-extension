# Propensa for Gemini CLI

[Propensa](https://www.propensa.com) is a commercial real estate CRM for brokers (CRE CRM). This Gemini CLI extension connects Gemini CLI to Propensa's hosted MCP server, so Gemini can work directly in your Propensa account: properties, clients, leases, deals, milestones, follow-ups, and commissions.

The server runs at Propensa. There is nothing to install or run locally.

- **Endpoint:** `https://www.propensa.com/api/mcp/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth. You sign in with your Propensa account the first time the server connects.
- **Registry name:** `com.propensa/crm`
- **Docs:** https://www.propensa.com/connect

## Install

    gemini extensions install https://github.com/Swifton-Digital/propensa-gemini-extension

Restart Gemini CLI after installing. When the Propensa server connects, sign in with your Propensa account and approve the permissions.

## What it can do

- **Properties:** create, search, and update property records, linked to owners and tenants.
- **Clients and contacts:** look up and update owners, tenants, buyers, and other contacts.
- **Deals:** move deals through your pipeline, with the deal at the center and contacts, properties, and leases attached.
- **Leases:** track lease terms and expirations.
- **Milestones and follow-ups:** add notes, set reminders, and see what's due.
- **Commissions:** track commissions on each deal.

A connected assistant acts as you and can only reach the properties, clients, and deals you already work on. Nothing can be deleted through the assistant.

## Example prompts

- "Add a note to the owner of 12 Main St that I called today and remind me to follow up in two weeks."
- "Which leases expire in the next 90 days?"
- "Show my open deals and the next milestone on each."
- "What commissions are expected to close this quarter?"

## Requirements

A Propensa account. Sign up at https://www.propensa.com.

## Support

Questions or issues: support@propensa.com, or open an issue in this repository.

Propensa is operated by Swifton Digital, Draper, Utah.
