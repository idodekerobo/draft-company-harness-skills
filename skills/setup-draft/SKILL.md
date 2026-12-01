---
name: setup-draft
description: Set up Draft from an existing Claude Code, Codex or compatible agent. Reuse existing setup or guide installation, sign-in, team onboarding, company sources and supported model access, then configure and test one useful workflow.
---

# Set up Draft and give it its first job

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. It includes a self-updating company brain built from team meetings, conversations, documents and agent work. Agents can use that shared knowledge, run scheduled/event-triggered routines, email or Slack DM the right people and coordinate in shared sessions. Home is the planned top-level orchestration surface; discover what is available rather than require Home for onboarding.

Keep the person in the agent they already use. Operate Draft through its MCP tools or `draft` CLI, never direct backend requests. People can also use the web and optional desktop app. Draft is open source and extensible, runs on hosted Draft and exports the company brain as readable files. The chosen background workflow uses the workspace's configured model access; an existing local subscription is not itself proof of cloud execution readiness.

Onboarding can be driven by the user in the web app, a computer-use agent, or the CLI. CLI is the easiest path for agents with shell access. A computer-use agent should proceed through accessible account creation, email and OAuth screens rather than ask the user to perform every step; pause for unavailable inbox access, human-only verification or consent that requires the person. Verify the result through Draft after each handoff.

## Use the connected interface

Skill source: https://github.com/idodekerobo/draft-company-harness-skills/tree/main/skills

Reuse working Draft access. In a chat web app, prefer its Draft MCP connector/plugin with endpoint `https://api.draftai.us/mcp`; on the user's computer or VPS, prefer the CLI. Configure only the interface needed. MCP tool names below use logical names; call the exposed tool with that name and its actual schema. Tools differ between connectors: discover availability before writes.

If CLI access is needed, install it with `curl -fsSL https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh | bash`, then run `draft --version` and `draft --help`. Use subcommand help for exact flags. Run `draft auth login --json` and verify `draft auth whoami --json`. With browser/computer access, carry out account creation and the returned OAuth/email flow for the person; pause only for steps requiring their participation, such as an unavailable inbox or consent. On a headless host return the browser link/code and resume verification after completion. Never request secrets in chat.

| Task | CLI | MCP |
| --- | --- | --- |
| Connections | `draft connections list --json` | `connections.list` |
| Connect a provider | `draft connections connect --provider <provider> --json` | `connections.connect` with `provider` |
| Find yourself / a teammate | `draft people find --me --json` / `draft people find "Name" --json` | `people.find` with `me` / `query` per schema |
| Read the company brain | `draft context list --json`, `draft context read --dimension product --json` | `context.list`, `context.read` |
| Find ingested meetings | `draft sources list --provider fireflies --json` (or `granola`) | `sources.list` with `provider` |
| Read meeting evidence | `draft sources read <source_item_id> --representation transcript --json` | `sources.read` with `source_item_id`, `representation` |
| Routine capabilities/configuration | `draft routines options --json`, `draft routines list --json`; `draft routines create --help` | `routines.options`, `routines.list`, `routines.create` |
| Test / inspect a routine | `draft routines run --help`, `draft routines runs --help` | `routines.run`, `routines.runs` |

## Official destinations

- Repository: https://github.com/idodekerobo/draft
- Web app and sign-in: https://app.draftai.us
- CLI install script: `curl -fsSL https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh | bash`
- Optional desktop download: https://draftai.us/download
- Hosted MCP: https://api.draftai.us/mcp
- [CLI installation, authentication and commands](https://github.com/idodekerobo/draft/blob/main/docs/cli.md)
- [MCP client setup and tools](https://github.com/idodekerobo/draft/blob/main/docs/mcp.md)
- [Routine behavior](https://github.com/idodekerobo/draft/blob/main/docs/routines.md)
- Product landing page: https://draftai.us

No Draft checkout is required. Prefer installed command help/tool schemas for exact arguments and official references for missing setup. Prelaunch draft: unavailable operations are blockers to report, not commands to invent. Do not execute this file merely because it is being reviewed.

## 1. Choose and install the interface

Reuse working access and preserve settings. Prefer CLI on the user's computer/VPS, and the Draft MCP connector/plugin in a chat web app. Install the CLI or add the connector using the instructions above. Check CLI help or MCP schemas before writes. Defer account creation until outcome selection below; if the connector requires authentication immediately, offer outcomes just before that handoff. Do not require desktop or a repository checkout.

## 2. Choose outcomes, then authenticate

Retain any outcome requested by the calling feature skill. Otherwise offer one or more: meeting follow-ups, teammate handoff, or recurring GTM work. Choosing none still completes account/team access; skip workflow-specific connections and activation. Run selected companions separately without recursive setup.

Use `draft auth login --json` and verify `draft auth whoami --json`, or complete the connector's OAuth flow and verify an actual Draft read. CLI and MCP authentication are separate. Use computer/browser tools for accessible steps; return only human-required steps to the person. MCP-only agents may finish account/team setup in the web app before reconnecting MCP. Do not invent pending CLI onboarding commands. Preserve verified progress and give an exact resume step after interruption.

## 3. Establish the intended team

Inspect account/onboarding state through available client tools. Reuse the existing intended team. For a new team or invitation, use supported onboarding operations or returned app links and let the person complete required browser steps. Do not invent `draft init`, workspace creation or invitation commands.

Joining needs a valid authorized invitation, not just a session URL. After acceptance verify membership and resume any intended session/message destination. If no supported operation exposes a needed onboarding state, explain the specific app action and recheck through available tools; do not alter the database or switch memberships behind the scenes.

## 4. Connect only what the first job needs

Discover connections, accessible sources, people and routine/execution options. For meeting follow-ups connect one supported meeting source. For teammate handoff check available session execution and the intended teammate's membership/contact route. For GTM read existing positioning/product context and discover supported research tools; it need not require a meeting provider.

Initiate only the necessary connection flows through Draft MCP/CLI. Give the person the returned browser link to enter credentials/consent; wait, then verify status and actual source availability. “Connected” or “waiting for first event” is not proof that content arrived. Do not demand all integrations, private Gmail access, teammate invitations or repo capture to make onboarding look complete.

For a new company brain, use supported context-update controls or observe the normal update after source ingestion. Read a relevant resulting context document and its evidence. If source ingestion or synthesis is pending, report that state and a concrete next step; do not invent a populated brain or directly seed customer context in the database. A useful workflow can be manually tested against available evidence while initial synthesis is still pending, provided the limitation is clear.

Check the workspace's configured harness/model and any host requirement for the selected job. Reuse authorized working credentials; otherwise guide supported model/subscription onboarding in Draft and verify readiness. Do not extract an OAuth token from local Claude/Codex or silently substitute paid API billing. State which subscription/harness path actually works and any unavailable combination. Local sessions require an online host; do not silently switch to cloud.

## 5. Run the selected workflow skill

Load only the chosen companion package:

| Outcome | Bundled skill | If supplied this file alone |
| --- | --- | --- |
| Meeting follow-ups | [meeting-follow-ups](../meeting-follow-ups/SKILL.md) | https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/meeting-follow-ups/SKILL.md |
| Teammate handoff | [teammate-handoff](../teammate-handoff/SKILL.md) | https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/teammate-handoff/SKILL.md |
| Recurring GTM work | [gtm-routine](../gtm-routine/SKILL.md) | https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/gtm-routine/SKILL.md |

These prelaunch URLs and their reference dependencies must be published before distribution. If unavailable, preserve completed setup and report the missing package rather than pretend to have followed it.

Pass forward verified team/deployment, transport, source readiness, chosen workflow, model access and authorized recipients. The companion rechecks material state and completes configuration/testing; it must not invoke this setup skill recursively when setup is already ready. When this skill was called by a companion for onboarding, return to that companion rather than load another copy.

Before live messages or invitations, the companion makes recipients/actions clear and obtains authorization when not already given. Start with previews and the smallest useful controlled test. Permission for onboarding is not permission for team-wide messaging, public publishing or prospect outreach. Keep IDs and reconcile uncertain outcomes before retrying writes or sends.

## 6. Finish at a verified result

Inspect the selected job's actual outcome: meeting commitments routed correctly, teammate answer consumed in the shared session, or sourced GTM results with the configured handoff state. For setup without a selected outcome, verified account/team access is the finish line. If the result is blocked/pending, report it as such and give the exact next step.

Return a short receipt: deployment/team, working agent transport, source/context readiness, configured execution/model access, selected job and routine/session link, test IDs/outcomes, pending steps and how to inspect/pause it. Distinguish manual test, configured automation and observed automatic execution.

Offer the web app and optional desktop download as ways to view/manage the work. Mention context export if wanted, using actual CLI/MCP help; do not export private data or install desktop unprompted. Leave reusable invite links and credentials out of public receipts/logs.

Draft works best multiplayer. Get the team invite link with `draft workspace invite-link --json` or MCP `workspace.invite_link` with `{}`. The active link is reused and expires after 30 days. If unavailable in the installed client, report the version/capability mismatch and use supported app controls. If Slack, Gmail or another messaging tool is connected, offer to send the link to named teammates and obtain authorization before sending. Do not invent an invite URL.
