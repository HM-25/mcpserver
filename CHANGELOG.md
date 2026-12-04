# Changelog

Public summary of MCP Server releases. Full release packages are available to subscribers via [omnicom.digital](https://www.omnicom.digital/en/our-services/methodologies-and-tools/glpi/plugins-for-glpi/). Security fixes are published as free security releases for everyone on [GitHub Releases](https://github.com/OMNICOM-Digital/mcpserver/releases); their advisories are public in [Security Advisories](https://github.com/OMNICOM-Digital/mcpserver/security/advisories).

## Support line and release convention

- **Support period:** every release is supported for five years from its release date on [GitHub Releases](https://github.com/OMNICOM-Digital/mcpserver/releases); the 1.x line runs until **2031-12-04** and moves with every release. A security release does not restart the support period of the release it fixes.
- **Feature releases** (`1.x.0`, roughly monthly): new tools and features that fit the existing permission and write-confirmation model. They stay in the 1.x line (each with its own five years of support) and are delivered to subscribers.
- **Patch releases** (`1.x.y`): fixes only, no new features.
- **Security releases:** a patch release that fixes a vulnerability, published as a GitHub Release with the fix as a patch file (and in the release notes), plus a Security Advisory. Free for everyone; it contains the patch, not the full plugin. Subscribers also get the full release through the Support Portal.
- **Tags** are the plain version number without a prefix (for example `1.8.1`), matching the version in `setup.php` and `mcpserver.xml`.
- Entries prefixed **Security:** fix a vulnerability or close a security gap.
- A new line (2.0) is opened only if the security model, authentication or intended use changes substantially; it gets its own support period, announced in advance.

## 1.9.0

- Requires GLPI 11.0.11 or newer (up to 11.9.x). No GLPI core patch is needed any more
- Write previews laid out like GLPI: in AI clients that support MCP Apps (Claude web and desktop, Microsoft Copilot Studio and others) a write waits for approval in a view that looks like the GLPI form, timeline item, actors or knowledge base article, with before and after values for updates. Approval is given with the buttons in the view. Clients without MCP Apps get the same preview as formatted text and approval in chat
- A write that GLPI would refuse is refused in the preview, with the reason, before anything can be approved
- Writes via AI: Setup > MCP Server lists every write that waited for approval (written, cancelled or failed) with date, user, tool and object. Records are kept 90 days by default (1 to 3650)
- Connectivity: Setup > MCP Server > Connectivity shows which steps of the OAuth and MCP flow reach GLPI from Claude and Microsoft Copilot Studio, runs a guided connection test with a diagnosis, checks GLPI's own configuration and lists the addresses to allow in the firewall. GLPI makes no outbound call for it
- Texts in the GLPI user's language: Slovak, Czech and English (the Connectivity tab is in English for Czech users for now)
- A tool that is not available for the user's profile, or that the admin switched off, is refused with its reason
- Security: the confirmation token is single-use. A repeated call returns the first result and writes nothing, also after the token expired; only the token's SHA-256 is stored
- Security: deleting a knowledge base article and removing a ticket actor are switched off by default, also on upgrade. Admins switch them on in Setup > MCP Server
- Security: deleting a knowledge base article requires the profile right to purge knowledge base articles, as in GLPI
- Security: a user who is deactivated, deleted or outside their validity dates in GLPI is refused at once, even with a valid OAuth token
- Security: write arguments are validated against the tool's schema before a preview is offered
- Known limit: the approval protects against mistakes, it is not a security boundary. The server cannot tell a click on Approve from an approval sent by the AI client on its own. Give accounts used with AI only the rights they need, and keep delete and administration tools switched off unless needed
- Upgrade: run the plugin update in Setup > Plugins, clear the GLPI cache (`php bin/console cache:clear`), then reconnect your AI clients and start a new chat

## 1.8.0

- Write confirmation: every write tool now first returns a preview of exactly what it will write (targets resolved to names, before and after values for updates, a warning for destructive actions) and only writes after the person approves. On by default; admins can switch it off under Setup > MCP Server > Behavior for unattended agents
- Language check for public followups and solutions: if the text is not in the ticket requester's GLPI language, nothing is written and the person chooses whether to keep the original language or write in the requester's. On by default, switchable under Setup > MCP Server > Behavior
- Changes to both switches are recorded in the History tab
- Includes all 1.7.1 fixes
- Upgrade: run the plugin update in Setup > Plugins, clear the GLPI cache, and reconnect your AI clients

## 1.7.1

- Fix: `glpi_submit_form` no longer fails with a server error when an Item question gets an empty answer
- Unexpected errors in any tool now return a clean tool error instead of an HTTP 500
- Answers to Item questions are validated (format and item type) before the form is submitted

## 1.7.0

- New write tool `glpi_add_ticket_actor`: add a requester or observer to a ticket

## 1.6.0

- New write tool `glpi_remove_ticket_actor`
- Security: `glpi_assign_ticket` now checks that the caller has READ access to the ticket's entity before assigning
- `glpi_assign_ticket` validates assignees the same way the GLPI UI does

## 1.5.0

- New read tool `glpi_search_groups`

## 1.4.5

- Fix: `glpi_assign_ticket` no longer removes existing requesters or observers; new optional `mode` (add or replace)

## 1.4.4

- `glpi_get_ticket` returns the ticket's entity (name and full path)

## 1.4.1 - 1.4.3

- Fixes to the 1.4.0 tooling: category candidate scoping, central-only hints, and ticket details are no longer hidden behind the category choice prompt

## 1.4.0

- Six new read tools for administration and ITIL categories: `glpi_list_entities`, `glpi_get_entity`, `glpi_get_session_context`, `glpi_search_itil_categories`, `glpi_get_itil_category`, `glpi_analyze_itil_ticket_category`

## 1.3.0

- Security: remediates all 17 findings from an independent external security review, including a private followup/task visibility gap and missing entity and rights checks on write actions
- Security: user creation, group creation, group membership, and URL-based document upload ship disabled by default; admins enable each one explicitly from Setup > MCP Server
