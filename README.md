# Puzzle skills

**Sixteen skills that make an MCP-connected agent competent in a [Puzzle](https://puzzleapp.io) workspace. Start in the right place, read the map, build a process, interview for one, map the team, map tools and data, map the assets inside them, log a decision, cost a process, find what to improve, audit what's there, share it, brief a role, answer what breaks if we change this, check whether the stack already does it, and record the work an agent does as runs on the map.**

The Puzzle MCP gives an agent the tools: list, create, update, link, across the four canvases and the changelog. It does not give the agent the method. Connect Claude to a workspace with nothing else and the first map it builds has steps with no executor, a fork with a branch that goes nowhere, a role with no hourly rate so the cost sidebar reads zero, and arrows entering steps from the wrong side. I know because I watched it happen, then wrote down every correction.

These skills are those corrections, split by what the map can do rather than by who is doing the work. They are the same whether you are one person mapping your own operation, an ops lead mapping a department, an IT lead mapping the systems behind every process, a consultant mapping a client, or someone building agents that need to know how the business runs.

They are plain `SKILL.md` files in the open Agent Skills format. Claude Code, Cowork, claude.ai and Claude Desktop read them as is. Any other agent that can read a markdown file and call the Puzzle MCP can use them too.

**[The sixteen skills](#the-sixteen-skills)** · [Install](#install) · [Where to start](#where-to-start-by-role) · [How they fit together](#how-they-fit-together) · [What they never do](#what-they-never-do)

## The sixteen skills

| Skill | What the agent can do once it has it | Writes? |
|---|---|---|
| [start-here](skills/start-here/SKILL.md) | Where things stand, then round out the workspace. Reads what Puzzle's onboarding and your connected systems already hold, runs five stages (tools, data model, assets, team, people) with a push plan and an approval before each write, rounds out the first map, then offers the next process or an opportunity analysis. Never removes anything. Not a gate. | After approval, per stage |
| [read-the-map](skills/read-the-map/SKILL.md) | Answer any question from the workspace: walk a process in order, who owns a step, what runs on a tool and what breaks if it changes, what data a step touches, what something costs, why a decision was made, what is outstanding, what is public. The foundation; every other skill loads it first. | No |
| [build-puzzle-process](skills/build-puzzle-process/SKILL.md) | Build a complete process in one shot, from a description or a transcript: one intake round, as few sections as possible, every step typed, owned, costed and noted, a conditional trace and a handle table for the connectors, a visual check, a changelog entry. | Yes |
| [interview-for-a-process](skills/interview-for-a-process/SKILL.md) | Prepare the questions for one conversation about one process, in run order, mapped to the fields a step needs. For a teammate, a client, or yourself. | No |
| [map-the-team](skills/map-the-team/SKILL.md) | Teams, roles with hourly rates and their basis, reporting lines, people in roles, tool access. Roles own steps; people hold roles. | Yes |
| [map-tools-and-data](skills/map-tools-and-data/SKILL.md) | The tech stack with costs (the plan) and charges (what each tool actually billed), status, the records and fields each tool holds, the templates and reports inside tools, and the links from all of it to the steps that use it. | Yes |
| [map-tool-assets](skills/map-tool-assets/SKILL.md) | What lives inside the tools: boards, templates, reports, automations, videos, help articles, pulled through your connected MCP connectors, proposed, created with their URLs and linked to the steps that use them. | Yes |
| [log-a-decision](skills/log-a-decision/SKILL.md) | A changelog entry with the rationale, the trade-offs, the specs, the owner, the status, and links to the steps and tools it touches. | Yes |
| [cost-a-process](skills/cost-a-process/SKILL.md) | Labor and allocated tool cost per step, section and tab; the net, hours returned and payback against a future state. Every figure traces to the map; nothing is estimated. | No |
| [find-automation-opportunities](skills/find-automation-opportunities/SKILL.md) | Every improvement the map shows: steps to automate or hand to an agent, and the bottlenecks, waits, hand-backs, ownership gaps and double entry that slow a process. Tiered critical, high impact, quick win; grouped and ranked, with prerequisites and phases. | Only if asked to annotate |
| [change-impact](skills/change-impact/SKILL.md) | What breaks if we replace or remove a tool, a role, a record. Every dependent step, attribute, asset, person and shared view, tiered breaks / needs update / low risk; with a replacement named, its capability gaps and the switch sequence. | After approval |
| [evaluate-the-stack](skills/evaluate-the-stack/SKILL.md) | Do we already have something that does this. Three layers (tools and costs, data models, Live steps), verdict first: covered, partially, gap. Flags overlap and paid-but-unused. | No |
| [brief-a-role](skills/brief-a-role/SKILL.md) | The brief for one role, in "you" voice: what you own, each process you touch with your steps in order, what runs around you, the friction, who to ask. For a new hire, a handover, a cover. | No |
| [share-the-map](skills/share-the-map/SKILL.md) | A public shared view for an audience: the sections, the teams whose roles own them, the tool groups they use, people only when the audience should see names. Asks who it's for, extends an existing view, warns about draft work, logs it. Runs on a yes to the offer at the end of a build. | Yes, after approval |
| [audit-the-map](skills/audit-the-map/SKILL.md) | Every gap between the map and a complete, current picture, scored and ranked, with the fixes proposed and applied one approved batch at a time. | After approval |
| [log-runs](skills/log-runs/SKILL.md) | Record what an agent does as events on the steps it works, grouped by a reference key (`deal:hubspot:12345`) into one run per record per section. The step glows while the agent works; each event carries its outcome and every run ends with a final event; retries are safe; reads back what happened, what failed, and who runs a step. Covers the Runs webhook for Zapier, Make, n8n and scripts. | Yes, events only |

## Install

You need a Puzzle workspace connected to your agent through the Puzzle MCP. A free workspace is enough.

**Claude Code, as a plugin.** The repo is its own marketplace:

```bash
claude plugin marketplace add puzzle-app/puzzle-skills
```

```bash
claude plugin install puzzle-skills@puzzle-skills --scope user
```

Or inside a session: `/plugin marketplace add puzzle-app/puzzle-skills`, then `/plugin install puzzle-skills@puzzle-skills`. Skills arrive namespaced, so `/puzzle-skills:read-the-map` and friends. `claude plugin update puzzle-skills@puzzle-skills` pulls new versions.

**Claude Code, with the Puzzle connector included.** If Puzzle isn't connected to Claude Code yet, install the `puzzle` plugin from the same marketplace instead. It adds the Puzzle MCP server and brings these skills with it as a dependency:

```bash
claude plugin install puzzle@puzzle-skills --scope user
```

Then run `/mcp` in a session, pick `plugin:puzzle:puzzle` and sign in. Details in [plugins/puzzle](plugins/puzzle/README.md).

**Claude Code, with run logging on by default.** The `log-runs` skill loads when an agent reaches for it. To have every session record its work on a mapped process as runs without being asked, add the opt-in `puzzle-runs` plugin. It tells the agent to log at the start of each session and reminds it once to close a run it left open:

```bash
claude plugin install puzzle-runs@puzzle-skills --scope user
```

It needs a Puzzle connection on a workspace that has Runs. A project can pin the process its work belongs to in `.claude/puzzle-runs.json`. Details in [plugins/puzzle-runs](plugins/puzzle-runs/README.md).

**Claude Code, without the marketplace.** Clone the repo into your skills folder. Claude Code loads any folder there that carries a plugin manifest:

```bash
git clone https://github.com/puzzle-app/puzzle-skills.git ~/.claude/skills/puzzle-skills
```

**Claude.ai, Claude Desktop, Cowork.** Download the `.skill` files you want from the [latest release](https://github.com/puzzle-app/puzzle-skills/releases/latest) and upload each as a custom skill in your Claude settings. Each skill is its own file, so take the ones you need.

**Any other agent.** Point it at the `SKILL.md` for the job at hand. The files are markdown with a name and a description up front; nothing in them depends on a particular client.

## Where to start, by role

The skills don't change by role. The reading order does.

| You are | Start with | Then | When you need it |
|---|---|---|---|
| **A solo operator** mapping your own business | start-here, then interview-for-a-process (on yourself) | map-tools-and-data, map-the-team (your hats are roles), build-puzzle-process | cost-a-process to see what your time goes to, find-automation-opportunities to get it back |
| **An ops lead** mapping a department | start-here, map-the-team | interview-for-a-process per teammate, build-puzzle-process per process, share-the-map to the team that runs it, log-a-decision every time something changes | audit-the-map before a review, cost-a-process for the budget conversation, brief-a-role for every new seat |
| **An IT or transformation lead** | start-here, map-tools-and-data, map-tool-assets | change-impact before every system change, evaluate-the-stack before every purchase, log-a-decision after both | audit-the-map, find-automation-opportunities for the roadmap, cost-a-process for the case |
| **A consultant** mapping a client | start-here on the client workspace, then interview-for-a-process | map-tools-and-data, map-tool-assets and map-the-team as the interviews surface them, build-puzzle-process on a Current State tab, share-the-map per client team, log-a-decision for every decision | find-automation-opportunities and cost-a-process for the proposal; build-puzzle-process again on a Future State tab |
| **An agent builder** | start-here, read-the-map, log-runs | map-the-team (an ai_agent person for each agent), map-tools-and-data and map-tool-assets (the data and the things your agent reads and writes), log-a-decision when an agent takes over a step | audit-the-map to keep the map your agent runs on close to reality; cost-a-process and find-automation-opportunities read what the runs measured |

## How they fit together

```text
start-here                  where to begin, and the round-out pass that fills in what onboarding left
        ↓
interview-for-a-process     what to ask before mapping
        ↓
build-puzzle-process        the process, complete in one shot
   ↑        ↑         ↑
map-the-team   map-tools-and-data   map-tool-assets     the owners, rates, systems, records and assets the build links to
        ↓
log-a-decision              why it looks the way it does
        ↓
share-the-map               who gets to see it
        ↓
cost-a-process ← find-automation-opportunities     what it costs, what to change, what that returns
change-impact · evaluate-the-stack · brief-a-role   what breaks if we change it, do we already have it, how a role reads it
        ↓
audit-the-map               what drifted, fixed in approved batches

log-runs                    while the work runs: every agent action an event on its step, grouped into runs

read-the-map                under all of it: the calls, the fields, the vocabulary, how to answer from the map
```

Three rules every write skill shares. The agent reads the workspace before it writes, so it extends what exists instead of duplicating it. It proposes the full change in chat, ending with a push plan (Add, Change, Remove, exact counts, one sample row) and writes only after you approve. It records the change in the changelog with the reasoning, so the map keeps its history.

## What they never do

- Write to a workspace before you have approved the proposal.
- Invent a rate, a duration, a cost, a URL, an owner or a step to fill a gap. Gaps are reported and asked about.
- Put a person's name on a step. Roles own steps; people hold roles.
- Claim a tool can do something nobody has verified.
- Rebuild what exists. They edit in place and link to what is already there.
- Call a build done without a changelog entry.

## Make it yours

```text
skills/<name>/SKILL.md      one folder per skill; add your own alongside
.claude-plugin/             the plugin and marketplace manifests
scripts/package.sh          zips each skill into dist/<name>.skill for upload
```

Fork it, keep the sixteen, add the skills your operation needs: a client's naming conventions, a regulated approval path, a house style for notes. Skills that are specific to one business belong in that business's fork, not here.

## Related

- [build-puzzle-process](https://github.com/puzzle-app/build-puzzle-process) was the build skill's own repo before this set existed. Archived; it points here.
- [grokbot-delivery-team](https://github.com/puzzle-app/grokbot-delivery-team) is a consultancy's delivery team as Grok Bot agents, with Puzzle as the shared memory; several of its skills are the consultant-specific ancestors of these.

## Versions

- **v1.14** (2026-12-18): released with the Puzzle app's run priority, snooze, capture-URL and Activity log changes. log-runs: a run has a priority (high, medium or low; unset reads as medium); agents set it on the Waiting event by how much waits on the answer, and a priority a person sets in the app wins. A run a person snoozed is still waiting: the agent doesn't go on and doesn't nudge, since any new event ends the snooze. `list_runs` returns priority, its source and setter, and `snoozed_until`, and filters by priority; `status: "waiting"` includes snoozed runs. The step capture URL (`get_capture_url`) is documented, with `final: true` on the closing event; finished Vercel deploys close themselves. read-the-map sends "who changed this, what changed lately" to the new `list_activities` tool, and change-impact reads the last 30 days of activity on what a change touches. This release also carries v1.13.1, which was never released on its own.
- **v1.13.1** (2026-12-02): log-runs: notes written for a person who was not there. Each note says what was done, to which record and for whom, and what comes next, in one to three sentences, with names before IDs, at most three links, and no file paths, internal IDs or "URL not available". Before-and-after examples from real runs. No other skill changed.
- **v1.13** (2026-12-02): log-runs and puzzle-runs learn the Waiting status (human in the loop). An agent that needs a person sets `status: "waiting"` with a note saying what is needed; a Waiting run is open, not abandoned, the one run with no final event. A person resolves it in the app with Mark done (a final Success event, the run reads Completed) or Hand back (a success that is not final, whose note is the answer, the run stays In progress). New rule, check after Waiting: Puzzle does not notify the agent, so before picking the work up again it reads the run's events with `list_runs` and acts on the newest one. The Runs webhook accepts `waiting` too. Runs also move to the dot model: each event has its own outcome (success, failed, or waiting, shown as Needs input), the new `final: true` on log_run_event and the webhook marks the event that ends the run (Completed), success alone no longer ends a run, the run's state (in_progress, waiting, completed, failed) is read from its latest event, and a retry is simply the step logged again. The puzzle-runs hook treats an event with `final: true`, or `waiting`, as ending a run for its once-per-run reminder.
- **v1.12** (2026-11-26): two more plugins in this marketplace and a setup page for agents. No skill changed. **puzzle**: the Puzzle MCP connector for Claude Code, with these skills as a dependency, so a new user installs once and signs in. **puzzle-runs**: opt-in run logging by hooks; every session is told to record mapped work as runs with `log-runs`, a project can pin its process in `.claude/puzzle-runs.json`, and the agent is reminded once to close a run it left open. **get-started.md**: one page an agent can fetch and follow to connect Puzzle and install the skills in Claude Code, the Claude apps or any other agent.
- **v1.11.2** (2026-11-26): log-runs: missing Runs tools can mean the session loaded its tool list before Runs was on; a new session tells. Found on Puzzle's own workspace the same day.
- **v1.11.1** (2026-11-26): log-runs checked against the Runs spec from Puzzle's Head of Product. Adds: no HTML in notes or labels; the full allowance table (Builder and Optimizer soft caps, beta organizations count as Optimizer, test events and resends uncounted); history windows per plan; `list_runs` paging; the webhook's 404, 402 and 429 answers. No change to any other skill.
- **v1.11** (2026-11-26): runs, events and tool spend. New skill **log-runs**: an agent records what it does on a mapped process with `log_run_event`, one event per meaningful action on the matching step, grouped by a `type:tool:id` reference into one run per record per section, opened with a label, closed with success or failed, an `event_id` on every event so retries are safe, `agent_person_id` so the canvas shows the agent, no secrets in notes, and `list_runs` to read back. Systems that aren't agents use the Runs webhook. map-tools-and-data logs charges (`create_tool_charges`, `list_tool_charges`, `update_tool_charges`): actuals from invoices beside the plan in cost items, refunds negative, one currency per tool, `duplicate_of` handled on the user's word. cost-a-process sets actual spend and measured frequency beside the model, labeled measured. evaluate-the-stack proves paid-but-unused with charges. audit-the-map gains tool spend and runs checks. find-automation-opportunities reads failure rates and measured waits from runs. read-the-map, start-here, build-puzzle-process and map-the-team point agents at log-runs. Runs is offered only when the workspace's organization has it; every skill treats a workspace without it as normal.

- **v1.10** (2026-11-20): the Puzzle MCP's newest fields. Roles carry a status (draft, planned, hiring, filled, archived; `future` and `open` are refused) and a type (internal, external); people carry Details (Active or Inactive, phone, location, time zone, start and end date). map-the-team sets both and handles someone leaving (Inactive with an end date, never deleted); read-the-map, start-here, audit-the-map and brief-a-role read them. log-a-decision covers `current_state_exclude` and one section or tab on both sides while the two filters differ. build-puzzle-process puts a new tab in its sidebar folder, sets status on the roles it creates, and leaves open items on the map as tasks. map-tools-and-data corrects attributes and renames tool groups in place (`update_attributes`, `update_tool_groups`); map-tool-assets updates assets in place (`update_assets`). audit-the-map flags seats and people that disagree with the map and clears a subflow whose section is gone. No description changed; every frontmatter still passes package.sh's strict YAML check.
- **v1.9.2** (2026-11-19): valid YAML frontmatter in every skill. Nine descriptions held a colon followed by a space, which strict YAML parsers reject, so clients that parse frontmatter strictly could not load brief-a-role, change-impact, cost-a-process, evaluate-the-stack, find-automation-opportunities, map-the-team, map-tools-and-data, share-the-map or start-here. Those descriptions are now quoted; the text is unchanged. `scripts/package.sh` now refuses to package a skill whose frontmatter does not parse, whose name does not match its folder, or whose description runs past 1,024 characters. Thanks to Mike Roberts for the fix (PR 2).
- **v1.9.1** (2026-11-18): flags are tags. build-puzzle-process and audit-the-map no longer treat Approval required, Needs review or Deprecated as tags that repeat a field; the duplicates are a role, team or person, a tool, and the executor. Who closes a pain point: the process owner (on a client engagement, the client) gives the proposed solution in the thread, and the team that builds the change resolves it once it is Live (interview-for-a-process, find-automation-opportunities, log-a-decision, audit-the-map).
- **v1.9** (2026-11-18): comments, the changelog's cost analysis, and a starter set of step tags. read-the-map reads comments (question, pain_point, idea, decision, note) and an entry's current state, future state and cost analysis. interview-for-a-process ends with a comment plan in the person's words. build-puzzle-process posts pain points, wishes and open questions from a transcript as comments instead of notes, offers a workspace with no tags a starter set once (Trigger Cadence: Daily, Weekly, Monthly, Quarterly; Operations Tags: Bottleneck, Error-prone, Customer steps, Handoff), says where each tag goes, checks cadence against frequency, and lists the tags that repeat a field. log-a-decision sets an entry's current state, future state and exclusions, reads the cost analysis back, points decision comments at the entry, and keeps the title on the `#` line. cost-a-process leads with the entry's cost analysis and keeps its own model for the gaps and the cuts. find-automation-opportunities starts from open pain points and tagged friction, and writes its findings as idea comments. audit-the-map flags stale questions, unanswered pain points, tags that repeat a field, cadence that disagrees with frequency, and cost-changing entries without both sides. start-here counts open comments and entries with a cost analysis. Comments with a type, the state fields and tags need the Puzzle MCP of 2026-11; the state fields and tags are Optimizer plan features.
- **v1.8** (2026-11-11): step tags. read-the-map answers "what is tagged X" across sections and lists the tag groups. build-puzzle-process reads the existing tags in its orient step, proposes them per step in the intake round, links them after the build (create_process carries none), and steers a requested tag that would repeat a role, a person, a tool, an executor or a status toward that field, making it anyway if the user still wants it. find-automation-opportunities can keep its findings as tags, opt in. audit-the-map flags unused and near-duplicate tags. cost-a-process sums cost by tag. start-here counts tags in the readiness check. Tags are an Optimizer plan feature; every skill treats a workspace without them as normal.
- **v1.7** (2026-11-04): build-puzzle-process matches a reference image. When the user gives a picture or names the layout, the proposal names which steps sit in which row, the handles follow the picture, and the builder places the steps by hand on the canvas, then checks every step is still in the section and the positions held after a reload. map-the-team draws org and people charts top to bottom, infers reporting lines from title seniority, and runs every reporting line from the manager's bottom handle to the report's top handle.
- **v1.6** (2026-10-23): three skills from the Circle AI skills library, generalized: brief-a-role, change-impact, evaluate-the-stack. build-puzzle-process reads a tool's configuration as a source (pipelines as steps, automations as drops). find-automation-opportunities now finds bottlenecks, waits, hand-backs, ownership gaps and double entry, tiers everything, and annotates steps only when asked.
- **v1.5** (2026-10-23): start-here rounds out a workspace Puzzle's onboarding has already seeded, in five approved stages, then rounds out the first map; every write skill ends its proposal with the same push plan block. The standalone build-puzzle-process repo is archived.
- **v1.4** (2026-10-22): share-the-map, and a one-line offer to share at the end of every build.
- **v1.3** (2026-10-22): build-puzzle-process now builds from a transcript, notes or a document with stated and inferred steps kept apart and confirmed in the intake round; the one-section rule becomes as few sections as possible, 10 to 25 steps each; map-tools-and-data creates tool groups only past twelve tools.
- **v1.2** (2026-10-22): two more skills. map-tool-assets pulls what lives inside connected tools into the map and links it to steps; start-here is the install and readiness check that proposes where to begin and records a setup entry. map-tools-and-data hands bulk assets to the new skill.
- **v1.1** (2026-10-22): build-puzzle-process connector rules rewritten. One right-to-left default with three exceptions (automation drop, one-step loop-back, arc past other steps), go-to steps for anything that would cross, structural rules for conditionals set by the `steps` order, a two-call handle pass (default on every connection, then the exceptions), a visual-check fallback chain that includes computer use, and a worked example taken from a map that had gone wrong.
- **v1.0.1** (2026-10-22): build-puzzle-process description shortened to fit the 1,024-character limit on skill uploads, so the `.skill` file saves in claude.ai, Desktop and Cowork without editing.
- **v1.0** (2026-10-21): the nine skills, the plugin manifests, the packaged `.skill` files.

## License

[MIT](LICENSE). Built by [Brian Ragone](https://www.linkedin.com/in/bragone/), founder of [Puzzle](https://puzzleapp.io).
