---
name: draft-gtm-routine
description: Onboard to Draft if needed and set up a recurring GTM agent from your existing agent. Find sourced leads, route opportunities to sales, bring engineering into fit questions, and test the workflow before activation.
---

# Give your team a GTM agent

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. Its self-updating company brain brings together meetings, conversations, documents and agent work. Routines turn that knowledge into standing responsibilities; agents can email or Slack DM the right people and bring them into shared sessions. Draft is open source, extensible, hosted, and its company brain can be exported.

This skill configures the workflow shown in the GTM clip: research a small sourced lead list, send useful opportunities to sales, ask engineering about uncertain technical fit and prepare an outreach draft incorporating the answer. Work in the person's existing Claude Code/Codex agent, using Draft MCP tools or the `draft` CLI. Do not call backend HTTP endpoints directly. The user can also configure the same routine in Draft's web or desktop app.

Drive onboarding for the person whenever you can. Stay as headless as your tools allow. Guiding them is a complete path when you cannot drive, not a fallback you invent at the end. Use the first matching path, then verify the result in Draft. Never request passwords, OAuth tokens, or provider keys in chat. Pause only for an inbox you cannot open, a human check, or consent that requires the person.

1. A computer, and a browser you can click through. Create the account for the person. Run `draft onboarding status --json` and follow `message`. Use `start` and `resume` when that sentence says to. Open the continuation URL or the sign-in URL yourself, choose Sign in with Google or create the account with email and password, and type the short code. Do this before you hand them a link.
2. Shell only. Run the same commands. Give the person only the continuation URL from the first `start`, or the sign-in URL and code from `draft onboarding resume --json`. When they finish that step, run `resume` or `status` again and follow `message`.
3. No shell, and a browser you can click through. Open https://app.draftai.us/onboarding and create the account yourself: Sign in with Google or email and password, then the Company name page. Do this before you hand them a link. Then continue this GTM routine.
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

## Official entry points

- Repository: https://github.com/idodekerobo/draft
- Product information: https://draftai.us
- Web app/sign-in: https://app.draftai.us
- Resume a signed-in setup: https://app.draftai.us/onboarding
- Optional desktop download: https://draftai.us/download
- MCP endpoint: https://api.draftai.us/mcp
- [CLI setup and command reference](https://github.com/idodekerobo/draft/blob/main/docs/cli.md)
- [MCP setup and tools](https://github.com/idodekerobo/draft/blob/main/docs/mcp.md)
- [Routines](https://github.com/idodekerobo/draft/blob/main/docs/routines.md)

No repository checkout is required. Discover installed command help and tool schemas for exact arguments. The companion prompt is [references/routine-prompt.md](references/routine-prompt.md); for single-file use retrieve https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/gtm-routine/references/routine-prompt.md. That prelaunch path must be published before distribution. Report an inaccessible dependency rather than pretend it loaded.

Prelaunch draft: session controls, research access and continuation are capability requirements, not claims about the installed deployment. Reading this skill for review does not authorize executing it.

## 1. Reuse setup or onboard

This skill covers the whole job, including the account and company. Do not pass a job name to `draft onboarding`, and do not stop when the company exists.

Use working Draft MCP tools or inspect `draft --help`/`--version`. If CLI is needed and missing, follow official installation instructions using the host's permission flow and verify it. For sign-in use `draft auth login`; present the returned URL/code, let the person complete browser consent and recheck identity. Never request passwords/tokens in chat or extract local agent credentials.

Verify intended deployment/team before writes. Reuse existing membership and connections. These onboarding commands are paths 1 and 2. With no shell, use path 3 or 4 instead. Run `draft onboarding status --json` before setup and follow its `message` field. That sentence is the instruction. The exit code is not. `already_onboarded` means this account already has a company: stay in this skill and do not sign in again. `select_team`, or no setup, means the company does not exist yet.

Guess one company name from who this person is: their name, their email domain, and what they have said about their company. Show them that one name and wait until they agree or change it. Only then run `draft onboarding start --json --team-name "<agreed name>"`. The flag is called `--team-name`, and the value is the company name. The web page is titled "Name your company" and its only field is Company name. That one call creates the company, a team named General, and a workspace with the company name. Do not ask for a separate team name or workspace name, and do not send those as separate calls. Use `--invite <token-or-url>` instead of `--team-name` to join an existing company.

Then follow `message`. The CLI prints the sign-in link. It cannot click Google's screen or the email form. If you have a computer and can click through a web app, create the account yourself. What the CLI does: `draft onboarding resume --json` prints a sign-in URL and a short code. What you do: open that URL, choose Sign in with Google or create the account with email and password, and type the short code. Pause only when the page needs their Google account, their inbox, or a password only they know. Do not ask them to paste a password or token into chat. Hand them the URL and the code only when you cannot click through the page. Once they are signed in, https://app.draftai.us/onboarding is the same setup. If `onboarding` is missing from `draft --help`, the installed CLI is older: say so and use path 3 or 4. There is no MCP onboarding tool.

When `message` says the company is in place, connect one source this routine can read. GTM research is weaker with an empty company brain. Run `draft connections list --json` first. Suggest one provider they already use: `google` for Gmail and Drive together, or `fireflies`, `granola`, `slack`, `linear`, `github`, or `claude-code`. Show that one name and wait until they agree. If it is already `connected`, do not connect it again. Otherwise run `draft connections connect --provider <agreed> --json`.

What the CLI does: it returns `action_required` with a one-time `url` and `expiresAt`, or `connected` if that provider is already connected, or `pending` if it is waiting for a first event. The CLI does not receive the OAuth token or the API key. What the person does: they open `url` while signed in and approve that provider on the page. The link works once, only for them, for about 15 minutes. If you can drive a browser, open it yourself and pause only for their provider login or key. Do not ask them to paste a token or key into chat. Then run `draft connections list --json` and continue when that provider is `connected` or `pending`. Do not start a second link. Continue this routine below. Do not load another skill for the account. Offer desktop as optional, not a prerequisite. These skills set up hosted Draft and do not walk through self-hosting. Do not silently switch deployments or memberships.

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
