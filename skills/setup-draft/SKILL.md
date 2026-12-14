---
name: setup-draft
description: Set up a hosted Draft account from an existing Claude Code, Codex or compatible agent. Reuse an existing account or guide installation, sign-in, the one company name, and one agreed source. A job skill continues from there.
---

# Set up a Draft account

Draft is a proactive agent for the whole team: think Instinct or Muse for teams. It includes a self-updating company brain built from team meetings, conversations, documents and agent work. Agents can use that shared knowledge, run scheduled/event-triggered routines, email or Slack DM the right people and coordinate in shared sessions. Home is the top-level place to ask Draft for work; onboarding does not require it.

Keep the person in the agent they already use. Operate Draft through its MCP tools or `draft` CLI, never direct backend requests. People can also use the web and optional desktop app. Draft is open source and extensible, runs on hosted Draft and exports the company brain as readable files. The chosen background workflow uses the workspace's configured model access; an existing local subscription is not itself proof of cloud execution readiness.

Drive onboarding for the person whenever you can. Stay as headless as your tools allow. Guiding them is a complete path when you cannot drive, not a fallback you invent at the end. Use the first matching path, then verify the result in Draft. Never request passwords, OAuth tokens, or provider keys in chat. Pause only for an inbox you cannot open, a human check, or consent that requires the person.

1. A computer, and a browser you can click through. Create the account for the person. Run `draft onboarding status --json` and follow `message`. Use `start` and `resume` when that sentence says to. Open the continuation URL or the sign-in URL yourself, choose Sign in with Google or create the account with email and password, and type the short code. Do this before you hand them a link.
2. Shell only. Run the same commands. Give the person only the continuation URL from the first `start`, or the sign-in URL and code from `draft onboarding resume --json`. When they finish that step, run `resume` or `status` again and follow `message`.
3. No shell, and a browser you can click through. Open https://app.draftai.us/onboarding and create the account yourself: Sign in with Google or email and password, then the Company name page. Do this before you hand them a link.
4. No shell and no browser you can drive. Guide the person through https://app.draftai.us/onboarding. Say what the page is for, the single next action, and what they should send back. One step at a time.

Before they are signed in, https://app.draftai.us/onboarding cannot find a setup started in a terminal on another machine. After they are signed in, that URL is the same setup. If `draft --help` has no `onboarding` command, the installed CLI is older: say so and use path 3 or 4. There is no MCP onboarding tool. The CLI is the most headless path when a shell exists. Flags for paths 1 and 2 are in section 2.

## Use the connected interface

Skill source: https://github.com/idodekerobo/draft-company-harness-skills/tree/main/skills

Reuse working Draft access. In a chat web app, prefer its Draft MCP connector/plugin with endpoint `https://api.draftai.us/mcp`; on the user's computer or VPS, prefer the CLI. Configure only the interface needed. MCP tool names below use logical names; call the exposed tool with that name and its actual schema. Tools differ between connectors: discover availability before writes.

If CLI access is needed, install it with `curl -fsSL https://raw.githubusercontent.com/idodekerobo/draft/main/scripts/install-cli.sh | bash`, then run `draft --version` and `draft --help`. Use subcommand help for exact flags. Run `draft auth whoami --json` first. A workspace means this person is already signed in; do not run login again. Run `draft auth login --json` only when whoami says they are not signed in, then verify whoami. Then follow the drive-or-guide paths above. Do not hand the person a step you can run or open yourself. Never request secrets in chat.

| Task | CLI | MCP |
| --- | --- | --- |
| Onboarding | `draft onboarding start\|status\|resume\|cancel --json` | No onboarding tool. After sign-in, resume at https://app.draftai.us/onboarding. Before sign-in, open the continuation link from `start`. |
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

No Draft checkout is required. Prefer installed command help/tool schemas for exact arguments and official references for missing setup. If an operation is unavailable, report it as a blocker. Do not invent commands.

## 1. Choose and install the interface

Reuse working access and preserve settings. Prefer CLI on the user's computer/VPS, and the Draft MCP connector/plugin in a chat web app. Install the CLI or add the connector using the instructions above. Check CLI help or MCP schemas before writes. Do not require desktop or a repository checkout. These skills set up hosted Draft. They do not walk through self-hosting.

## 2. Sign in and name the company

This skill sets up the account, the company, and one agreed source. It does not choose a job or create a routine. `draft onboarding` has no job flag. If the person asked for meeting follow-ups, a teammate handoff, or a GTM routine, that skill includes these same commands and continues the job.

Paths 1 and 2 use these commands. Paths 3 and 4 do not: open https://app.draftai.us/onboarding and either click through sign-in and the Company name page, or tell the person the next action on that page. Check `draft onboarding status --json` before `start` whenever the person may already be signed in. Follow the `message` field in that JSON. It says what is true and the exact next command. Do not infer the next step from the exit code. `code` `already_onboarded` and `workspaceId` mean the account already has a company: do not run `start`, do not create or join another company, and do not ask them to sign in again. `select_team` means they are signed in and have no company.

Guess one company name from who this person is: their name, their email domain, and what they have said about their company. Show them that one name and wait until they agree or change it. Only then run `draft onboarding start --json --team-name "<agreed name>"`. The flag is called `--team-name`, and the value is the company name. The web page is titled "Name your company" and its only field is Company name. That one call creates the company, a team named General, and a workspace with the company name. Do not ask for a separate team name or workspace name, and do not send those as separate calls. Use `--invite <token-or-url>` instead of `--team-name` to join an existing company.

Then follow `message`. The CLI prints the sign-in link. It cannot click Google's screen or the email form, and it never accepts a password or a Google token. If you have a computer and can click through a web app, create the account yourself.

What the CLI does: the first `start` prints a continuation URL once. `draft onboarding resume --json` prints a sign-in URL and a short code. Later `status` output leaves those secrets out. What you do when you can click: open that URL, choose Sign in with Google or create the account with email and password, and type the short code. Pause only when the page needs their Google account, their inbox, or a password only they know. Do not ask them to paste a password or token into chat. Hand them the URL and the code only when you cannot click through the page.

Once the person is signed in, they can resume the same setup at https://app.draftai.us/onboarding. Before they are signed in, that page cannot find the setup. `ready` means the company, the General team, and the workspace exist. It does not mean a source is connected or a routine has run. If `draft --help` has no `onboarding` command, the installed CLI is older than this flow: say so and use path 3 or 4. There is no MCP onboarding tool. `draft auth login --json` remains the sign-in command outside this flow. CLI and MCP authentication are separate.

## 3. Establish the intended team

`draft onboarding resume --json` finishes a create or join that `start` could not run yet, such as before sign-in. When it creates, it still creates the company, the General team, and the workspace together from the one saved company name. Reuse an existing intended membership. A second `start` with a different company name or invite on an unfinished setup returns `intent_conflict`; run `draft onboarding cancel --json` before starting over. `start` with `--team-name` or `--invite` when status is `already_onboarded` returns `membership_conflict` and does not open a setup. Joining needs the invite token or URL, not a session URL. After resume, `draft auth whoami --json` shows the workspace. Do not switch teams behind the scenes.

The team invite link, after the team exists, is `draft workspace invite-link --json` or MCP `workspace.invite_link` with `{}`. The active link is reused and expires after 30 days. If the installed CLI has no `workspace` command, report that and use the web app.

## 4. Connect one source

Confirm the company with `draft auth whoami --json`. Then connect one source. Draft reads that source into the company brain. Without it, later jobs have nothing to read. This is the same choice as the web welcome's source list, one provider at a time. Do not connect every provider, and do not create a routine from this skill.

Run `draft connections list --json` first. If the provider you would suggest is already `connected`, do not connect it again.

Suggest one provider from what this person already uses. Show that name and wait until they agree. Providers: `github`, `slack`, `linear`, `fireflies`, `granola`, `claude-code`, and `google`. `google` connects Gmail and Drive together.

Then run `draft connections connect --provider <agreed> --json`.

What the CLI does: it asks Draft for a one-time link for this person and this provider. The JSON is `action_required` with `url`, `expiresAt`, and `message`, or `connected` when it is already connected, or `pending` when the provider is saved and waiting for its first event. The CLI does not receive the OAuth token or the API key.

What the person does: they open `url` while signed in as themselves. The link works once, only for them, for about 15 minutes. On that page they approve the provider. Google, Slack, and GitHub use the provider's own consent screen. Fireflies, Granola, Linear, and Claude use the provider's key field on that page. If you can drive a browser, open the link and click through, and pause only for their provider login or key. Do not ask them to paste a token or key into chat.

Then run `draft connections list --json`. Continue when that provider is `connected` or `pending`. `pending` means the credential is saved and Draft is waiting for the first event. Do not start a second link. Add `--wait` only when you can leave the command running until the link expires.

Then continue to section 5. A job skill repeats this connect step for the provider that job needs.

The invite link, when they want teammates, is `draft workspace invite-link --json` or MCP `workspace.invite_link` with `{}`. The active link is reused and expires after 30 days. Do not invent an invite URL, and do not send it until the person agrees. The web welcome also offers a model picker. This skill does not. A person can open https://app.draftai.us and skip that page.

## 5. Give Draft its first job

Setup is not finished until Draft has done something useful. If the person already asked for a job, continue with that skill. Otherwise offer these three, recommend the one that fits their source, and wait for their choice:

| Job | What it does | Skill |
| --- | --- | --- |
| Meeting follow-ups (needs Fireflies or Granola) | Each owner gets their own follow-ups after a meeting | https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/meeting-follow-ups/SKILL.md |
| GTM routine | Finds sourced leads, routes them to sales and asks engineering about fit | https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/gtm-routine/SKILL.md |
| Teammate handoff | Starts a shared session and brings a teammate in to answer | https://raw.githubusercontent.com/idodekerobo/draft-company-harness-skills/main/skills/teammate-handoff/SKILL.md |

Read the chosen file and follow it. Reuse the account, company and source from this setup. If none of the three fits, ask what they want done and use Draft's Home, sessions or routines for it.
