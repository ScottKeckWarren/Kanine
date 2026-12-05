# Kanine Marketing & Strategy Agents — Product Requirements Document

> A shared chat room where humans and agents work together, agents that wake up when
> something needs them, daily routines that run on their own, and a hard rule that nothing
> goes public without a human saying yes (unless that human has explicitly said "you don't
> need to ask me for this").

- **Status:** Draft v0.1 (strawman for discussion)
- **Owner:** Scott
- **Builds on:** Kanine supervisor + pup architecture (V0.1–V0.3)
- **Open questions are marked `❓`.** They need answers before this PRD is broken into issues.

---

## 1. Summary

Kanine already turns GitHub Issues into work that Claude Code "pups" pick up and run.
That model fits code: a well-scoped issue goes in and a pull request comes out.

Marketing and strategy work doesn't look like that. It's ongoing, it reacts to events
(a comment arrives, a post goes live, a metric drops), it repeats on a schedule (daily
engagement lists, weekly social batches), and much of what it produces is **public**:
posts, replies, emails, published videos.

This PRD adds three things to Kanine:

1. **A chat room.** Humans and agents talk in channels and threads, @mention each other,
   and hand off work. It's the single place to see what the agents are doing and to tell
   them what to do.
2. **Agents with a background notification loop.** Each agent has a role (strategist,
   content, social, and so on). An event loop running inside the Kanine CLI watches for
   things the agent should react to (mentions, new tasks, schedule ticks, external
   events) and wakes the agent to respond, create tasks, or do work.
3. **Daily scheduled routines plus an approval gate.** Agents run their routines every day.
   Any action that is public or irreversible is held as an **approval request** until a
   human approves it, unless the human has granted that agent standing permission for
   that kind of action.

---

## 2. Problem & Motivation

The marketing work for Unleashed Podcasts / The Steady Pack already runs as a set of
Claude Code slash commands in `blog.unleashedpodcasts.com/.claude/commands/`:
`linked-daily`, `shorts-daily`, `substack-daily`, `socials`, `weekly:social`,
`weekly:shorts`, `generate-leads`, `marketting-next-steps`, `podcast:post-publish`,
and others.

They work, but:

- **Scott is the scheduler.** Nothing runs unless Scott remembers to start it. Daily
  routines get skipped.
- **Scott is the message bus.** Output from one command (a new blog post) has to be
  carried by hand to the next one (`add-to-social-queues`, `post-publish`).
- **No shared memory of what happened.** Each session starts cold. Decisions,
  approvals, and results live in markdown files and Scott's head.
- **Approval is implicit.** Each command asks for approval in its own way, mid-session,
  so Scott has to sit there for the session to finish.

The aim is to automate the repetitive parts of the business while keeping a human in
control of anything the public sees.

---

## 3. Goals & Non-Goals

### 3.1 Goals

1. A persistent chat room with channels and threads where humans and agents post,
   @mention each other, and see each other's work.
2. Named agents with defined roles, instructions, tools, and limits.
3. A background notification loop in the Kanine CLI that wakes the right agent when
   there's something for it to handle, without a human starting a session.
4. Scheduled routines per agent (daily, weekly, cron-style).
5. Agents can create tasks for themselves, for other agents, and for humans.
6. **Human in the loop by default:** every public or irreversible action needs explicit
   approval.
7. **Graduated autonomy:** a human can grant an agent standing permission for a specific
   kind of action, scoped and revocable, and everything it does under that permission is
   still logged.
8. A full audit trail: who asked, what the agent did, who approved, what went out.

### 3.2 Non-Goals (initial releases)

- Not a general-purpose team chat (no Slack replacement, no file sharing beyond what
  agents need, no voice/video).
- No multi-tenant or SaaS hosting. It runs on Scott's machine or one small server.
- Agents don't spend money (ads, paid tools) in v1, even with approval. ❓ Confirm.
- No autonomous strategy changes. Agents can *propose* changes to the marketing plan,
  but only humans change it.
- Not replacing the existing slash commands. Agents should *call* them (see §8.4).

---

## 4. Users

| User | Needs |
|---|---|
| **Owner (Scott)** | See what agents are doing, approve or reject public actions quickly (ideally from a phone), grant or revoke autonomy, steer strategy. |
| **Collaborators** (future) ❓ | Join the chat, approve within their area, assign tasks. Do we need roles and permissions for multiple humans in v1? |
| **Agents** | Know their role, get woken up for relevant events, read context, act through approved tools, ask humans when blocked. |

---

## 5. Core Concepts

| Concept | Description |
|---|---|
| **Room** | The chat space. Contains channels. |
| **Channel** | A topic stream, e.g. `#general`, `#social`, `#content`, `#approvals`, `#leads`. |
| **Thread** | Replies attached to a message. Each task and each approval request gets its own thread. |
| **Member** | A human or an agent. Both post messages and can be @mentioned. |
| **Agent** | A configured persona: role, system prompt, allowed tools, working directory, schedule, autonomy grants, and budget. Runs Claude Code headlessly when woken. |
| **Event** | Something that might need an agent's attention: a message, a mention, a task change, a schedule tick, an approval decision, an external webhook. |
| **Subscription** | The rules for which events wake which agent (e.g. Social Agent wakes on `@social`, anything in `#social`, and new comments on our posts). |
| **Wake** | One run of an agent in response to one or more events. It gets the events plus context, then responds, creates tasks, or requests approval. |
| **Routine** | A scheduled job owned by an agent, e.g. "every weekday at 7:40, run `linked-daily` and post the list to `#social`". |
| **Task** | A unit of work with an owner (agent or human), status, and thread. ❓ Where tasks live; see §7.4. |
| **Action** | Anything an agent does through a tool. Each action has a **risk class** (§7.5). |
| **Approval Request** | A proposed public or irreversible action, held until a human approves, edits, or rejects it. |
| **Autonomy Grant** | Standing permission from a human letting an agent take a specific class of action without asking. Scoped, can expire, and can be revoked. |

---

## 6. Proposed Agent Roster (v1)

A starting set, mapped onto the commands that already exist. ❓ Too many for v1? A
smaller start is **Strategist + Social**.

| Agent | Responsibility | Existing commands it would drive | Example routines |
|---|---|---|---|
| **Strategist** | Owns the marketing plan and priorities; reviews results; proposes what to do next; assigns tasks to other agents. | `marketting-next-steps`, `brainstorm-ideas` | Daily: morning brief in `#general` (yesterday's results, today's plan, pending approvals). Weekly: plan review and re-rank. |
| **Content** | Blog outlines, titles, reviews, post-publish follow-through. Scott writes the prose. | `draft-post`, `title-brainstorm`, `review-post`, `add-to-social-queues`, `podcast:post-publish` | On new post published: queue social, build pins/shorts plan. |
| **Social** | Daily engagement lists, post drafts, scheduling (via Zernio), comment replies. | `socials`, `social-post`, `linked-daily`, `shorts-daily`, `substack-daily`, `weekly:social` | Daily: engagement lists, 1 post draft. Weekly: full week of LinkedIn. |
| **Video** | Shorts scripts, Pocket Cards, take splitting. | `weekly:shorts`, `weekly:pocket-cards`, `shorts-post`, `split-take` | Weekly: pick 7 stubs, build a take. |
| **Growth / Leads** | Finding and enriching potential customers; outreach drafts. | `find-potential-customers`, `generate-leads` | Daily: N new leads created; outreach drafts for approval. |
| **Analyst** | Pulls metrics, writes insights, flags anomalies, updates `traffic-experiments.md`. | (new) | Daily: metrics snapshot. Weekly: experiment readout. |

---

## 7. Functional Requirements

### 7.1 Chat room

- **FR-1** Channels, threads, and @mentions (`@social`, `@scott`, `@here`).
- **FR-2** Messages are persisted and searchable; history survives restarts.
- **FR-3** Agents post as themselves (name + role badge); humans can tell instantly
  whether a message is from a human or an agent.
- **FR-4** Agents can post structured messages: plain text, task cards, approval cards,
  and reports (markdown).
- **FR-5** A human can reply to an agent in a thread, and the reply wakes that agent.
- **FR-6** **Client surface: Discord (decided).** Kanine is the engine and holds the
  data; a private Discord server is the interface humans use, on desktop and phone.
  Agents run no chat of their own. See §8.6 for how the bridge works. The SQLite store
  stays the source of truth, so a TUI or web client can be added later without
  rework.

### 7.2 Notification loop

- **FR-7** A long-running loop inside the Kanine process (the existing ReactPHP event
  loop in the supervisor) receives events and decides which agents to wake.
  ❓ The original ask said "a JavaScript loop". Kanine is PHP, and ReactPHP gives the
  same Node-style non-blocking event loop. Did you mean that style of loop, or do you
  specifically want a Node.js process? Recommendation: stay in PHP/ReactPHP unless
  there's a strong reason.
- **FR-8** Event sources in v1: chat messages/mentions, task changes, schedule ticks,
  approval decisions. Later: inbound webhooks (new comment, new subscriber, post live,
  metrics threshold).
- **FR-9** **Debounce and batch:** several events for the same agent within a short
  window (e.g. 30s) produce one wake with all of the events, not N wakes.
- **FR-10** **One wake at a time per agent.** Events that arrive during a wake are
  queued for the next one.
- **FR-11** **Loop protection:** agent-to-agent mentions carry a hop count; a chain
  stops after N hops (default 3) and pings a human. Each agent also has a cap on wakes
  per hour.
- **FR-12** A wake runs Claude Code headlessly (reusing `ClaudeRunner`) with: the
  agent's system prompt, the triggering events, recent thread context, open tasks, and
  pending approvals. The agent replies through a defined set of tools (§8.3), not by
  free-form stdout parsing.
- **FR-13** Wake status (queued / running / done / failed) is visible in the room.

### 7.3 Scheduled routines

- **FR-14** Each agent defines routines in config with a cron expression and timezone.
- **FR-15** A routine fires a `schedule.tick` event into the same loop, so routines and
  reactions share the same queueing, budget, and approval logic.
- **FR-16** Missed runs (machine asleep or process down): ❓ catch up once on startup,
  or skip? Recommendation: run once on startup if missed within the last N hours,
  otherwise skip and note it in `#general`.
- **FR-17** Each routine posts its result to a named channel, or says "nothing to do".
- **FR-18** Humans can pause/resume a routine or run it now from chat (`/run social.daily`).

### 7.4 Tasks

- **FR-19** Agents and humans can create tasks, assign an owner, set a due date, and
  link them to a thread.
- **FR-20** Agents can pick up tasks assigned to them on their next wake.
- **FR-21** Tasks assigned to a human show up in that human's queue and in the morning
  brief.
- **FR-22** ❓ **Where tasks live.** Options:
  - (a) GitHub Issues with labels, which matches Kanine's existing "GitHub is the
    source of truth" principle. Code-type tasks can flow to pups unchanged.
  - (b) A local task store next to the chat database (faster, works offline, no API
    rate limits, and doesn't clutter the repo with 30 "comment on these 5 posts"
    issues a day).
  - **Recommendation:** a hybrid. Short-lived operational tasks stay local. Anything
    that needs code or a real deliverable becomes a GitHub issue, so pups can pick it
    up.

### 7.5 Approval gate and autonomy

The core safety requirement of this PRD.

- **FR-23** Every tool an agent can call has a **risk class**:

  | Class | Meaning | Examples | Default |
  |---|---|---|---|
  | `read` | Reads data, no side effects | Fetch analytics, read files, web research | Allowed |
  | `internal` | Changes our own private state | Draft a post, create a task, post in the chat room, write to a queue file | Allowed |
  | `public` | Anyone outside can see it | Publish/schedule a social post, reply to a comment, publish a blog post, push to the live site | **Needs approval** |
  | `external-contact` | Reaches a specific person | Send an email/DM to a lead or guest | **Needs approval** |
  | `irreversible` / `spend` | Can't be undone or costs money | Delete content, buy ads, change billing | **Needs approval; cannot be auto-granted in v1** |

- **FR-24** A gated action produces an **Approval Request** in `#approvals` (and the
  originating thread) showing: the agent, why it wants to do this, exact content
  (rendered preview), target (platform/account/recipient), timing, and anything
  attached.
- **FR-25** Humans can **Approve**, **Approve with edits** (edit the content, then
  approve), **Reject with a reason** (the reason goes back to the agent), or
  **Snooze**.
- **FR-26** Approved actions execute exactly what was approved, byte for byte. If the
  agent wants to change anything, that's a new request.
- **FR-27** Unanswered requests expire after a configurable time (default: 72h, or
  sooner if the content is time-sensitive) and the agent is told.
- **FR-28** **Enforcement is in code, not in the prompt.** Agents never hold the
  credentials for public tools. Public tools are only callable through the gate, which
  checks for an approval or a matching grant before executing. An agent that "decides"
  to skip approval simply can't.
- **FR-29** **Autonomy grants:** a human can grant an agent permission for a
  *specific* action scope, e.g.:
  - "Social may schedule LinkedIn posts from the approved weekly batch without asking"
  - "Social may reply to comments on our own posts, max 10/day, no links"
  - "Growth may create leads in the CRM" (already `internal`)

  Each grant has: agent, action type, scope constraints (platform, account, daily cap,
  content rules), optional expiry, who granted it, and when.
- **FR-30** Grants are created and revoked from chat (`/grant`, `/revoke`) and are
  visible in one list. A global **pause all agents** kill switch stops every pending
  and future action immediately.
- **FR-31** Actions taken under a grant still post an "I did X under grant Y" message,
  so the audit trail is complete and a human can spot problems.
- **FR-32** ❓ Should grants be able to degrade automatically, e.g. a grant is revoked
  if a human rejects or deletes something posted under it?

### 7.6 Audit and observability

- **FR-33** Append-only audit log of: wakes (trigger, cost, duration), tool calls, approval
  requests and decisions, grant changes, and executed public actions (with the external
  URL/ID of what was posted).
- **FR-34** Per-agent token/cost tracking (extend the existing `UsageTracker`) with
  daily budgets; an agent that hits its budget stops and posts a notice.

---

## 8. Technical Approach (initial thoughts)

### 8.1 Fit with existing Kanine architecture

| Existing piece | Reuse |
|---|---|
| ReactPHP event loop + `HttpServer` | Host the notification loop and the chat/approval API. |
| `ClaudeRunner` | Run an agent wake headlessly. |
| `QuestionStore` (pup asks, human answers) | Generalizes into chat threads + approval requests. |
| `UsageTracker` | Per-agent budgets. |
| Label → prompt files (`.kanine/labels/{label}/prompt.md`) | Same pattern for agents: `.kanine/agents/{agent}/prompt.md`. |
| Pups | Agents can create code-type GitHub issues that pups then work. |

### 8.2 Persistence

Chat history, tasks, approvals, grants, and the audit log must survive restarts, which
is a departure from Kanine's in-memory v1. Recommendation: **SQLite** (single file, no
server, easy to back up). ❓ Agreed?

### 8.3 How agents act

Agents act through a small set of tools exposed to Claude Code (likely an MCP server
provided by Kanine): `post_message`, `create_task`, `update_task`, `request_approval`,
`read_thread`, `list_tasks`, plus the domain tools (social scheduling, analytics,
lead creation). Risk classes are attached to the tool definitions. Public tools
route through the gate (FR-28).

### 8.4 Reusing the existing slash commands

Agents work in the `blog.unleashedpodcasts.com` checkout and invoke the existing
commands. Many of those commands are written to "walk Scott through" decisions
interactively. ❓ They'll need a non-interactive mode where the "ask Scott" points become
chat messages or approval requests. Decide whether to adapt each command or wrap them.

### 8.5 Configuration sketch (agents)

```yaml
# .kanine/agents.yaml (illustrative)
agents:
  social:
    display_name: Social
    prompt: .kanine/agents/social/prompt.md
    workdir: ../blog.unleashedpodcasts.com
    subscribe:
      mentions: true
      channels: ["#social"]
      events: ["post.published", "comment.received"]
    routines:
      - id: social.daily
        cron: "40 7 * * 1-5"
        timezone: America/Detroit   # ❓ confirm
        run: "/linked-daily"
        post_to: "#social"
    budget:
      daily_usd: 3.00
      max_wakes_per_hour: 6
    grants: []   # managed from chat, stored in the DB, not here
```

### 8.6 Discord bridge

The bridge is a Kanine subsystem that keeps a private Discord server and Kanine's store
in step, in both directions.

**Connection.** A Discord bot (one application, one bot token) connects outbound over
the Discord **Gateway** (a WebSocket) from inside the Kanine process. Button clicks and
slash commands also arrive over the Gateway when no Interactions Endpoint URL is set.
So **no public URL, open port, or TLS certificate is needed**, and it works from a
laptop. Candidate library: **DiscordPHP** (`team-reflex/discord-php`), which is built
on ReactPHP and can share the supervisor's event loop.
❓ Check its `react/*` version constraints against Kanine's `react/http ^1.11` before
committing to it. The fallback is a thin Gateway client of our own on `ratchet/pawl`
plus Guzzle for REST.

**Source of truth.** Kanine's SQLite store, not Discord. Every Discord message the
bridge cares about is mirrored in, with a `discord_message_id ↔ message_id` mapping.
If Discord is down, agents keep working and queue their posts; nothing is lost.

**Mapping:**

| Kanine concept | Discord |
|---|---|
| Room | One private Discord server (guild) |
| Channel | Text channel (`#general`, `#social`, `#approvals`, ...), created by `kanine discord:setup` |
| Thread | Discord thread (one per task and per approval request) |
| Agent posting | A **channel webhook** with the agent's name and avatar set per message, so each agent looks like its own member without one bot per agent. Messages carry a small "🤖 agent" footer (FR-3). |
| `@social` mention | A Discord **role** per agent (`@Social`), or plain-text `@social` parsed by the bridge. ❓ Roles autocomplete on a phone, which is nicer. |
| Approval card | An **embed** (preview, target, timing, reason, untrusted-source flag) with buttons **Approve / Edit / Reject / Snooze** |
| Approve with edits | A **modal** pre-filled with the draft; submit = approve the edited version |
| Reject with reason | A modal with one text field; the reason goes back to the agent |
| Commands | **Slash commands:** `/grant`, `/revoke`, `/grants`, `/pause-all`, `/resume`, `/run <routine>`, `/task new`, `/budget` |
| Notifications to humans | Discord's own push notifications; approvals @mention the approver |

**Flow: human message → agent.**
`MESSAGE_CREATE` on the Gateway → the bridge ignores its own and webhook messages →
stores the message → emits a `chat.message` / `chat.mention` event into the
notification loop (§7.2) → the agent wakes → replies through `post_message` → the bridge
posts it through that agent's webhook.

**Flow: approval.**
The agent calls `request_approval` → Kanine stores the request → the bridge posts the
card in `#approvals` and the task thread → a human clicks **Approve** → the bridge
**acknowledges within 3 seconds** (Discord's hard limit; it uses a deferred response) →
checks the clicker's Discord user ID against the approver allowlist → records the
decision → the gate runs the action → the bridge edits the card to show the result and
link. Buttons are disabled once a decision is made, so a double click can't run an
action twice. The gate also refuses a second execution of the same request.

**Security.**
- Discord user ID → Kanine human mapping, plus an **approver allowlist** in config. Only
  listed IDs can approve, grant, or pause. Anyone else's click gets a private
  "not allowed" reply.
- The bot gets the fewest permissions it needs (send/manage messages, manage webhooks,
  create threads), in one private server only. It ignores DMs and other servers.
- The bot token lives where the GitHub token does (gitignored `kanine.local.yaml` or an
  env var), never in logs.
- Approving from Discord means a compromised Discord account can approve posts. Require
  2FA on approver accounts. ❓ For `irreversible` actions, require a second step
  (type the word "confirm" in the modal)?
- Text posted in Discord by humans is trusted input. Content agents fetched from
  outside (comments, DMs, web pages) stays flagged as untrusted when it's shown in
  Discord.

**Discord limits the design has to respect.**
- Messages max 2,000 characters; embed descriptions 4,096; modal text fields 4,000.
  Long drafts (a blog outline, a week of LinkedIn posts) are attached as a `.md` file
  with a short summary in the message. A weekly batch gets **one approval card for the
  batch**, with per-item reject in a follow-up, to keep approval fatigue down.
- Rate limits per channel and per webhook; the bridge queues outgoing posts and
  respects `429 retry_after`. Agents never call Discord directly.
- Reading message text needs the **Message Content** privileged intent. It's a toggle
  in the developer portal for bots in fewer than 100 servers, so no review is needed.
- Gateway reconnects and session resumes are normal. After a reconnect the bridge
  re-reads recent messages in each mapped channel so nothing posted during the gap is
  missed.

**Privacy trade-off.** Everything shown in Discord is stored on Discord's servers. Lead
contact details and customer data stay in Kanine; Discord shows a summary and a
reference (e.g. "12 new leads, see `kanine leads`"), not the raw records. ❓ Agree?

**Configuration sketch:**

```yaml
# .kanine/kanine.yaml (illustrative)
discord:
  guild_id: "123456789012345678"
  token_env: DISCORD_BOT_TOKEN
  channels:            # filled in by `kanine discord:setup`
    general: "..."
    approvals: "..."
    social: "..."
  approvers:
    - discord_user_id: "..."   # Scott
      name: scott
```

**Work involved (rough breakdown):**

1. Discord app + bot setup and docs; `kanine discord:setup` (creates channels, webhooks,
   agent roles, slash commands; idempotent).
2. Gateway connection on the shared ReactPHP loop, with reconnect/resume and a health
   status.
3. Inbound mirroring: messages, threads, and mentions → store → loop events.
4. Outbound posting: an outbox queue, per-agent webhooks, rate-limit handling, long
   content → attachments.
5. Approval cards: embeds, buttons, modals, deferred acks, approver checks, and card
   updates after execution.
6. Slash commands for grants, pause, routines, tasks, and budget.
7. Tests: the bridge sits behind an interface, so unit tests use a fake Discord client;
   one opt-in integration test runs against a private test server.

### 8.7 Shared bot: one Discord bot, many running Kanine instances

**Decided: the relay ships in v1.** Instances talk to Discord only through the relay.
Direct mode (§8.6) stays as an implementation of the same interface, for tests and
for people who want to run a single instance.

§8.6 assumes one Kanine process owns one bot. This section covers running the bot on
shared infrastructure so several Kanine CLI instances (laptop + always-on box, one per
project, or other people's installs) use the same bot.

❓ **Which "many" do we mean?**
- **(A) Mine:** Scott's own instances, all in one Discord server.
- **(B) Other people's:** OSS users connect their Kanine to a bot we host, without
  making their own Discord app. That makes this a hosted multi-tenant service, which
  conflicts with the current non-goals (§3.2) and adds the work listed under "Tenancy"
  below.

**Why instances can't just share the bot token.** Each Gateway connection made with
the token receives *every* event, so N instances would each wake agents for the same
message. All instances would also share one bot-wide rate limit with no coordination,
so they'd keep hitting 429s. One process has to own the Discord connection.

**Architecture: a relay (hub) plus instances.**

```
Discord ⇄ Kanine Relay (shared, holds the bot token) ⇄ Kanine CLI instances (outbound WebSocket)
```

- **Relay** (`kanine relay`, same codebase, self-hostable): holds the only Gateway
  connection and the bot token. Receives buttons and slash commands on an **HTTP
  Interactions endpoint** (it has a public URL, so it can), owns all outgoing posts and
  rate limiting, and routes events to the instance that owns them.
- **Instance** (`kanine serve`, as today): connects *out* to the relay over a WebSocket,
  so instances still need no public port. Keeps its own SQLite store, agents, loop,
  gate, and approver allowlist. Each instance swaps its in-process Discord client for
  a relay client behind the same `DiscordTransport` interface, so single-instance
  direct mode (§8.6) still works unchanged.

**Routing: who owns what.**
- An instance **claims** Discord resources when it links: a whole server, a
  **category** of channels (e.g. `Kanine: laptop`), or specific channels. Recommended:
  one category per instance, so it's visible in Discord which instance you're talking
  to.
- Threads belong to the instance that owns their parent channel.
- Agent mentions route to the instance that runs that agent. The same agent name on
  two instances in one server is a conflict that `relay:link` refuses.
- Buttons carry their owner in `custom_id` (`{instance}:{request}`), so a click routes
  without a lookup.
- Shared channels (`#approvals` across instances) are possible because cards carry
  their owner, but each card says which instance it's from.

**Delivery when an instance is offline (laptop asleep).**
- The relay keeps a **durable per-instance queue** of events with sequence numbers.
  The instance acks by cursor; on reconnect the relay replays everything after the
  cursor. Event IDs make replays idempotent.
- The relay still acknowledges button clicks within Discord's 3 seconds, then tells the
  clicker privately: "*laptop* is offline; your decision is queued." When the instance
  comes back it applies the decision only if the request hasn't expired or changed
  (FR-26, FR-27).
- Queue retention is limited (e.g. 7 days). After that, the instance is told it missed
  events and re-reads recent channel history.
- Outgoing posts go from instance → relay, and the relay queues and rate-limits them
  across all instances.

**Trust: a compromised relay must not be able to approve things.**
- Discord **signs** every HTTP interaction (Ed25519, with the app's public key). The relay
  forwards the *raw* payload, signature, and timestamp, and **the instance verifies
  Discord's signature itself**, then checks the clicker against *its own* approver
  allowlist. The instance rejects stale timestamps and repeated interaction IDs.
  Result: the relay can delay or drop an approval, but it can't forge one.
- Chat messages arrive over the Gateway and are **not** signed, so the relay could
  forge them. That's acceptable because chat can only wake agents and create internal
  work; anything public still needs a signed approval. This is a good reason to keep
  slash commands that change permissions (`/grant`, `/revoke`) as interactions, never
  as plain-text commands.
- Each instance authenticates to the relay with its own key, issued by
  `kanine relay:link` (device-code style: the CLI shows a code, an admin confirms it in
  Discord). Keys are revocable per instance.
- **The bot token never leaves the relay.**

**Privacy.** Everything going to or from Discord passes through the relay. It stores
only the replay queue and routing tables, drops events once acked, and logs metadata
only, not message text. Lead data rules from §8.6 still apply.

**Tenancy (only for option B).** Bot install via Discord OAuth2 per server; tenant
isolation in the queue and routing; per-tenant rate-limit fairness so one noisy install
can't starve the others; abuse handling; uptime and on-call; and a terms/privacy
policy, because we'd be processing other people's messages. Recommendation: **build the
relay self-hostable for (A) first**. Each OSS user can run their own relay (or use
direct mode), and a hosted version stays a separate later decision.

**Work involved (on top of §8.6):** `DiscordTransport` interface with direct and relay
implementations; the relay process (Gateway owner, interactions endpoint, routing,
durable queue, outbox and rate limiter); the instance ↔ relay WebSocket protocol
(documented in `docs/architecture/`, like `pup-protocol.md`); `relay:link` /
`relay:unlink`; signature verification in the instance; and hosting for the relay
(small always-on box with a public HTTPS URL).

---

## 9. Non-Functional Requirements

- **Safety:** No public action without approval or a matching grant (enforced in code).
  Credentials are only held by the gate. Kill switch takes effect within 5 seconds.
- **Prompt injection:** Agents read untrusted content (comments, DMs, web pages, lead
  research). That content must never be able to trigger public actions by itself. The
  gate plus human approval is the main defense; approval cards should flag when the
  triggering input came from an outside source.
- **Reliability:** The loop runs for days; a failed wake doesn't kill the process; the
  scheduler survives restarts.
- **Cost:** Per-agent daily budgets; batching (FR-9) to avoid wake storms.
- **Latency:** A mention wakes the agent within ~30s (after debounce).
- **Privacy:** Lead and customer data stays local; Discord gets summaries and
  references, never raw records (§8.6).

---

## 10. Phased Roadmap (proposal)

| Phase | Scope | Proves |
|---|---|---|
| **M0 — Chat core + Discord relay** | SQLite store, channels/threads/messages, `kanine relay` (Gateway owner, interactions endpoint, routing, replay queue, outbox), instance ↔ relay protocol, `relay:link`, `discord:setup`, two-way mirroring. Humans only. | Storage, relay, protocol, and API shape. |
| **M1 — One agent, on demand** | Agent config, mention → wake → reply via tools. Strategist only. | Wake loop, tool contract. |
| **M2 — Routines** | Scheduler, catch-up rules, routine output to channels. Strategist morning brief + Social daily lists (all `internal`, no gating needed yet). | Daily value with zero public risk. |
| **M3 — Approval gate** | Risk classes, approval cards with Discord buttons/modals, approve/edit/reject, gated execution of one public tool (e.g. schedule a LinkedIn post via Zernio). | Human-in-the-loop end to end. |
| **M4 — Tasks + more agents** | Tasks, agent-to-agent handoff with hop limits, Content/Video/Growth/Analyst agents. | Multi-agent collaboration. |
| **M5 — Autonomy grants** | Grants, caps, auto-revoke, audit views. | Safe automation. |

---

## 11. Success Metrics

- Daily routines run without Scott starting them on ≥ 90% of days.
- Median time from approval request to decision < 4h (and falling once mobile ships).
- Approval rate of agent proposals (approved as-is vs edited vs rejected): a rising
  "as-is" rate is the signal that grants are safe to give.
- Zero public actions without an approval or grant (audited).
- Hours/week Scott spends on routine marketing ops: ❓ baseline to measure from?

---

## 12. Risks

| Risk | Mitigation |
|---|---|
| Agents post something off-brand or wrong | Default gating; voice rules in prompts; edit-before-approve. |
| Approval fatigue: too many requests, Scott rubber-stamps | Batch requests (one card per weekly social batch, not seven); grants for low-risk repeat actions; track approval latency. |
| Agent loops / runaway cost | Hop limits, wake caps, daily budgets, kill switch. |
| Prompt injection via public content | Gate enforced in code; untrusted-source flag on approval cards. |
| Scope creep into "build Slack" | Strict non-goals; bridge to an existing chat for mobile instead of building one. |
| Kanine's focus blurs (coding board vs business automation) | ❓ See Q1 below. |

---

## 13. Open Questions (to work through together)

1. **Where does this live?** Inside Kanine (same supervisor, new subsystem), a separate
   package that depends on Kanine, or in the blog repo? It changes what Kanine *is*
   (from "GitHub Issues Kanban for coding agents" toward "agent operations platform").
2. **"JavaScript loop":** ReactPHP event loop (same style, already in Kanine), or an
   actual Node.js process?
3. ~~**Chat client for v1**~~ **Decided: Discord** (§8.6). Remaining Discord questions:
   agent mentions as roles or plain text; an extra confirm step for `irreversible`
   actions; and whether summaries-only is the right privacy line for lead data.
4. **Tasks:** GitHub Issues, local store, or hybrid?
5. **First agents:** Which one or two give the most value first? (Suggested: Strategist
   morning brief + Social daily lists.)
6. **First public action to gate:** Which one action should M3 prove end to end?
   (Suggested: scheduling a LinkedIn post through Zernio.)
7. **Humans:** Just Scott in v1, or do other people need accounts/permissions?
8. **Where does it run?** Laptop (sleeps → missed routines) or an always-on box?
9. **Spend:** Confirm agents can never spend money in v1, even with approval.
10. **Grant shape:** What's the first thing you'd actually want to hand off fully?
    That tells us what the grant scopes need to express.
11. **Shared bot (§8.7):** the relay ships in v1 (decided). Still open: is it only for
    Scott's own instances (A), or for other people's installs too (B, hosted
    multi-tenant)? Where is the relay hosted?

---

## 14. Glossary

- **Wake** — one headless Claude Code run for an agent, triggered by one or more events.
- **Gate** — the code path that every non-`internal` action goes through; it checks for
  an approval or a grant before executing.
- **Grant** — standing, scoped, revocable permission for an agent to take a class of
  action without per-action approval.
