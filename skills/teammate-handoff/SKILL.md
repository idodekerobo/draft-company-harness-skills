---
name: draft-teammate-handoff
description: Set up Draft from your existing agent if needed, start a shared working session, obtain team invite and session/message links, and bring a teammate in by email or Slack DM so the agent can continue with their answer.
---

# Bring a teammate into agent work

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. Its self-updating company brain connects meetings, conversations, documents and agent work. Shared sessions let people contribute to the same agent's work, while email and Slack DMs bring the right person in when needed. Draft is open source, extensible, hosted, and its company brain is exportable.

People can use the [web app](https://app.draftai.us) or optional [desktop app](https://draftai.us/download). A signed-in person resumes setup at https://app.draftai.us/onboarding. You operate through Draft MCP tools or the `draft` CLI, not direct backend requests. Keep the user's existing Claude Code/Codex workflow; start or reuse a Draft-managed session for shared work rather than claim the original chat has become multiplayer.

Official repository: https://github.com/idodekerobo/draft. Read [CLI setup/help](https://github.com/idodekerobo/draft/blob/main/docs/cli.md) and [MCP setup/tools](https://github.com/idodekerobo/draft/blob/main/docs/mcp.md) as needed. Hosted MCP: `https://api.draftai.us/mcp`. No repository checkout is required.

Prelaunch draft based on planned session controls. Discover actual tool schemas/CLI help. Do not invent invite commands, session operations or URLs when a prerequisite is absent. Reading this skill for review is not an instruction to execute it.

Drive onboarding for the person whenever you can. Stay as headless as your tools allow. Guiding them is a complete path when you cannot drive, not a fallback you invent at the end. Use the first matching path, then verify the result in Draft. Never request passwords, OAuth tokens, or provider keys in chat. Pause only for an inbox you cannot open, a human check, or consent that requires the person.

1. A computer, and a browser you can click through. Create the account for the person. Run `draft onboarding status --json` and follow `message`. Use `start` and `resume` when that sentence says to. Open the continuation URL or the sign-in URL yourself, choose Sign in with Google or create the account with email and password, and type the short code. Do this before you hand them a link.
2. Shell only. Run the same commands. Give the person only the continuation URL from the first `start`, or the sign-in URL and code from `draft onboarding resume --json`. When they finish that step, run `resume` or `status` again and follow `message`.
3. No shell, and a browser you can click through. Open https://app.draftai.us/onboarding and create the account yourself: Sign in with Google or email and password, then the Company name page. Do this before you hand them a link. Then continue the handoff in this skill.
4. No shell and no browser you can drive. Guide the person through https://app.draftai.us/onboarding. Say what the page is for, the single next action, and what they should send back. One step at a time.

Before they are signed in, https://app.draftai.us/onboarding cannot find a setup started in a terminal on another machine. After they are signed in, that URL is the same setup. If `draft --help` has no `onboarding` command, the installed CLI is older: say so and use path 3 or 4. There is no MCP onboarding tool. The CLI is the most headless path when a shell exists. This skill includes the company-name step. Do not hand it to another skill.

## Use the connected interface

Skill source: https://github.com/idodekerobo/draft-company-harness-skills/tree/main/skills

Reuse working Draft access. In a chat web app, prefer its Draft MCP connector/plugin with endpoint `https://api.draftai.us/mcp`; on the user's computer or VPS, prefer the CLI. Configure only the interface needed. MCP tool names below use logical names; call the exposed tool with that name and its actual schema. Tools differ between connectors: discover availability before writes.

If CLI access is needed, install it with `curl -fsSL https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh | bash`, then run `draft --version` and `draft --help`. Use subcommand help for exact flags. Run `draft auth whoami --json` first. A workspace means this person is already signed in; do not run login again. Run `draft auth login --json` only when whoami says they are not signed in, then verify whoami. Then follow the drive-or-guide paths above. Do not hand the person a step you can run or open yourself. Never request secrets in chat.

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

This skill covers the whole job, including the account and company. Do not pass a job name to `draft onboarding`, and do not stop when the company exists.

Discover a working Draft MCP connection or CLI. If CLI is needed and absent, follow the official installation instructions and host permission flow, then verify it. Use `draft auth login` when needed; use its returned sign-in link/code with available computer/browser tools, pausing only when the person must participate. Never request secrets in chat or extract credentials from their local agents.

Verify identity and deployment/team before writes. Reuse existing membership and connections. These onboarding commands are paths 1 and 2. With no shell, use path 3 or 4 instead. Run `draft onboarding status --json` before setup and follow its `message` field. That sentence is the instruction. The exit code is not. `already_onboarded` means this account already has a company: stay in this skill and do not sign in again. `select_team`, or no setup, means the company does not exist yet.

Guess one company name from who this person is: their name, their email domain, and what they have said about their company. Show them that one name and wait until they agree or change it. Only then run `draft onboarding start --json --team-name "<agreed name>"`. The flag is called `--team-name`, and the value is the company name. The web page is titled "Name your company" and its only field is Company name. That one call creates the company, a team named General, and a workspace with the company name. Do not ask for a separate team name or workspace name, and do not send those as separate calls. Use `--invite <token-or-url>` instead of `--team-name` to join an existing company.

Then follow `message`. The CLI prints the sign-in link. It cannot click Google's screen or the email form. If you have a computer and can click through a web app, create the account yourself. What the CLI does: `draft onboarding resume --json` prints a sign-in URL and a short code. What you do: open that URL, choose Sign in with Google or create the account with email and password, and type the short code. Pause only when the page needs their Google account, their inbox, or a password only they know. Do not ask them to paste a password or token into chat. Hand them the URL and the code only when you cannot click through the page. Once they are signed in, https://app.draftai.us/onboarding is the same setup. If `onboarding` is missing from `draft --help`, say the installed CLI is older and use path 3 or 4. There is no MCP onboarding tool.

When `message` says the company is in place, connect the source this handoff needs. A handoff has to reach the teammate and read the company context you will cite. Run `draft connections list --json` first. Suggest `slack` when they work in Slack, or another provider they already use (`github`, `linear`, `fireflies`, `granola`, `claude-code`, or `google`). `google` connects Gmail and Drive together. Show that one name and wait until they agree. If the agreed provider is already `connected`, do not connect it again. Otherwise run `draft connections connect --provider <agreed> --json`.

What the CLI does: it returns `action_required` with a one-time `url` and `expiresAt`, or `connected` if that provider is already connected, or `pending` if it is waiting for a first event. The CLI does not receive the OAuth token or the API key. What the person does: they open `url` while signed in and approve that provider on the page. The link works once, only for them, for about 15 minutes. If you can drive a browser, open it yourself and pause only for their provider login or key. Do not ask them to paste a token or key into chat. Then run `draft connections list --json` and continue when that provider is `connected` or `pending`. Do not start a second link. Continue the handoff below. Do not load another skill for the account. Do not require desktop installation. If MCP fails but CLI works, use CLI and report MCP accurately. These skills set up hosted Draft and do not walk through self-hosting. Never silently switch deployments.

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
