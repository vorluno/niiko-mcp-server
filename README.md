# niiko-mcp-server

The remote MCP server of niiko. Connect Claude — or any MCP client that speaks OAuth — and every action you grant becomes a tool.

[![mcp](https://img.shields.io/badge/MCP-2025--06--18-555?style=flat-square)](https://modelcontextprotocol.io) ![transport](https://img.shields.io/badge/transport-Streamable_HTTP-0969da?style=flat-square) ![auth](https://img.shields.io/badge/auth-OAuth_2.1_%2B_PKCE-0969da?style=flat-square) [![tools](https://img.shields.io/badge/tools-13-2C6440?style=flat-square)](#the-tools-today) ![license](https://img.shields.io/badge/license-MIT-0969da?style=flat-square) [![generated](https://img.shields.io/badge/generated_from_plan-6c3240a7b22d-555?style=flat-square)](https://developers.niiko.org)

**The server does not live in this repository, on purpose.** It runs inside the niiko application
(`apps/web/app/api/mcp`), because the token is validated by the same identity system that signs people in —
a server in another process would turn a permission boundary into a network call. What this repository is: the
door. How to connect, which tools there are, and where to report something. Generated from the same plan as the
SDKs (plan `6c3240a7b22d`).

## Connect

```
https://niiko.org/api/mcp
```

| | |
|---|---|
| **Transport** | MCP over HTTP (Streamable HTTP), protocol `2025-06-18`. |
| **Authentication** | OAuth 2.1 with dynamic client registration and PKCE. Discovery at `https://niiko.org/.well-known/oauth-authorization-server`. Any MCP client that speaks OAuth registers itself. |
| **Consent** | Always through a niiko screen where the person picks **one workspace** and **which actions** to grant — one by one, none checked by default. A token is one person × one workspace × the actions ticked. What the client asks for in `scope` is informational; what it receives is what was ticked. |
| **Revocation** | *Administration → Security → Connected applications*. Immediate. |

### Claude

In Claude (Desktop, web or Code): **Settings → Connectors → Add custom connector**, paste the URL above, and
follow the consent screen. In Claude Code:

```bash
claude mcp add --transport http niiko https://niiko.org/api/mcp
```

> [!IMPORTANT]
> Besides the authorization, **every action needs the workspace owner to have switched it on** in
> *Administration → Permissions*. Authorizing a client switches nothing on — they are two decisions made by
> different people.

## How it answers

Every tool returns JSON text with **one of three** outcomes:

| `status` | Meaning |
|---|---|
| `done` | The action happened. `output` carries the result. |
| `refused` | It did not happen. `reason` names why and `detail.message` says what to do — the candidates of an ambiguous name, the stages that do exist, why a template is not valid. |
| `pending_approval` | It is waiting for a human signature. Do not retry. |

This server **exposes verbs, not rows**: there is no way to list clients or to read invoices. A model that
needs to know something asks the person; a model that needs to do something calls a tool.

## The tools today (13)

| Tool | Action | What it does |
|---|---|---|
| `miira_lead_create` | `miira.lead_create` | Creates a new lead in the workspace CRM from its contact details. If a matching one already exists it is not duplicated: the reply is `ambiguous` with the candidates. |
| `crm_call_logged` | `crm.call_logged` | Logs what was discussed in a call on a client's record, naming the client; optionally creates the follow-up with its date. Reads nothing and calls no one. |
| `crm_owner_assigned` | `crm.owner_assigned` | Changes who owns a client, naming the client and the team member (by name or email). If either is ambiguous it refuses with the list. |
| `crm_stage_moved` | `crm.stage_moved` | Moves a client's open deal to another pipeline stage, naming the client and the stage. Creates no deals: with no open deal it refuses, and with several it refuses with the list. |
| `kiipu_invoice_proposed` | `kiipu.invoice_proposed` | Prepares an invoice as a DRAFT for a client named by name, with its lines and taxes. Does NOT issue it, does NOT number it and does NOT count as debt: a person reviews and issues it in Kiipu. Does not create the client if it does not exist. |
| `crm_task_created` | `crm.task_created` | Creates a reminder (a task with date and time) on a client named by name. Does not log a call: that is crm.call_logged. Does not create the client if it does not exist. |
| `crm_deal_created` | `crm.deal_created` | Opens a new deal in the pipeline for a client named by name, with a title, an optional value in USD, an optional stage (by name; without it, the first one) and an optional owner. Does not check for other open deals: it returns how many remain so a duplicate is visible. Does not win or lose it: that is crm.stage_moved. |
| `crm_note_added` | `crm.note_added` | Saves a note on a client's record, naming the client: something to know next time, with no call and no date. For a call use crm.call_logged; for a dated reminder, crm.task_created. |
| `crm_contact_added` | `crm.contact_added` | Adds a person (name, and optionally email, phone and role) to a client's record, naming the client. Does not make them the primary contact and does not create the client. If someone with that email or phone already existed, the reply says so but does not block it. |
| `miira_broadcast_quoted` | `miira.broadcast_quoted` | Quotes sending the SAME WhatsApp message to several clients named by name (up to 50). Sends NOTHING: per client, it says whether the text goes as-is (24-hour window open, free), whether an approved template is needed and what it costs, or why that client cannot be messaged. Returns a signed quote valid for 15 minutes; to send, call miira.broadcast_sent with it. Show the quote to the person first. |
| `miira_broadcast_sent` | `miira.broadcast_sent` | Sends the WhatsApp broadcast quoted by miira.broadcast_quoted, exactly to whom and how the quote said. If anything changed (window, consent, rate) it refuses with a new quote to confirm again. Costs money when templates are involved: do not call it without the person having seen the cost. |
| `kiipu_draft_voided` | `kiipu.draft_voided` | Voids a DRAFT invoice (one created with kiipu.invoice_proposed and not yet issued), by its id or by the client's name when it is their only draft. Does not void issued invoices: that is for a person in Kiipu. |
| `kiipu_payment_reported` | `kiipu.payment_reported` | Leaves in the Kiipu approval queue the notice that a client (by name) paid a given amount of an open invoice. Does NOT apply the payment and touches no balances: a person checks it against the bank and applies it. If the client has several open invoices the number must be given. |

The full catalog, with the input schema of each tool exactly as the server announces it, is in
[`tools.json`](./tools.json). The API behind it: [developers.niiko.org](https://developers.niiko.org).

## What it does not do

| Not included | Why |
|---|---|
| **Run locally** | The token is validated by niiko's identity system; a local copy would have to be trusted with it. Connect to the remote server. |
| **Resources or prompts** | Only tools. Data stays in the workspace, and the person's screen is the resource. |
| **API keys** | The MCP server authenticates people, through OAuth. Integrations that hold an `nk_…` key use the [SDKs](https://developers.niiko.org/#clients) or the [CLI](https://github.com/vorluno/niiko-cli). |

## Support

| | |
|---|---|
| **Versioning** | Semantic. Every visible change is in the [changelog](https://developers.niiko.org/#changelog) of the API reference. |
| **Regeneration** | This repository is generated from the niiko action manifest. When an action opens or a contract changes, a new version is published — nothing here is edited by hand. |
| **Issues** | [vorluno/niiko-mcp-server/issues](https://github.com/vorluno/niiko-mcp-server/issues) — a fault of the API itself starts at [developers.niiko.org](https://developers.niiko.org). |
| **Security** | `security@vorluno.dev` — first response within 48 hours, patch or plan within 7 days. |
| **Issues here are open** | This is the place for anything that happens while connecting an MCP client. What belongs to an action's contract is fixed at the source and linked from here. |

## Related

- **[@vorluno/niiko-sdk](https://github.com/vorluno/niiko-sdk-typescript)** — the TypeScript client, same plan.
- **[niiko (Python)](https://github.com/vorluno/niiko-sdk-python)** — the Python client, same plan.
- **[niiko-cli](https://github.com/vorluno/niiko-cli)** — the same actions from the terminal.
- **[n8n-nodes-niiko](https://github.com/vorluno/n8n-nodes-niiko)** — the same actions as an n8n node, also usable as an AI Agent tool.
- **[developers.niiko.org](https://developers.niiko.org)** — the API reference this is generated alongside.

<sub>Built and maintained by <a href="https://vorluno.dev">Vorluno</a>, a software studio in Panama, and generated from <a href="https://niiko.org">niiko</a>'s production action manifest — the same one the server enforces. MIT.</sub>
