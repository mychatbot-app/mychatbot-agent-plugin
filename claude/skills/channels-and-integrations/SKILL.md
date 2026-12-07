---
name: channels-and-integrations
description: >-
  Inspect, connect, configure, test, disable, or hand off MyChatBot Sales
  channels and integrations or Agents Platform connectors, including Sales
  domains, OAuth apps, and custom MCP servers. Use when external connectivity is
  the primary task.
---

# Configure channels, integrations, and connectors

Load `mychatbot-plugin-basics-claude` and its safety reference first. A saved
configuration, human authorization, live activation, and verified connectivity
are separate states.

## Inspect both platform layers

For Sales, call `list_channels`, `list_integrations`, and the specific Sales
Platform `get_integration` operation. For Agents, read
`get_account_authoring_inventory`. Resolve the assistant/agent and reuse a
healthy account-scoped connection rather than creating duplicates.
Complete `list_channels`, `list_integrations`, and
`get_account_authoring_inventory` before any integration detail lookup or
proposal; a missing Agents inventory cannot be treated as no connectors.

Sales integrations support customer-facing assistants. Agents connectors give
operator/back-office agents tools. Connecting a Sales domain to Agents uses
`connect_sales_platform_connector`; it does not create a Sales integration.

## Sales channels and integrations

Use `channel_get_config_link` or `get_integration_config_link` when setup
requires a dashboard OAuth or credential flow. Do not claim success until a
fresh list/detail read shows the connected state.

`create_website_widget`, `create_website_assistant`, `create_calls_channel_sdk`,
and `connect_telegram` activate customer-facing behavior and require separate
activation approval. Prefer a configuration link for credentials.
If the user explicitly chooses a direct Telegram token flow supported by the
schema, explain that Claude will transmit it to MyChatBot, never repeat it, and
verify only non-secret channel metadata afterward.

`channel_toggle` can disable a live route and needs exact approval in either
direction. Show the exact assistant,
page/channel ID, current state, desired state, customer impact, and rollback.

`channel_detach_personal_whatsapp` removes one Personal WhatsApp number from an
assistant for good, as the dashboard's Revoke does: the number's WhatsApp
session is logged out (MyChatBot's linked device disappears from the phone) and
its connection deleted; the conversations stay. Using the number again needs a
new connection and QR scan. Call it first without `confirm` for its no-change
preview, show that with the alternative (`channel_toggle` off keeps the number
linked and comes back with one switch), get exact destructive approval, then
call it once with `confirm: true`. A refused removal keeps the connection:
report it, never retry in a loop.

`update_integration_trigger` can alter a live integration trigger and has no
version guard. First call it with `confirm=false` to obtain the exact preview.
Show the before/after state and customer-facing effect, obtain exact approval,
then apply once with `confirm=true`. Never infer approval from a broader
integration request.
When trigger work is requested, name the `confirm=false` no-change preview in
the proposal even if required routing details must be clarified first. Do not
ask for trigger-change approval until that preview has been shown.
State that connector authorization uses browser OAuth or another human
authorization flow and that saved configuration is not proof of authorization.

## Website assistant

For a new website, set up the Website assistant (the ask-bar along the bottom of
the page), not the older website widget (`create_website_widget`).

- Create from the site: `create_website_assistant` reads the business's own
  site (`website_url`) and gives the assistant its one Website assistant,
  switched on: name, greeting, input hint, colours, logo, 3-5 quick buttons in
  the site's language, and the site's address as the allowed site. Its `notes`
  say where each field came from and which are guesses; show them, and the
  privacy policy it found (`privacy_url`), before activation approval. Calling
  it again refreshes the look, words, quick buttons and logo from the site and
  keeps every other setting and the owner's allowed sites.
- Get: `get_website_assistant` returns it (on or off, the settings that will
  render, the install code, the dashboard link) or says there is none yet.
- Update: `update_website_assistant` changes single settings with
  configuration approval. Send only what changes; `quick_buttons` and
  `allowed_origins` replace the whole list, so read first. A link in
  `icon_url` (an image, or a page whose logo is used) is copied to MyChatBot.
- Install code: the owner pastes `snippet`, one `<script>` tag, before
  `</body>` on every page, or into the site builder's custom-code box. It
  answers only on its allowed sites. Confirm it on the live site; a saved
  setting is not proof that it is installed.
- `list_channels`, `channel_toggle`, `channel_get_config_link` (type
  `WebAssistant`) and `delete_channel` treat it like any other channel.

## Channel health

`channel_get_health` reads, for every channel or a filtered set
(`assistant_id`, `communication_channel`, `page_id`), what MyChatBot has
stored: on or off and why, whether its assistant is on and why not, when a
customer last wrote and when the business last answered (over the channel's 20
most recently active chats in the last 90 days), open disconnect alerts, and
for Personal WhatsApp the stored sign-in state (`signed_in`, `logged_out` with
its removal date, `never_scanned`, `being_removed`). Only Personal WhatsApp
records why the platform switched a channel off (balance, or WhatsApp logged
the number out); any other channel that is off reads as switched off by hand.
It also lists each channel's newest send refusals (`recent_send_refusals`, at
most 3: replies that a platform refused in the last 7 days, each with the
platform's code where known and a `scope` of `channel`, `customer`, or
`unknown`), and reads `needs_attention` when the last 2 or more were the
channel's own and no reply was confirmed delivered after them. A refusal with
`customer` scope (a closed 24-hour window, a number without WhatsApp) stops one
customer, not the channel.
It makes no live call to Meta, WhatsApp, or any other platform, so a stored
state can lag a change made there: say so when it matters, and confirm a fix
with a fresh read. Read it before `channel_toggle` or a reconnect link, and
never present it as a live connection test.

`channel_get_live_status` is the live check, for one WhatsApp, Instagram, or
Messenger channel (`communication_channel` and `page_id`, optionally
`assistant_id`), asked of Meta with the channel's own stored connection. For
WhatsApp it returns whether Meta lets the number send now (`can_send_message`),
every error Meta names for the number, its WhatsApp Business account, and the
business (a payment-method problem shows there; read `payment`), the quality
rating, and the messaging limit. For Instagram and Messenger it returns whether
the page is subscribed to MyChatBot's app, any missing webhook fields, and who
owns the most recent conversation (`another_app` means MyChatBot receives only
standby events there). It also carries up to 10 recent send refusals. An answer is
reused for 60 seconds and an account has a small budget of live checks: use it
to confirm one channel or a fix made in Meta, not in a loop. When Meta cannot
be asked, `meta.reachable` is false with a `note`; report that, and do not read
it as a broken channel. Changing anything Meta reports happens in the owner's
Meta account, never here.

## API actions and channel options

`api_action_create` gives an assistant a tool that calls the owner's HTTPS
endpoint with the fields it collects (Pro plan or higher). It is live at once on
an active assistant, as is `api_action_attach` to another assistant: preview the
endpoint host, fields, and customer-facing effect and get activation approval.
`api_action_update` changes only the properties given (a `parameters` list
replaces the whole list), with no version history and no dry run: read the
action with `get_integration` (it shows the endpoint's host, not the full URL),
show the before and after, and get exact approval. Attaching also needs Pro or
higher. `send_client_context` sends the
customer's name, phone, and chat to the endpoint; name that explicitly. Header
values (API keys, bearer tokens) are dashboard-only: never ask for them, and
send the owner to Integrations → API Action. An action with header values keeps
its server here (scheme, host, and port); moving it to another one is a
dashboard change.

`set_channel_options` sets one channel's reply delay (0-180 seconds) and
reaction handling, and the dashboard's other channel switches:
`skip_saved_contacts` (Personal WhatsApp, or a WhatsApp Business number that is
also on the WhatsApp Business app: the assistant answers only numbers not saved
in the phone or the app), `follower_check` (Instagram, TikTok: the assistant
can tell whether a customer follows the account), and Instagram's blocked
usernames, changed by `blocked_usernames_add` and `blocked_usernames_remove`
(the assistant never answers or messages them; their existing chats on the page
move to spam, and taking a name off the list does not bring them back).
`list_channels` does not show these values: call `set_channel_options` with
`dry_run: true` and no option to read every option the channel has (`before`),
show the current values with the new ones, and get configuration approval. Blocking usernames moves chats to spam:
name the usernames and that effect in the approval.

## Integrations by key or sign-in, and Custom MCP servers

A Custom MCP server here is a tool source the owner connects to a MyChatBot
assistant or agent in the MyChatBot dashboard. It serves that assistant's work.
It is never added to Claude, and Claude never supplies, types, or installs
its address.

Credentials never pass through a tool or the chat: API keys, header values,
passwords, and sign-ins are entered by the owner in the dashboard. Never ask for
them. If the owner pastes one anyway, do not repeat it; send them to the
dashboard link instead.

- `integration_setup_link` returns the dashboard link that opens one card (a CRM
  by key or sign-in, Spreadsheet Orders, Google Calendar, Custom MCP, the
  built-in Calendar) on one assistant. It also says when the plan or another
  integration blocks it: one CRM per assistant, and Google Calendar never next
  to the built-in Calendar, Altegio, or Wlaunch. When the card is already
  connected it returns the `integration_id` instead. Custom MCP is the
  exception: an assistant can have several servers, so the link is always
  returned. Find a connected server with `list_integrations`.
- After the owner connects it, find it with `list_integrations` and run
  `integration_verify`. It makes one read with the stored credentials (it calls
  the vendor or the owner's server) and changes nothing about the integration;
  the one exception is a Custom MCP server that signs in, whose token it may
  renew and store, as a chat does. One integration can be checked once every
  20 seconds. Report its `status`: `ok`, `needs_owner` (with
  the `fix` and the link), `unreachable` (try later), `failed`, or
  `not_supported`. A saved integration is not proof that it works.
- `integration_attach` puts an integration that is already connected (a CRM, a
  Custom MCP server, Spreadsheet Orders, Google Calendar) on another assistant,
  and its tools go live for that assistant's customers at once: show the
  `confirm=false` preview and get activation approval. Name what customer data
  then leaves MyChatBot. A CRM receives the leads, contacts and orders. A Custom
  MCP server receives what the assistant passes to its tools: the customer's
  messages and the details it collects. `integration_detach`
  takes it off one assistant and keeps the integration and its credentials:
  show the preview, its effect and any warnings (a session export that calls
  the server stops), and get exact approval.
- `custom_mcp_create` needs the Pro plan, an https URL on port 443 or 8443, and
  a unique name. It refuses a URL that carries a credential: a login
  (`user:password@`), a query, or a long code in its path. Never pass such a
  URL; the owner adds that server in the dashboard. Call it first without
  `confirm`. Its preview says what will happen. Show that preview and get
  activation approval, then repeat the same call with `confirm: true`. `ready`: the server answers,
  and the tools it lists (or those named in `tools`) go live on confirm.
  `needs_headers`: the server is saved with no tools on; the owner adds the
  headers on the server's tab, then `integration_verify` lists its tools and
  `custom_mcp_set_tools` switches them on. `sign_in`: nothing is saved, and the
  owner adds the server in the dashboard with Sign in. Results show the
  server's host only; treat a URL's path and query as a possible credential and
  never repeat them. For activation approval of a server, and of every tool
  switched on, say that the assistant will send customers' messages and the
  details it collects to that third-party server.
- `custom_mcp_set_tools` takes the whole list of tools to keep on, by the names
  `integration_verify` shows. Every assistant that uses the server changes at
  once. Show the preview, name the tools the server does not mark read-only and
  the data the newly enabled tools receive, and get activation approval.
- `get_integration` does not return keys, tokens, or the part of a URL that can
  carry one. `credentials_note` says when something was left out.

## Agents connectors and MCPs

- `start_connector_authorization` returns a human OAuth URL. Authorization is
  not complete until later inventory confirms it.
- `connect_sales_platform_connector` enables one exact account-owned Sales
  domain without OAuth.
- `probe_connector` performs a live initialize/discovery handshake only. It
  does not call vendor tools or prove that reads/writes will work.
- `disconnect_connector` can break agents, Business Knowledge, routines, or
  triggers and requires dependency review and exact disconnection approval.

API-key connectors and authenticated custom MCP headers are app-only. Direct the
user to **Agents → Connectors** in the MyChatBot dashboard, where they enter the
address and any secret themselves. Claude may then inspect and probe the saved
connector without asking for header values.

Finish with connected versus merely configured state, enabled agents, probe
evidence, configuration/consent links, credential steps for the human, and live
operations not exercised.
