---
name: setup-draft
description: Set up Draft from an existing Claude Code, Codex or compatible agent. Reuse existing setup or guide installation, sign-in, team onboarding, company sources and supported model access, then configure and test one useful workflow.
---

# Set up Draft and give it its first job

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. It includes a self-updating company brain built from team meetings, conversations, documents and agent work. Agents can use that shared knowledge, run scheduled/event-triggered routines, email or Slack DM the right people and coordinate in shared sessions. Home is the planned top-level orchestration surface; discover what is available rather than require Home for onboarding.

Keep the person in the agent they already use. Operate Draft through its MCP tools or `draft` CLI, never direct backend requests. People can also use the web and optional desktop app. Draft is open source and extensible, runs on hosted Draft and exports the company brain as readable files. The chosen background workflow uses the workspace's configured model access; an existing local subscription is not itself proof of cloud execution readiness.

Drive onboarding for the person whenever you can. Stay as headless as your tools allow. Guiding them is a complete path when you cannot drive, not a fallback you invent at the end. Use the first matching path, then verify the result in Draft. Never request passwords, OAuth tokens, or provider keys in chat. Pause only for an inbox you cannot open, a human check, or consent that requires the person.

1. Shell, and a browser you can drive. Run `draft onboarding status --json` and follow `message`. Use `start` and `resume` when that sentence says to. Open the continuation URL or the sign-in URL yourself and click through account creation, email, and OAuth.
2. Shell only. Run the same commands. Give the person only the continuation URL from the first `start`, or the sign-in URL and code from `draft onboarding resume --json`. When they finish that step, run `resume` or `status` again and follow `message`.
3. No shell, and a browser you can drive. Open https://app.draftai.us/onboarding and click through sign-in, the team, and the selected connection yourself.
4. No shell and no browser you can drive. Guide the person through https://app.draftai.us/onboarding. Say what the page is for, the single next action, and what they should send back. One step at a time.

Before they are signed in, https://app.draftai.us/onboarding cannot find a setup started in a terminal on another machine. After they are signed in, that URL is the same setup. If `draft --help` has no `onboarding` command, the installed CLI is older: say so and use path 3 or 4. There is no MCP onboarding tool. The CLI is the most headless path when a shell exists. Flags for paths 1 and 2 are in section 2.

## Use the connected interface

Skill source: https://github.com/idodekerobo/draft-company-harness-skills/tree/main/skills

Reuse working Draft access. In a chat web app, prefer its Draft MCP connector/plugin with endpoint `https://api.draftai.us/mcp`; on the user's computer or VPS, prefer the CLI. Configure only the interface needed. MCP tool names below use logical names; call the exposed tool with that name and its actual schema. Tools differ between connectors: discover availability before writes.

If CLI access is needed, install it with `curl -fsSL https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh | bash`, then run `draft --version` and `draft --help`. Use subcommand help for exact flags. Run `draft auth whoami --json` first. A workspace means this person is already signed in; do not run login again. Run `draft auth login --json` only when whoami says they are not signed in, then verify whoami. Then follow the drive-or-guide paths above. Do not hand the person a step you can run or open yourself. Never request secrets in chat.

| Task | CLI | MCP |
| --- | --- | --- |
| Onboarding | `draft onboarding start|status|resume|cancel --json` | No onboarding tool. After sign-in, resume at https://app.draftai.us/onboarding. Before sign-in, open the continuation link from `start`. |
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
- Resume a signed-in setup: https://app.draftai.us/onboarding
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

These skills set up hosted Draft. They do not walk through self-hosting.

This skill owns onboarding. Companion skills point here instead of repeating it.

Paths 1 and 2 use these commands. Paths 3 and 4 do not: open https://app.draftai.us/onboarding and either click through it or tell the person the next action on that page. Check `draft onboarding status --json` before `start` whenever the person may already be signed in. Follow the `message` field in that JSON. It says what is true and the exact next command. Do not infer the next step from the exit code, and do not look through the Draft repository for it. `code` `already_onboarded` and `workspaceId` mean the account already has a team: do not run `start`, do not create or join another team, and do not ask them to sign in again. Continue the selected job. `select_team` means they are signed in and have no team: run `start` with `--team-name` or `--invite`. With no local setup and no signed-in account, status says to run `start`.

`draft onboarding start --json` is for an account that is not in a team yet. Repeat `--outcome meeting-follow-ups`, `--outcome teammate-handoff`, or `--outcome gtm-routine`, or pass `--no-outcome`. Add `--team-name "<name>"` or `--invite <token-or-url>`, not both. Then use `draft onboarding status --json` and `draft onboarding resume --json`. The first `start` prints a browser continuation URL once. Open it, or open the sign-in URL from `resume` and type the code shown there. Later `status` output leaves those secrets out. Once the person is signed in, they can resume the same setup at https://app.draftai.us/onboarding. Before they are signed in, that page cannot find the setup. `ready` means the account, team and selected prerequisites are in place. It does not mean a routine has run. If `draft --help` has no `onboarding` command, the installed CLI is older than this flow: say so and use path 3 or 4 at https://app.draftai.us/onboarding. There is no MCP onboarding tool. An MCP-only agent finishes account and team setup in the web app, then uses authenticated MCP. `draft auth login --json` remains the sign-in command outside this flow. CLI and MCP authentication are separate.

## 3. Establish the intended team

`draft onboarding resume --json` creates or joins the team saved on that setup. Reuse an existing intended membership. A second `start` with a different team name or invite on an unfinished setup returns `intent_conflict`; run `draft onboarding cancel --json` before starting over. `start` with `--team-name` or `--invite` when status is `already_onboarded` returns `membership_conflict` and does not open a setup. Joining needs the invite token or URL, not a session URL. After resume, `draft auth whoami --json` shows the workspace. Do not switch teams behind the scenes.

The team invite link, after the team exists, is `draft workspace invite-link --json` or MCP `workspace.invite_link` with `{}`. The active link is reused and expires after 30 days. If the installed CLI has no `workspace` command, report that and use the web app.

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
