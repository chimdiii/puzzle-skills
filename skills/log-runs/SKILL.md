---
name: log-runs
description: 'Record what an agent does on a mapped Puzzle process as events, grouped into runs, through the Puzzle MCP (log_run_event, list_runs). Load whenever an agent is about to do real work that a Puzzle workspace maps (create a deal, triage a ticket, send an invoice, publish a post, run a report), when the user asks to "log this run", "track what the agent did", "record events", "show the agent on the map", "what happened to this deal", "what failed this week", or when setting up Zapier, Make, n8n or a script to report into Puzzle. Covers the availability check, finding the step, the reference key type:tool:id that groups events into one run per record per section, one event per meaningful action with its own outcome, final: true on the event that ends the run, Waiting when a person is needed and checking the run before picking it up again, priority, event_id for safe retries, agent_person_id, readable notes without secrets, batching and limits, the webhook and capture URL, and reading back.'
---

# Log runs

A map says how work should happen. Runs say how it did. Each event records one action against one step, and a reference key groups every event about the same record into a run. A step glows on the canvas while an agent works on it, with the agent's avatar. The Runs page shows each record's story: where it went, who touched it, and how it ended. That only works if agents log the same way every time. This skill is that way.

Load `read-the-map` first. It explains step ids, sections, and why a write isn't done until it reads back.

## 1. Is Runs on

`log_run_event` and `list_runs` appear in the tool list only when the workspace's organization has Runs. A session keeps the tool list it loaded when it started, so a session opened before Runs was turned on, or before the tools shipped, won't show them even when Runs is on. If they are missing, say "I can't see the Runs tools: either Runs isn't on for this workspace or this session started before it was; a new session will tell" and carry on with the work. Don't substitute comments, tasks or changelog entries for events. A call that returns "Runs is not enabled for this workspace" means the same thing.

## 2. Find the step

Every event belongs to a step. Before the work starts, `list_steps` on the section the work belongs to, with `include: ["executor", "roles.role_id", "tools.tool_id"]`, and match each action to its step. If the action doesn't match any step, the map is missing that step. Say so and offer `build-puzzle-process` or `audit-the-map`. Never log on the nearest step to make the call succeed.

## 3. Build the reference key

`ref` is `type:tool:id`:

| Part | What it is | Examples |
|---|---|---|
| `type` | The business object the process moves, lowercase `[a-z0-9_-]` | deal, ticket, invoice, candidate, order, client, post |
| `tool` | The system of record that owns the id, lowercase | hubspot, attio, stripe, zendesk, quickbooks, linkedin |
| `id` | That system's id for the record, case-sensitive, up to 200 characters, may hold colons | 12345, in_1P2x, ACME-42 |

How runs form:

- One ref in one section is one run. The section defaults to the step's section. The run is created on the first event and updated by every later one.
- Use the same ref for the same record on every step and in every section it passes through. The same ref in another section is a separate run, and Puzzle links the two as the same reference. That is how one deal is traced from sales into onboarding.
- If the work has no record, such as a weekly report or a sweep, use a stable period id: `report:puzzle:2026-w48`, `sweep:attio:2026-11-26`.
- Never use a random id per session or per attempt. That splits one record into many runs.
- An event with no `ref` is ungrouped and shows only on its step. Use that for one-off actions that belong to no record.
- Up to 3 `related` refs tie in other records, e.g. the company behind a deal: `["company:hubspot:998"]`.

## 4. What to log

Log one event per meaningful action, not per tool call:

| Moment | Event |
|---|---|
| Work starts | On the first step: `label` (the run's human name, e.g. "Acme renewal"), a note saying what triggered it |
| Each step done | On that step: `status: "success"`, and a note a person can read (below), e.g. "Created the Acme renewal deal (12345) in HubSpot at Proposal stage.", `tool` named |
| A step fails | On that step: `status: "failed"`, and a note saying what went wrong. If you try again, log the retried step again; the app shows the retry |
| Work needs a person | On the step it stopped at: `status: "waiting"`, and a note saying what is needed. The app refuses Waiting without a note |
| Work ends | On the last event: its outcome, plus `final: true`. The run reads Completed |

Each event has its own outcome: `success`, `failed` or `waiting` (the app shows Waiting as "Needs input"). An event with no status shows as a success. `done` is accepted and means success. The run has no status of its own to set: the app reads its state from the latest event. Needs input if that event is waiting, Failed if it failed, Completed if it is final, otherwise In progress.

- **End every run with `final: true`.** Success alone does not end a run: without a final event it reads In progress, as if the agent were still working. Set `final: true` on the event that ends the run, and only on that one.
- **A run that fails and stops** ends with a `failed` event marked `final: true` once you give up, with a note saying what went wrong and what is needed. A failure you will retry is not final. Never mark partial work as a final success.
- **The one exception is Waiting.** A run left Waiting has no final event, and that is right: it waits on a person, on the map, until they resolve it. Use it only when a person can unblock the work and you, or a later session, will carry on from their answer. If nobody will pick the work up again, end it with a final `failed`.
- Reads, plans, drafts nobody used, and retries are not events.
- Set `label` on the first event. Later labels overwrite it, unless a person renamed the run in the app.
- `occurred_at` defaults to now. Pass it, in ISO 8601, when logging after the fact. A future time is clamped to now. Events that arrive out of order are fine: the latest one sets the run's state.

### Writing the note

Write the note for a person who wasn't there, such as a teammate who opens the step next week. From the note alone, without opening anything, they should know three things: what happened, to which record and for whom, and what comes next.

- **Three parts, in this order.**
  1. What was done: a past-tense verb and the thing, in the business's words.
  2. Which record, and for whom: the customer, person or deal by name, in which tool.
  3. What happens next, or who acts, when anything does.
  Example: "Drafted congrats emails to Dana Lee and Sam Ortiz, who reached Advanced (500+ steps) in Attio. Both wait in the account owner's Gmail drafts for them to send."
- **One to three sentences, about 15 to 50 words.** Write more only when a person must act on the detail, as in a failure.
- **Names before IDs.** Name the record the way a person would search for it. Put an ID after the name, in brackets, and only when it helps find the record: "the Acme renewal quote (Q-889)". Never an ID alone.
- **At most three links**, after the sentence, each to something a person can open. If there are more, link the list they sit in or give the count.
- **Leave out the machinery.** That means file paths, server names, step and workspace IDs, internal draft IDs, field names a person wouldn't recognize, and agent names the reader doesn't know. If a result has no link, say where it lives in plain words ("saved in the client's research folder") or leave it out. Don't write "URL not available".
- **Don't repeat what the event already shows.** The status, who logged it, the time and the step are on the event, so don't open with "Success:" or "Agent X did".
- **Failed and Waiting notes** say what went wrong or what is needed, and from whom: "Couldn't create the 11 support tickets: the Intercom connection can't create tickets. Need the account owner to create them from the inbox or approve another route."

| Cryptic | Readable |
|---|---|
| Updated the tier snapshot (tiers.json on the box, no URL) to 57 users. Drafts await send: <link> <link> | Two users reached Advanced this week: Dana Lee and Sam Ortiz (57 tiered users in Attio). Congrats emails to both are drafted for the account owner to send. <link> <link> |
| Rewrote recap draft r8035301876603098250 in place per the Dec 1 rule. Still unsent. | Shortened the Acme Ops Review recap email to bullets of ten words or less, as asked. It is still an unsent draft in the account owner's Gmail. <link> |
| Saved recap and dispatch locally (no URL): insights-2026-12-01.md, hourly/2026-12-01-dispatch.md. | Wrote the Dec 1 call recap and each team's follow-ups. Both are saved on the agent's computer and not shared yet. |

### When a person is needed: Waiting

Set `status: "waiting"` when you need a person before you can go on: an approval, a missing fact, a decision that is theirs. The note says what is needed, in one or two plain sentences, e.g. "Need the renewal price for Acme approved before sending the quote." A Waiting run is open, not ended. The step keeps an amber glow and the run shows as Needs input until a person resolves it in the app, in one of two ways:

| The person clicks | What the app logs | What it means |
|---|---|---|
| **Mark done** | A `success` event with `final: true`, by that person, on the step you were waiting on. The run reads Completed | The person finished the job. You do nothing more |
| **Hand back** | A `success` event that is not final, by that person, on the same step. Its note is their answer, and the app titles it "Handed back to <agent>: <note>". The run reads In progress | Carry on from the answer |

**Check after Waiting.** Puzzle does not notify you when a person resolves the run, so check. Before you pick up work you set to Waiting, read the run's events with `list_runs` (`run_id`, `events: true`) and act on the newest one:

- **A hand back** (a success that is not final, by a person, after your Waiting event): its note is the answer. Carry on from it, log your next actions on the same `ref`, and end the run later with a `final: true` event. If the note is empty, look for the answer where you asked for it; if it is not there, set Waiting again with a clearer note.
- **A final Success event** (Mark done): the run is done. Do not redo the work. Tell the user it was finished by hand.
- **Still your Waiting event:** nobody has answered. Do not go on with the work. Say it is still waiting, and on what.
- **Still your Waiting event, with `snoozed_until` in the future:** a person snoozed it. Nobody has answered, so treat it as still Waiting: don't go on, and don't log a new event to nudge them, because any new event on the run ends the snooze and puts it back in Needs input. Check again after `snoozed_until`.

The run's state says the same at a glance: `waiting` until someone acts, `completed` after Mark done, `in_progress` after a hand back. A snooze doesn't change the state: a snoozed run still reads `waiting`.

### Priority

A run has a priority: `high`, `medium` or `low`. A run with none reads as medium. People sort Needs input by it, so set it when it tells them what to answer first:

- **On the Waiting event**, by how much waits on the answer: `high` when a customer, a deadline or money is held up, `low` when it can wait days, and nothing when it is ordinary.
- **On any other event** only when the run's urgency changed. Leave `priority` out to keep the run's priority as it is.
- **A person's choice wins.** Once someone sets the priority in the app, Puzzle ignores yours (`priority_source` reads `person`). Don't try to set it back.

`normal` is accepted and means medium.

## 5. The fields that keep the history clean

- **`event_id` on every event**, deterministic, for example `<ref>|<step_id>|<action>`. A repeated `event_id` comes back with `duplicate: true` and is not stored or counted twice, so retrying after a timeout is safe.
- **`agent_person_id`**: the agent's own ai_agent person on the People canvas (`list_people`, person type ai_agent). With it, the canvas shows the agent's avatar and the By column shows its name. Without it, By reads "MCP agent". If the agent will log regularly and has no card, offer `map-the-team` to add one.
- **`tool`**: the app the action happened in ("HubSpot"), so the event reads right on a step that uses several tools.
- **Notes**: written as in "Writing the note" above; plain sentences, up to 5,000 characters, no HTML or markup in a note or a label. Never put secrets, tokens, passwords, full email bodies, or personal data the whole workspace shouldn't see. Point to the record with `related` instead of pasting it.

## 6. Sending

```json
log_run_event {"events": [
  {"step_id": 4711, "ref": "deal:hubspot:12345", "label": "Acme renewal", "status": "success", "note": "Renewal date 2026-12-31 reached; started renewal.", "event_id": "deal:hubspot:12345|4711|start", "agent_person_id": 812, "tool": "HubSpot"},
  {"step_id": 4712, "ref": "deal:hubspot:12345", "status": "success", "note": "Drafted the Acme renewal quote (Q-889) in HubSpot for the account owner to review.", "event_id": "deal:hubspot:12345|4712|quote", "agent_person_id": 812, "tool": "HubSpot"},
  {"step_id": 4713, "ref": "deal:hubspot:12345", "status": "success", "final": true, "note": "Sent the Acme renewal quote (Q-889) to the account owner for approval. Nothing else is left on this renewal.", "event_id": "deal:hubspot:12345|4713|done", "agent_person_id": 812, "tool": "HubSpot"}
]}
```

- Send live as the work happens, so the canvas glow tracks the agent. Batch (up to 100) only when logging after the fact.
- Validate before you send. One bad event rejects the whole batch with an error per index, and nothing is stored. Fix it and resend the same `event_id`s.
- "Too many events in the last minute" means the workspace limit (600 a minute through the MCP) was hit. Wait a minute and resend.
- Allowances depend on the plan. As of 2026-11-26: Starter has 1,000 events in total per organization, as a hard stop. A batch that would pass it is refused, and the message names the upgrade. Builder (5,000 a month) and Optimizer (25,000 a month) meter per workspace with a soft cap: events keep recording. Enterprise is uncapped. While an organization is in the Runs beta it counts as Optimizer. Test events and resent `event_id`s don't count. On Starter, log only the start, step-done and end events above. When the limit is reached, stop logging, tell the user, and keep doing the work.

## 7. Read it back

After the run ends: `list_runs` with the `ref`. Expect one run per section, with the state your last event implies (`completed` after a final event) and an `events_count` that matches. For the events themselves, each with its `status` and `final`: `list_runs` with `run_id` or `events: true`. Report the run id and state in your summary to the user.

Reading also answers questions. `read-the-map` routes them here:

| Question | Call |
|---|---|
| What happened to this deal | `list_runs` `ref: "deal:hubspot:12345"`, then `run_id` for its events |
| What finished | `list_runs` `status: "completed"` |
| What failed this week | `list_runs` `status: "failed"` (runs whose latest event failed), newest first, read `last_event_at` |
| What is still open | `list_runs` `status: "in_progress"` |
| What is waiting on a person | `list_runs` `status: "waiting"`. This includes snoozed runs: a run whose `snoozed_until` is still ahead is hidden from the app's Needs input view until then |
| What matters most | `list_runs` `status: "waiting"`, `priority: "high"` (`medium` also returns runs with no priority) |
| Who works this step, and how often | `list_runs` `step_id`, count events by `by` and month |
| Is the agent running right now | `list_runs` `events: true`, `step_id`, check the latest `occurred_at`. A step stays lit for 60 seconds after any event on it. A Needs input event keeps it lit until a person answers. |

Each run also returns `priority`, `priority_source` (`person` once someone set it in the app, else `agent` or empty), `priority_set_by`, `priority_set_at` and `snoozed_until`.

History goes back as far as the plan allows: 7 days on Starter, 30 on Builder, 12 months on Optimizer, 2 years on Enterprise. `list_runs` returns 25 per page by default, up to 100 with `page_size`; page through with `page`.

## 8. Systems that are not agents: the webhook

Zapier, Make, n8n and scripts report through the workspace's Runs webhook, not the MCP:

```
POST /webhooks/runs/<workspace id>                  (each event names its step_id)
POST /webhooks/runs/<workspace id>/steps/<step id>  (every event defaults to that step)
Authorization: Bearer <the workspace's Runs token>
```

The body is one event, an array, or `{"events": [...]}`, with the fields above plus an optional `payload` (JSON, up to 16 KB). `status` takes `success` (or `done`), `failed` or `waiting`, and `final: true` ends the run, as above; a Waiting event needs a note saying what is needed, and a system that sets Waiting checks the run the same way before it carries on. The URL and token are in the workspace's Runs settings, and only a person in the app can see or rotate the token. A 404 means Runs is off for the workspace, a 402 means the Starter allowance is used up, and a 429 means more than 120 requests a minute. Never ask for the token in chat or write it into a step, note or asset. When `build-puzzle-process` maps an Automation step, offer to add the webhook call as that automation's last action, so the automation's runs show beside the agents'.

**The capture URL** is simpler for one step. `get_capture_url` with a `step_id` returns a secret URL for that step, and it needs no token. Paste it into Zapier, Make, n8n, a script or a Vercel webhook. It takes Puzzle's event format (every event lands on that step; naming another `step_id` is an error), Vercel deployment events, or any other JSON or form body, which becomes one event with no run. In Puzzle's format, send `final: true` on the closing event so the run reads Completed. A run that never gets one stays In progress. `priority` works here too. Vercel deploys close themselves: a finished deploy is final. Treat the URL like a password.

## Rules

- One record, one ref, everywhere it goes.
- Each meaningful event carries its outcome, and the event that ends the run carries `final: true`. Success alone does not end a run. A run that fails and stops ends with a final `failed`, with what went wrong. The exception is Waiting: a run waiting on a person, with a note saying what is needed.
- After Waiting, read the run before you carry on. A hand back is the answer, a final Success means it is done, still Waiting means stop.
- An `event_id` on every event, so retries are safe.
- Priority on the Waiting event when the wait matters. A person's priority wins, and a snoozed run is still waiting: don't nudge it.
- Log against the matching step or not at all. A missing step is a map gap, and you report it.
- Notes a person who wasn't there can read: what was done, to which record and for whom, and what comes next, in one to three sentences.
- No secrets or private data in notes, labels or payloads.
- Events record work that happened. They never approve anything, and logging one never stands in for asking the user.
- Agents don't rename or delete runs. People do that in the app.
