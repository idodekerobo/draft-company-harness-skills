---
name: draft-meeting-follow-ups
description: Set up proactive meeting follow-ups in Draft from your existing agent. Onboard and connect Draft if needed, configure a meeting-triggered routine, and test that each owner receives their follow-ups by email or Slack DM.
---

# Set up meeting follow-ups in Draft

Configure and verify a working meeting-follow-up workflow for this team using Draft's tools. Stay with the person through installation, sign-in, connections and the first result. Reuse completed setup. Installing this skill does not itself activate a routine.

This is a prelaunch skill draft. Discover the installed tool contract before acting; planned features are conditional. Do not execute this file merely because it was opened for review.

Drive onboarding for the person whenever you can. Stay as headless as your tools allow. Guiding them is a complete path when you cannot drive, not a fallback you invent at the end. Use the first matching path, then verify the result in Draft. Never request passwords, OAuth tokens, or provider keys in chat. Pause only for an inbox you cannot open, a human check, or consent that requires the person.

1. A computer, and a browser you can click through. Create the account for the person. Run `draft onboarding status --json` and follow `message`. Use `start` and `resume` when that sentence says to. Open the continuation URL or the sign-in URL yourself, choose Sign in with Google or create the account with email and password, and type the short code. Do this before you hand them a link.
2. Shell only. Run the same commands. Give the person only the continuation URL from the first `start`, or the sign-in URL and code from `draft onboarding resume --json`. When they finish that step, run `resume` or `status` again and follow `message`.
3. No shell, and a browser you can click through. Open https://app.draftai.us/onboarding and create the account yourself: Sign in with Google or email and password, then the Company name page, then the meeting source this job needs. Do this before you hand them a link.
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
| Search connected meeting provider | `draft connections search --provider fireflies` lists recent meetings. Add `--query` and `--content title` or `--content transcript` to search. Granola uses `--content notes` (the default) or `--content transcript` | `connections.search` with `provider` `fireflies` or `granola`. Omit `query` and `content` for recent meetings |
| Read a meeting from connected provider | `draft connections read --provider fireflies --meeting-id <id> --content notes` (`transcript` for the spoken lines; a Granola transcript also takes `--from-time`) | `connections.read` with `provider`, `meetingId`, and `content` `notes` or `transcript` |
| Read ingested meeting evidence | `draft sources read <source_item_id> --representation transcript --json` | `sources.read` with `source_item_id`, `representation` |
| Routine capabilities/configuration | `draft routines options --json`, `draft routines list --json`; `draft routines create --help` | `routines.options`, `routines.list`, `routines.create` |
| Test / inspect a routine | `draft routines run --help`, `draft routines runs --help` | `routines.run`, `routines.runs` |

## What Draft does

Draft is a proactive agent for the whole team: think Instinct or Muse for teams, working alongside the agents and tools people already use. It includes a self-updating company brain that brings together meetings, Slack conversations, shared documents and agent work. Agents can use that shared knowledge rather than require each teammate to brief them again.

Routines give agents standing responsibilities, triggered by events or schedules. Proactive means reaching people where they work: emailing follow-ups, sending Slack DMs and asking the right teammate for input. This skill sets up one concrete example: a meeting arrives, an agent identifies explicit commitments, and each owner receives their own follow-ups with source links.

People can use Draft's web or desktop app to view company context, manage routines and participate in shared agent sessions. Home is the planned top-level agent surface for coordinating work and starting sessions; discover its availability rather than require it for meeting follow-ups. External agents can access the company brain and orchestrate Draft through MCP or the CLI, without moving the user away from their existing Claude Code/Codex workflow. Background runs use the workspace's configured model access.

Draft is open source and extensible, runs on hosted Draft, and lets the team export its company brain as readable files.

## Where to find Draft

This skill runs in the user's existing agent, without a Draft repository checkout.

- Official repository: https://github.com/idodekerobo/draft
- Hosted web app and sign-in entry: https://app.draftai.us
- Resume a signed-in setup: https://app.draftai.us/onboarding
- Optional desktop app download: https://draftai.us/download
- Hosted MCP endpoint: https://api.draftai.us/mcp
- CLI installation, authentication and commands: https://github.com/idodekerobo/draft/blob/main/docs/cli.md
- CLI install script: `curl -fsSL https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh | bash`
- MCP configuration and tool reference: https://github.com/idodekerobo/draft/blob/main/docs/mcp.md
- Routine behavior: https://github.com/idodekerobo/draft/blob/main/docs/routines.md

Read the relevant official reference when setup requires it; for installed arguments prefer current command help or exposed tool schemas. Do not clone the repository just to run this workflow. If documentation is inaccessible, use available help/schema and report any unresolved setup gap.

Perform agent operations through Draft MCP tools or the `draft` CLI. Do not construct direct backend HTTP requests or obtain API credentials. Web and desktop links are user-facing destinations; offer the desktop download if wanted, checking current platform support, without making it a setup requirement. This skill sets up hosted Draft. It does not walk through self-hosting.

The prompt template ships beside this file at `references/routine-prompt.md`. If only this SKILL.md was supplied, retrieve the template from https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/meeting-follow-ups/references/routine-prompt.md. This prelaunch path must be published before single-file distribution; if it is unavailable, report the missing dependency rather than pretend it was loaded. 

## 1. Find the existing setup

This skill covers the whole job, including the account and company. Do not pass a job name to `draft onboarding`, and do not stop when the company exists.

Use available Draft MCP tools or inspect `draft --help` and `draft --version`. Use tool schemas or subcommand `--help` for arguments; never invent commands or trigger IDs. Prefer a working connected transport; do not configure both MCP and CLI unless useful to the person.

Check the signed-in identity, deployment/team, connections, routine options, existing routines and the person's own contact record. Read only the relevant company context. An external agent's local subscription does not prove Draft can run background agents with it; check the workspace's configured harness/model access separately.

If a working team exists, do not create another or change membership. If the deployment/team is unclear, resolve it before writes. New customer setup uses hosted Draft. These skills do not walk through self-hosting. For an internal simulation use explicitly configured staging; never seed demo data into customer setup.

If the CLI is missing and needed, follow the [official CLI installation instructions](https://github.com/idodekerobo/draft/blob/main/docs/cli.md). The documented installer is `https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh`. Check platform support, install using the host's normal permission flow and verify the binary. Do not install a desktop app as a prerequisite for headless setup.

If sign-in is needed, `draft auth login --json` provides the person's sign-in URL and confirmation code. Use available computer/browser tools to complete the browser flow; hand back only steps requiring the person’s participation. Recheck identity afterward. Never request passwords, OAuth tokens, subscription credentials or provider API keys in chat.

These commands are paths 1 and 2. With no shell, use path 3 or 4 instead. Before any setup command, run `draft onboarding status --json` and follow its `message` field. That sentence is the instruction. The exit code is not. `already_onboarded` means this account already has a company: stay in this skill and do not sign in again. `select_team`, or no setup, means the company does not exist yet.

Guess one company name from who this person is: their name, their email domain, and what they have said about their company. Show them that one name and wait until they agree or change it. Only then run `draft onboarding start --json --team-name "<agreed name>"`. The flag is called `--team-name`, and the value is the company name. The web page is titled "Name your company" and its only field is Company name. That one call creates the company, a team named General, and a workspace with the company name. Do not ask for a separate team name or workspace name, and do not send those as separate calls. Use `--invite <token-or-url>` instead of `--team-name` to join an existing company.

Then follow `message`. The CLI prints the sign-in link. It cannot click Google's screen or the email form. If you have a computer and can click through a web app, create the account yourself. What the CLI does: `draft onboarding resume --json` prints a sign-in URL and a short code. What you do: open that URL, choose Sign in with Google or create the account with email and password, and type the short code. Pause only when the page needs their Google account, their inbox, or a password only they know. Do not ask them to paste a password or token into chat. Hand them the URL and the code only when you cannot click through the page. Once they are signed in, https://app.draftai.us/onboarding is the same setup. If the installed CLI has no `onboarding` command, say so and use path 3 or 4. There is no MCP onboarding tool.

When `message` says the company is in place, connect the meeting source. Follow-ups need a meeting transcript. Without Fireflies or Granola, this job has nothing to read. Run `draft connections list --json` first. If `fireflies` or `granola` is already `connected`, use that one and do not connect it again. Otherwise suggest one of those two from what this person already uses, show the name, and wait until they agree. Then run `draft connections connect --provider <agreed> --json`.

What the CLI does: it returns `action_required` with a one-time `url` and `expiresAt`, or `connected` if that provider is already connected, or `pending` if it is waiting for a first event. The CLI does not receive the API key. What the person does: they open `url` while signed in and enter the provider key on that page. The link works once, only for them, for about 15 minutes. If you can drive a browser, open it yourself and pause only for the key. Do not ask them to paste the key into chat. Then run `draft connections list --json` and continue when that provider is `connected` or `pending`. Do not start a second link. Continue to the routine below. Do not load another skill for the account.

If the person wants MCP configured, use the agent's current MCP help/configuration instructions and the deployment's `/mcp` endpoint; preserve existing settings. Complete its own OAuth flow and verify a real tool call. CLI authentication does not establish MCP authentication. On a repeated MCP auth handoff, explain the failure and continue through working CLI access when available.

## 2. Choose the workflow and connect prerequisites

Draft supports **Fireflies and Granola**. Fireflies API access includes the Free plan (subject to provider limits). Granola API access requires Business or Enterprise; Enterprise admins may need to enable API scopes. Use a key with access to the intended notes. A Granola workspace key restricted to “Notes by ID” cannot list recent meetings.

Provider references: [Fireflies API access](https://guide.fireflies.ai/articles/3737786777-fireflies-api-overview-get-api-key), [Granola API plans and scopes](https://docs.granola.ai/introduction).


Explain the default: “When a new meeting arrives, Draft identifies explicit commitments and sends each owner their own follow-ups. We'll test one meeting before enabling automatic sends.”

Ask only for choices not established by the conversation or current setup:

- Meeting source: choose an existing connected source or one supported by live routine options, such as Fireflies or Granola.
- Scope: which meetings, if narrower than all accessible meetings from that source.
- Delivery: email, Slack DM or recipients' configured channels; choose a small initial recipient scope and per-run limit supported by the permission contract.
- Test: select one accessible meeting and a recipient who agrees to receive the test; default to the person setting up Draft when they own an action item.

Use connection discovery to start only the necessary provider flows. Present Draft's returned connection link; the person enters credentials/consent there. Verify connection status and actual meeting availability. A saved connection waiting for its first event is not proof of ingestion.

Use routine options to check configured background harnesses/models. Reuse one the person selects or has already authorized. If model access needs setup, use Draft's available credential-onboarding flow and verify readiness afterward. Do not extract credentials from the local agent or promise subscription compatibility that has not been verified.

Resolve intended recipients through Draft's people tools and verified delivery identities. A person record need not be a Draft login. Never turn a guessed email or Slack ID into a trusted identity to make a send work. For ambiguous names, pending people or missing delivery routes, explain what needs resolving and omit that recipient until resolved. Email delivery does not require reading the person's Gmail; Slack DM delivery does not require granting channel-post access.

## 3. Prepare the routine

Read [routine-prompt.md](references/routine-prompt.md), fill its configuration placeholders with the chosen scope, channels and recipient policy, and save the resulting self-contained prompt. Future runs cannot read this setup conversation.

List existing routines and inspect plausible matches. Reuse an equivalent routine; describe any proposed changes before updating a different one. Do not overwrite a teammate's instructions because a title matches. When creation has an uncertain outcome, re-list before retrying.

Show a short configuration preview: title, meeting trigger, meeting scope, harness/model, recipients/channels, notification limits, and the first test meeting. Create or update the routine paused, with no recurring schedule, using the advertised meeting event and the minimum tools needed to read evidence/context, resolve owners and notify them. A person can search and read Fireflies or Granola with `connections.search` and `connections.read`. A routine cannot: those verbs are not a routine permission, even when `connections.list` shows them to a person. Fetch the test meeting as the person, then put the ingested source or the selected meeting into the test prompt. Do not grant shell, repository writes, Gmail access or Slack channel posting for this workflow.

If the contract cannot create paused, create with notification sending disabled and do not enable it until the test setup is ready. Inspect the saved configuration. Source/provider filters must use supported fields where available; any prompt-only scope check must be identified as such, not described as an enforced access restriction.

## 4. Test one meeting

Test extraction without teammate sends first. Use the supported preview/test operation if one exists. Otherwise run the paused, no-notify routine manually with an explicit selected source ID in its saved instructions; if this requires a temporary test routine, give it no event triggers and pause it. Do not assume Run now supplies an earlier event payload. If the contract cannot express this test, show the limitation and leave automatic sending disabled.

Read the actual run result and check owners, explicit commitments, quoted deadlines, source links and omissions against the meeting. Fix the configuration or prompt if needed. No explicit commitments is a valid empty result; never manufacture a task for the demo.

Before a live test send, state the exact recipient, channel and follow-up content. Obtain authorization if it has not already been given for that send. Restrict this test to that recipient. Use the actual routine path to send, rather than manually composing a notification and claiming the routine worked.

Inspect run history and notification status. `sent` means provider acceptance, not inbox receipt; `delivered` means the recipient mail server accepted it. Ask the person to confirm the message arrived when inbox placement matters. Keep the returned IDs. Do not repeat a send with a new key to bypass a queued/uncertain delivery.

If Home supports routed to-dos, verify that the real notification appears there and its source opens. If only email/Slack messages are supported, report that outcome accurately and identify the missing Home behavior.

## 5. Activate and hand over

After a correct test, summarize the ongoing scope and channels. Enable automatic sends only when the person has authorized that policy; the test recipient's approval alone does not authorize team-wide sends. Remove temporary selected-source/test-recipient overrides before activation and inspect the final saved prompt and permissions.

Enable the real meeting trigger and notification policy. Confirm no duplicate routine is active. Verify event-triggered execution with the next eligible meeting when available. If none arrives during setup, finish with “Configured and manually tested; automatic trigger not yet verified,” and give the exact place to inspect the next run.

Return a compact receipt: team/deployment, routine ID/link, trigger/scope, harness/model, recipients/channels, test source/run/notification IDs, delivery status, automatic-run verification and any blockers. Explain how to inspect runs and pause the routine using the installed tool's actual commands or Draft's Routines page. If unfinished, include the precise next action so another invocation can resume without repeating setup or sends.

Success: the intended team has one inspectable routine, one correct tested result and a clear activation state. Do not stop at installation or report unverified delivery as success.

## What “test one meeting” means

For cold start, first check `sources.list` for an already ingested meeting. Granola connection currently attempts a best-effort import of the last seven days; inspect sources after connecting because a successful connection does not prove import succeeded or that accessible notes exist. If there is no usable ingested meeting, the signed-in person can fetch one live. List recent meetings with `connections.search` and no query (`draft connections search --provider fireflies` or `granola`), show the candidate title, date and provider, and read the chosen meeting with `connections.read` and its `meetingId`. Use `content: "notes"` or `content: "transcript"`. Do not silently choose a meeting. A routine still cannot call either tool, so do not grant them. Pass the fetched meeting, or an ingested source id, into a temporary no-send selected-meeting test. A manual routine run does not fetch an arbitrary meeting or replay a provider webhook. If the person has no connection of their own, connect it and retry; a Granola workspace key is not enough. Remove the selected-meeting override before activation. Do not claim a completed test without inspecting the returned transcript or notes.

Check `people.find` for the caller before the delivery test. Active team members are synchronized to People with a confirmed email identity by the backend member-sync path; verify the actual record rather than ask the agent to fabricate or promote an identity. Missing identity remains a delivery blocker to diagnose.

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
