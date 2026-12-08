# Changelog

## 1.4.1

- A brand's automatic Nitrosend sender is `<name>@nitrosend.net`, no longer `hello@<name>.nitrosend.net`. `nitrosend-setup` describes the new address and selects it with `select_brand_subdomain` alone: the `local_part` choice is gone, because the name is the address.
- After setup, `nitrosend-setup` tells the user their plan once: it relays `billing.plan_note.summary` from `nitro_get_status` in the user's language with the plans link, and brings it up again only if they ask, get near a limit, or the summary changes.
- Bump the Cursor and Grok Build manifests to 1.4.1.

## 1.4.0

- Ship 21 skills, up from 8: the 20 skills of the Nitrosend Claude plugin (2.3.0) plus `email-marketing-bible`. New: `email-brand-kit`, `welcome-email-series`, `abandoned-cart-emails`, `contacts-and-segments`, `signup-form-builder`, `email-platform-migration`, `mailchimp-migration`, `klaviyo-migration`, `email-integrations`, `shopify-email-marketing`, `shared-email-inbox`, `email-deliverability-check` and `agency-client-email`. `setup` and `analytics` are now `nitrosend-setup` and `nitrosend-analytics`.
- Skill names and descriptions are what Cursor's marketplace search matches, so each describes the job in the words people search for (newsletter, abandoned cart, welcome series, migration, deliverability).
- Remove SMS from skill descriptions, skill instructions and the README: SMS is not available to customers.
- `nitrosend-setup` describes the Cursor, Grok Bot and Grok Build connection instead of Claude's.
- Cursor manifest: display name "Nitrosend: AI Email Marketing", a description that names the workflows, shared agent inboxes, the integrations, bring-your-own sending (SendGrid, Amazon SES, Postmark, Resend, Mailgun) and the other agents the same account works in (ChatGPT, Claude, Codex), and search keywords. The Grok Build manifest takes the same description and keeps its brand-only keywords, as xAI's catalog asks.
- Add `scripts/check-plugin.py`, which validates both manifests and every skill before release.
- Bump the Cursor and Grok Build manifests to 1.4.0.

## 1.3.0

- Use the Nitrosend icon, as on nitrosend.com and in the app: the mark on its orange plate, as Cursor asks for logos, rendered at 1024x1024 from the vector master (`assets/icon.svg`). 1.2.0 had brought back the 1.1.0 mark.
- Describe the plugin as nitrosend.com/integrations/cursor does: one prompt scans your site into a Brand Kit, designs your newsletter on brand, drafts your flows and sends you the test.
- README: start with one prompt to paste into Cursor's agent, and link to the generated [MCP tools reference](https://docs.nitrosend.com/mcp) instead of a hand-kept tool table.
- Bump the Cursor and Grok Build manifests to 1.3.0.

## 1.2.0

- Ship eight agent skills (`skills/`): setup, compose-email, send-campaign, build-flow, send-transactional, import-contacts, analytics and an email marketing reference. Cursor, Grok Build and Grok Bot load them with the plugin.
- Use the 858x858 v2 Nitrosend logo.
- Bump the Cursor and Grok Build manifests to 1.2.0.
- Remove em dashes from the README and skills.
- Added a Grok Build manifest (`.grok-plugin/plugin.json`) and a standard
  `.mcp.json` so the same repo installs from the xAI plugin marketplace.
  No change to the Cursor plugin.
- Removed a fixed tool count and clarified the hosted OAuth connection in the Grok Build plugin manifest.

## 1.1.1

- Clarify the Cursor listing around the hosted MCP connection and current email workflows.
- Use the current Nitrosend mark in the marketplace card.

## 1.1.0

- Added an MIT `LICENSE` file (the manifest already declared MIT).
- Documented the full tool surface: 23 → 28 tools. Adds `nitro_inbox`,
  `nitro_inbox_action`, `nitro_manage_outreach`, `nitro_search_docs` and
  `nitro_select_account`.
- Renamed `nitro_ingest_image` → `nitro_ingest` to match the server.
- Switched the default install to a direct remote MCP URL instead of the
  `npx mcp-remote` stdio shim. The shim is kept as a documented fallback.
- Corrected the BYO sending provider list to SES, Mailgun, Postmark, Resend
  and SendGrid.
- Replaced the dead `api.nitrosend.com` documentation link with
  `docs.nitrosend.com`.
- Added support, privacy, terms and security links, and a note that the plugin
  itself is free.
- Grouped the tool table by area and added an agent inbox usage example.

## 1.0.0

- Initial release: Nitrosend MCP server as a Cursor plugin.
