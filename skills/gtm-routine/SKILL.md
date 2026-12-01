---
name: draft-gtm-routine
description: Onboard to Draft if needed and set up a recurring GTM agent from your existing agent. Find sourced leads, route opportunities to sales, bring engineering into fit questions, and test the workflow before activation.
---

# Give your team a GTM agent

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. Its self-updating company brain brings together meetings, conversations, documents and agent work. Routines turn that knowledge into standing responsibilities; agents can email or Slack DM the right people and bring them into shared sessions. Draft is open source, extensible, hosted, and its company brain can be exported.

This skill configures the workflow shown in the GTM clip: research a small sourced lead list, send useful opportunities to sales, ask engineering about uncertain technical fit and prepare an outreach draft incorporating the answer. Work in the person's existing Claude Code/Codex agent, using Draft MCP tools or the `draft` CLI. Do not call backend HTTP endpoints directly. The user can also configure the same routine in Draft's web or desktop app.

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

## Official entry points

- Repository: https://github.com/idodekerobo/draft
- Product information: https://draftai.us
- Web app/sign-in: https://app.draftai.us
- Optional desktop download: https://draftai.us/download
- MCP endpoint: https://api.draftai.us/mcp
- [CLI setup and command reference](https://github.com/idodekerobo/draft/blob/main/docs/cli.md)
- [MCP setup and tools](https://github.com/idodekerobo/draft/blob/main/docs/mcp.md)
- [Routines](https://github.com/idodekerobo/draft/blob/main/docs/routines.md)

No repository checkout is required. Discover installed command help and tool schemas for exact arguments. The companion prompt is [references/routine-prompt.md](references/routine-prompt.md); for single-file use retrieve https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/gtm-routine/references/routine-prompt.md. That prelaunch path must be published before distribution. Report an inaccessible dependency rather than pretend it loaded.

Prelaunch draft: session controls, research access and continuation are capability requirements, not claims about the installed deployment. Reading this skill for review does not authorize executing it.

## 1. Reuse setup or onboard

For missing onboarding, reuse [Set up Draft](../setup-draft/SKILL.md), retaining GTM routine as the selected job. Single-file fallback: https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/setup-draft/SKILL.md. Return here after shared setup without recursive re-entry. If the prelaunch package is unavailable, use the self-contained setup steps below.

Use working Draft MCP tools or inspect `draft --help`/`--version`. If CLI is needed and missing, follow official installation instructions using the host's permission flow and verify it. For sign-in use `draft auth login`; present the returned URL/code, let the person complete browser consent and recheck identity. Never request passwords/tokens in chat or extract local agent credentials.

Verify intended deployment/team before writes. Reuse existing membership and connections. For missing account/team/provider/model setup, use supported client operations or returned onboarding links, wait for required human steps and verify completion. Offer desktop as optional, not a prerequisite. For self-hosted or explicitly requested staging setup use supported deployment configuration. Do not silently switch deployments or memberships.

Discover routine options, configured background harness/model access, research tools, context/source reads, notification permissions and run-originated session controls. Local Claude/Codex subscription availability alone does not establish the workspace can run that harness. Complete supported credential onboarding and verify the actual subscription path; never promise an unsupported one. CLI auth and MCP OAuth are separate; use a working CLI if MCP fails and report the limitation.

## 2. Define the responsibility

Read relevant company context first. Confirm only missing choices: target customer and exclusions, recent buying signals/lookback, maximum leads, allowed public research sources, research/time budget, sales owner, engineering owner, internal delivery channels, and schedule/timezone. Suggested starting configuration is up to three leads each weekday, with at most one technical-fit handoff per run; actual permissions must support the chosen limits.

If positioning/product limits/owners are absent, collect a short brief rather than invent facts. Resolve people to unambiguous verified recipients. A known person is not necessarily a team member or reachable by Draft. Never guess contact identities. Keep prospect research at company/product level unless the user requests supported contact enrichment; do not require paid enrichment or purchases for this workflow.

Explain the policy: research and internal routing can run automatically within configured limits; prospect outreach stays a draft. Show which data leaves Draft for research using generalized research terms rather than private customer content. Ask before adding paid tools or expanding the approved research/sending scope.

## 3. Configure once, inspect before activation

Load the companion prompt and fill every placeholder with the agreed settings. Future runs cannot see this conversation. Inspect existing routines; reuse an equivalent one and avoid overwriting a teammate's different workflow based on title alone. Reconcile uncertain creation results before retrying.

Preview the prompt, weekday schedule/timezone, harness/model, sources, result location, recipients/channels and limits. Create/update the routine paused with sends disabled for the first research test. Use supported permissions for research and internal notifications/session handoff. Do not grant prospect outreach, publishing, GitHub writes, private Gmail or unrelated channel access. Where web research needs computer tools, use the supported isolated execution path, not an invented search integration.

Verify saved configuration through actual tools. A prompt-only targeting rule is not an enforced permission restriction. If routine runs cannot start/inspect sessions or continue after answers, say so and leave that part blocked; a lead-list-only test does not verify the complete workflow.

## 4. Test with Run now

Use the actual routine Run now operation, with no-send preview instructions and tool permissions aligned. Inspect the result: source URLs and dates, target fit, product facts, exclusions, repeated leads, unsupported claims and actionable uncertainties. Zero qualified leads is valid. Never fabricate a buying signal to make the demo work.

For the authorized live test, name the internal recipients/channels and content, and get permission if not already given. Test the smallest useful list and one real technical question. Have the routine create/reuse a shared fit-review session, retrieve a canonical session/message link to its persisted question and notify engineering. Also retrieve an invite link through supported operations if an intended participant needs membership and the inviter is authorized. Preserve the destination through sign-in/joining; no link alone grants access. If no verified delivery route exists, return links for the user to forward.

Verify the sales notification and engineering handoff using notification IDs and actual delivery status. Provider acceptance is not inbox receipt. Do not force uncertain delivery by using a new key. Observe the engineer's answer in the session and the agent's resulting updated recommendation/outreach draft. Use supported watch/continuation; bounded inspection is a fallback to report, not proof of automatic resumption. Unanswered questions remain pending, and unsupported fit can disqualify a lead.

Keep the routine run bounded: it can return pending handoffs and link a child session that continues later. Record which process delivers the eventual result to sales. Do not assume a finished routine run can wake itself without an implemented continuation path.

## 5. Activate and leave a receipt

After a correct test, enable only the approved ongoing recipient/channel policy and schedule. Remove preview/test overrides; inspect the final saved configuration and ensure only one intended routine is active. New runs must consult retained lead/handoff/delivery history to avoid re-notifying unchanged leads. If durable history is unavailable, report that blocker rather than promise deduplication.

Return team/deployment, routine ID/link, schedule/timezone, harness/model, research scope/budget, lead result location, recipients, run/session/notification IDs, pending questions and how to inspect/pause the routine. Say “manually tested, schedule configured” unless a real scheduled firing has been observed. Report blocked capabilities precisely and leave unfinished sending disabled.

## Routine calls

Inspect capabilities with `draft routines options --json` / MCP `routines.options`, then `draft routines list --json` / `routines.list`. Read one with `draft routines list <id> --json` / `routines.list` with `taskId`.

CLI meeting setup: `draft routines create --title "Meeting follow-ups" --prompt-file follow-ups.md --harness claude --no-schedule --on fireflies.meeting_summarized --disabled --json`. For Granola substitute `granola.note_ready`. Omit `--notify` for the no-send test. Put the selected source ID in the saved test prompt; Run now has no selected-source argument.

Run with `draft routines run <id> --json`, then `draft routines runs <id> --session-id <session-id> --transcript --json`. CLI additionally supports `run <id> --wait`; queued runs return without waiting. Over MCP use `routines.run` with `{taskId}`, then `routines.runs` with `{taskId, sessionId}`; inspect its schema for transcript pagination. A queued result has no session ID yet.

Update only intended fields: `draft routines update <id> --prompt-file follow-ups.md --notify --enable --json`; pause with `draft routines update <id> --disable --json`. Remove triggers with `--no-triggers`; `--on` replaces the whole trigger list. For scheduled GTM work use `--preset weekdays --time 09:00 --timezone <IANA-zone>` instead of the meeting trigger configuration. Confirm supported harness/model in options.

MCP creation uses `routines.create`; changes use `routines.update` with `taskId` and `patch`. Use their exposed schemas and `routines.options` for the exact `when`, agent and permission objects; CLI flags are not MCP field names. `--notify`/`canNotify` is documented as teammate Slack messaging permission, not a per-recipient/channel limit or proof of email permissions. Verify the actual sending tools before the live test.

### MCP payload examples

Call `routines.options {}` first and substitute the selected supported harness/model. For a paused meeting preview, call `routines.create` with:

```json
{"title":"Meeting follow-ups","prompt":"Read the selected source ID supplied in the completed test prompt; extract commitments without sending messages.","harness":"claude","when":{"schedule":null,"events":["fireflies.meeting_summarized"]},"canNotify":false,"builtInTools":[],"enabled":false}
```

Replace the example prompt with the fully configured companion prompt and selected real source ID before creation. For Granola use `granola.note_ready`. For GTM use the configured research prompt and `when: {"schedule":{"preset":"weekdays","time":"09:00","timezone":"America/New_York"},"events":[]}`, substituting the agreed timezone. Select research tools from options; the meeting example deliberately grants no optional built-in tools.

Use `routines.update` with `{"taskId":"<routine UUID>","patch":{"enabled":false}}` to pause. After the authorized test, replace the prompt with its final production instructions, remove test overrides, and update `patch` with `{"prompt":"<final configured prompt>","canNotify":true,"enabled":true}` only when that sending policy is approved. Inspect `routines.list {"taskId":"<routine UUID>"}` after saving. These examples specify tool arguments; the connector may prefix tool names.
