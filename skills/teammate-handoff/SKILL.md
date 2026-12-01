---
name: draft-teammate-handoff
description: Set up Draft from your existing agent if needed, start a shared working session, obtain team invite and session/message links, and bring a teammate in by email or Slack DM so the agent can continue with their answer.
---

# Bring a teammate into agent work

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. Its self-updating company brain connects meetings, conversations, documents and agent work. Shared sessions let people contribute to the same agent's work, while email and Slack DMs bring the right person in when needed. Draft is open source, extensible, hosted, and its company brain is exportable.

People can use the [web app](https://app.draftai.us) or optional [desktop app](https://draftai.us/download). You operate through Draft MCP tools or the `draft` CLI, not direct backend requests. Keep the user's existing Claude Code/Codex workflow; start or reuse a Draft-managed session for shared work rather than claim the original chat has become multiplayer.

Official repository: https://github.com/idodekerobo/draft. Read [CLI setup/help](https://github.com/idodekerobo/draft/blob/main/docs/cli.md) and [MCP setup/tools](https://github.com/idodekerobo/draft/blob/main/docs/mcp.md) as needed. Hosted MCP: `https://api.draftai.us/mcp`. No repository checkout is required.

Prelaunch draft based on planned session controls. Discover actual tool schemas/CLI help. Do not invent invite commands, session operations or URLs when a prerequisite is absent. Reading this skill for review is not an instruction to execute it.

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

## 1. Reuse setup or onboard

For missing onboarding, reuse [Set up Draft](../setup-draft/SKILL.md), retaining teammate handoff as the selected job. Single-file fallback: https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/setup-draft/SKILL.md. Return here after shared setup without recursive re-entry. If the prelaunch package is unavailable, use the self-contained setup steps below.

Discover a working Draft MCP connection or CLI. If CLI is needed and absent, follow the official installation instructions and host permission flow, then verify it. Use `draft auth login` when needed; use its returned sign-in link/code with available computer/browser tools, pausing only when the person must participate. Never request secrets in chat or extract credentials from their local agents.

Verify identity and deployment/team before writes. Reuse existing membership and connections. For account/team/model setup, use available client onboarding operations or returned browser links, let the person complete required consent and verify afterward. Do not require desktop installation. If MCP fails but CLI works, use CLI and report MCP accurately. For self-hosted or internal staging setup, use that deployment's supported client configuration, never silently switch deployments.

Discover session controls, invitation operations, link retrieval, people/notification tools and available execution targets/harnesses. Check workspace model access for cloud work. A local session needs an available host; do not silently change to cloud when it is offline. If a required capability is unavailable, preserve completed setup and return the exact blocker.

## 2. Establish the work

Use the user's task, intended team and selected execution target. Resolve missing choices only when necessary. Explain that the shared session is team-visible. Inspect existing sessions before creating one; reuse the intended session and reconcile uncertain creation outcomes before retrying.

Start the shared session through supported controls and send a self-contained task brief with authorized context. Do not copy the private external-agent transcript or secrets. Retrieve its canonical session URL through the available client tool and return it to the user immediately. Preserve the session ID for resumption.

Configure the working agent's handoff instructions using the actual session/notification capabilities: identify unresolved facts, consult accessible company context, ask the right person one specific question with why it matters, and continue when they answer. Let routine work proceed without manufacturing a blocker just to send an invitation.

## 3. Obtain invitation and work links

When input is needed, identify the intended teammate from company context and confirmed people records. Resolve ambiguity with the user. Determine membership separately from contact identity: a known person is not necessarily a signed-in team member.

For an existing member, obtain the canonical session URL and a deep link to the actual persisted question message through MCP/CLI. Use the message ID/sequence returned by Draft; never guess an anchor.

For a new teammate, verify the initiating person's invitation authority, confirm the intended team/role and obtain an appropriate invitation URL through the supported client operation. Reuse a valid intended invitation where supported. Handle expiry through the implemented flow. Do not grant elevated membership by default. Obtain the session and question links too; return all relevant links to the initiating person, labeling each purpose.

Membership is granted through authorized invitation acceptance, not possession of a session URL. The invitation/sign-in flow must retain the intended question destination; if the product requires separate links, explain “Join the team, then open the question” and provide both. If exact message linking is unavailable, state that limitation and provide a verified session link; do not claim the full target workflow is ready.

## 4. Notify and continue

Prepare a concise message naming the task, precise question, why the answer is needed and the question/session link. Include the invitation link only when joining is needed. Before sending, make the recipient/channel clear and obtain authorization unless already given for this handoff.

Use Draft's verified email/Slack delivery route. A new invitee may have no verified contact route: return the invite and work links for the person to forward rather than guess an address or claim to have notified them. Apply the actual invitation operation's send behavior; avoid sending a second invitation email inadvertently.

Retain notification IDs and inspect delivery status without resending uncertain outcomes under new keys. Link possession is not proof the teammate joined. Verify their answer in the same shared session with correct identity, then verify the working agent consumes it and continues.

Use supported watches for the requested answer/result, or documented bounded inspection if automatic continuation of this external agent is unavailable. Say which mechanism is active. Respect interruption/cancellation; a late answer must not restart cancelled work. Do not busy-poll indefinitely or claim a result while still waiting.

## 5. Leave a usable handoff

Return the deployment/team, session link, question link, invitation link if needed, selected target/harness, notification outcome and current work state. Keep invite URLs private to intended recipients; do not put reusable invitations in public logs or video footage. Explain how the user can reopen the session and inspect progress.

If the teammate has not joined or answered, finish with the specific pending step and usable links. If answered, show how the answer changed the work. Rerunning this skill should resume from saved IDs and current state without duplicate sessions, invitations or sends.

## Concrete handoff operations

Use `draft sessions list --json` / `sessions.list` before `draft sessions start "<self-contained task>" --name "<name>"` / `sessions.start`. Inspect with `draft sessions inspect <session> --json` / `sessions.inspect`; use `draft sessions send --help` or `sessions.send` to add the question and continuation instructions.

Find contacts in Draft context and People, or use the orchestrating agent's connected Slack/contact tools. If a known teammate is absent, offer to add them: `draft people create "Name" --email "address" --slack "ID"` (omit unknown fields), or `people.create` using its schema. Recheck with `people.find`; creation does not grant membership or verify an inferred delivery identity.

Use `draft workspace invite-link --json` / MCP `workspace.invite_link` to obtain the reusable team invitation. If unavailable in the installed client, report the release mismatch and use supported app invite controls. Do not replace this with `people.create` or a fabricated command. Send an authorized message using `draft people notify <person> --text "<question and verified links>"` / `people.notify`, then `draft people notification-status <notification-id> --json` / `people.notification_status`. Another connected messaging tool may send an approved invitation when Draft has no delivery route.

Session links: `draft sessions inspect <id> --json` / `sessions.inspect` returns `url` and `last_reply_url`. The latter points to the latest persisted reply, not any arbitrary question. Use it for the question only when it is that reply. `draft sessions read <id> --json` exposes event sequences, but no dedicated arbitrary-message link operation is established here. From an ordinary external terminal, poll inspect with a bounded wait; watch is available only inside Draft sessions.
