# IPE Social Interface — Product Sensibility

*Prepared for UI mockup generation. Describes what the Clarkware IPE looks and feels like as a complete product, combining technical work execution with conversation and social elements.*

March 2026.

---

## What This Document Is For

This document is written to help a UI designer or mockup tool (Stitch) understand the full character of the Clarkware IPE — not just its data model or its technical components, but what it should feel and look like, what it borrows from, where it departs from its influences, and how conversation and work are supposed to coexist in the same environment.

Think of this as the brief you'd hand to a visual designer before opening Figma.

---

## The One-Sentence Product Description

**The Clarkware IPE is what you get if you gave a Discord server, a GitHub repository, and a firmware debugger to a manufacturing technician and told them it all had to work in one window at their bench.**

---

## What Kind of Software This Is

The IPE is a workstation-level tool. It lives on a screen at a physical bench, test station, or assembly area. The person using it is not sitting in an office. They are at a production workstation, likely in a facility with ambient noise, other people moving around them, and physical hardware in front of them — boards being assembled, instruments attached, firmware being loaded.

The software competes for attention with the physical work happening at the bench. That means it has to earn the operator's attention every time it surfaces something. Nothing should beep, flash, or interrupt unless the work genuinely requires it.

At the same time, the software has to serve multiple people simultaneously — the person at the bench, the manager watching from across the facility, the remote expert who needs to see what's happening right now, and the AI agent that's generating a summary in the background. The IPE has to hold all of those participants in a single coherent view without collapsing into chaos.

---

## The Influences and How They Apply

### Eclipse IDE / VS Code

The foundational shell. The IPE is literally built on Eclipse Theia, the open-source framework that VS Code is derived from. This is not incidental — it is the design philosophy made explicit. Just as a developer has code, a terminal, a debugger, and a version history all accessible in one environment, an industrial operator should have their job context, workmanship guidance, firmware tools, and audit trail all accessible in one environment.

**What this brings:** Panels, split views, status bars, a professional color palette with strong contrast, monospace elements where appropriate, a sense that things are dense and information-rich without being cluttered. The feeling that this is a serious tool, not a consumer app.

**What it doesn't bring:** The full VS Code chrome — file trees, breadcrumbs, language tabs. Those are stripped away. What remains is the structural discipline.

### Discord

The social communication model. Discord made it feel natural to have a persistent list of "servers" on the left side of the screen — each one a context you belong to, each one with its own activity, each one switchable with one click. The IPE borrows this pattern and applies it to jobs.

In the IPE, each active job is like a Discord server. There's a narrow strip of circles on the far left of the screen. Each circle represents a job or a conversation context — a workspace room, a direct message, an AI agent thread. You click a circle and the entire right side of the screen reorients to that context.

**What this brings:** The sense that communication contexts are persistent and always accessible. Unread badges. A navigation model that doesn't require menus or modals. The visual language of circles, rings, and presence indicators.

**What it doesn't bring:** Discord's consumer tone, its gaming heritage, its dark-mode-only aesthetic, its casual font choices. The IPE is professional. The circles serve the same structural purpose as Discord's guild list but they live inside a tool that feels more like a workstation IDE than a chat app.

### Linear / Notion (modern work tools)

Linear's approach to task density and Notion's approach to flexible structured content both inform how job information is presented. The IPE should feel like a tool that a team of engineers would actually want to use — not like a legacy MES system with gray boxes and tiny fonts from 2008.

**What this brings:** Clean typographic hierarchy. Structured cards. Status indicators that use color intentionally (not just traffic light red/yellow/green). The sense that information has been organized for a reader, not just stored for a database.

### Industrial professional software (Fluke, NI, Keysight interfaces)

The IPE operates in the same environment as test equipment. Operators who use it also use oscilloscopes, multimeters, and data acquisition systems. Those tools have earned a certain visual language in professional technical environments: high contrast, precise data presentation, status indicators that work at a glance.

**What this brings:** Discipline around information density. The sense that numbers and status readings are real. A respect for the physical context — dark themes, high contrast — that works under bright facility lighting without washing out.

---

## The Three-Column Layout

At full width, the IPE organizes into three zones:

```
┌──────┬─────────────────────────────────────┬──────────────────────┐
│      │                                     │                      │
│ RAIL │           WORK AREA                 │    CHAT & CONTEXT    │
│      │                                     │                      │
│  ●   │  ┌─────────────────┐                │  JOB-0042            │
│  ●   │  │ JOB-0042        │                │  Testbench A01       │
│  ●   │  │ Niagara Board   │                │  ─────────────────   │
│  ●   │  │ Taylor          │                │  Taylor  13:27       │
│      │  │ Step 3 / 8      │                │  Scope drift ch2     │
│  ─── │  └─────────────────┘                │                      │
│  ◆   │                                     │  ◯ agent.summary01   │
│  ♦   │  WORKMANSHIP                        │  Summary ready ↓     │
│      │  IPC-A-610 Class 2                  │  ╔════════════════╗  │
│      │  Solder joint criteria              │  ║  View summary  ║  │
│      │                                     │  ╚════════════════╝  │
│      │  FIRMWARE                           │                      │
│  ··  │  v2.4.1 · SHA 4a3f…                │  ─────────────────   │
│  ⊕   │  Flash · Record · History           │  [ type a message ]  │
└──────┴─────────────────────────────────────┴──────────────────────┘
  48px              variable                        ~320px
```

### The Rail (48px)

The leftmost strip. Always visible, never collapses. Contains:

- **Job circles** — each active or recently active job. Two-letter monogram derived from job ID or customer. Unread message badge when new activity exists.
- **Room circles** — workspace channel for the current station. Optional additional rooms.
- **Person circles** — direct message threads with colleagues or remote experts.
- **Agent circles** — AI agents with active threads. Visually distinct: thinner ring, spark-style accent, never a solid circle.
- **Feed circle** — opens the stories and posts feed. Hidden on workstations where feeds are not permitted.
- **Presence/settings button** — bottom of rail. Operator can set `heads_down` or `unavailable` when needed.

The active circle has a bright left-edge indicator (a short vertical bar, like Discord's active server indicator) and a slightly larger size.

### The Work Area (center)

The existing IPE panels, unchanged. Three main panels share this zone:

**Job Panel (primary, left column of work area)**
- Active job card at top: work order number, part number, customer, assigned operator, job status
- Traveller sequence below: numbered steps with type icons (assemble, inspect, program, test, calibrate, ship)
- Current step is visually prominent — larger, with action buttons (Start Step, Log Evidence, Complete Step)
- Completed steps are dimmed but visible — the record is always present
- Upcoming steps are visible but neutral — the path forward is clear

**Workmanship Panel (right column, upper)**
- Surfaces when an inspect step is active
- Shows IPC-A-610 guidance for the relevant assembly class (Class 1, 2, or 3)
- Criteria presented as readable cards — condition description, accept/reject criteria, evidence action
- Operator logs: Pass, Fail, Process Indicator
- Failures open a defect record inline

**Firmware Panel (right column, lower or full right when active)**
- Surfaces when a program or test step is active
- Shows firmware version history for the current unit
- Flash form: binary upload, version field, hash auto-computed
- Flash result logging: success/failure, timestamp, operator
- AI can annotate firmware events in the audit trail

**Audit Panel (bottom)**
- Chronological event log for the current job
- Shows all job events: step transitions, inspection results, firmware loads, signatures, photos, AI actions
- Each event is a compact card with timestamp, actor identity, and event type
- Photos and artifacts are thumbnailed inline
- AI-generated content is always labeled `[AI]` with a review state indicator

### The Chat Panel (right, ~320px)

This is the new zone. It sits to the right of the work area and mirrors the Discord experience of having a chat interface that stays open alongside whatever you're doing.

The panel header shows: job or context name, participant count, presence indicators for active participants.

Messages appear in a scrollable thread. Different message types have different visual weights:
- Standard chat: light, conversational
- Status updates: slightly structured — more like a log entry
- Alerts: attention-demanding but not panic-inducing — a left border in warning amber or danger red
- AI recommendations: a distinct card with the AI agent's name, the recommendation text, and accept/reject actions at the bottom
- Handoffs: a transfer card — from whom, to whom, why

The compose area at the bottom is minimal: a text field and a send button. A small message-class selector lets experienced users tag a message as a question, recommendation, or handoff — but defaults to plain chat.

---

## Visual Sensibility

### Color

The IPE should use a dark theme as default. Production floors vary, but dark interfaces reduce eye strain and glare under fluorescent lighting. The palette should feel:

- **Background**: very dark gray (not pure black — slightly warm, ~#1a1a1a or similar)
- **Panels**: slightly lighter than background to create hierarchy without hard borders
- **Primary accent**: a strong, clear color — Clark's brand primary. Used for active states, CTAs, progress indicators.
- **Status colors**: used intentionally and sparingly
  - Green: active, complete, healthy
  - Amber: attention needed, warning, pending
  - Red: failure, alert, exception — used only when something is genuinely wrong
  - Blue: informational, AI-generated content
- **Text hierarchy**: three weights, not more — primary (bright), secondary (medium), tertiary/dimmed (for completed items, timestamps, metadata)

### Typography

- **UI chrome**: a clean sans-serif (Inter or equivalent) — labels, panel headers, buttons, metadata
- **Code and identifiers**: monospace for job IDs, serial numbers, firmware versions, hashes, JIDs
- No decorative fonts anywhere. The IPE is a professional tool.

### Iconography

- Simple, recognizable, consistent stroke weight
- Icons for: job, step types (wrench/assemble, magnifier/inspect, chip/program, waveform/test, ship), person, AI agent, alert, evidence, artifact, presence states
- Rail circles are NOT icons — they are initials/monograms or derived identity marks
- AI agents get a distinct mark — not a human silhouette; something that signals automated intelligence without feeling threatening (spark, ring, or abstract geometric)

### Spacing and Density

The IPE is information-dense but not cramped. Panels use a consistent spacing unit (8px base). Cards and list items breathe. The goal is that an experienced operator can scan the screen and get the full picture in 2–3 seconds, not that they feel like they're reading a report.

---

## The Social Layer — What It Is and What It Isn't

The social layer in the IPE is not a consumer social network. It is not Instagram, not Slack, not a general-purpose chat tool grafted onto industrial software. It is a structured, permission-aware, auditable communication surface that acknowledges that real production work is deeply social — it involves coordination, questions, handoffs, moments of uncertainty, and the quiet accumulation of shared understanding that never gets written down anywhere.

The IPE makes that communication visible and permanent. Not for surveillance — for memory.

### What operators do in the chat panel

- Ask a question mid-step: "Does this solder joint count as Class 2 acceptable or do I flag it?"
- Post a status update: "Scope trace attached. Channel 2 drift is outside the window. Escalating."
- Log a handoff: "Leaving job to Morgan. Step 4 started, not completed. Notes attached."
- Read an AI summary: "Agent summarized the last 3 test runs. Recommending re-run on unit 3."
- Accept or reject an AI recommendation inline, in the thread, where the context lives.

### What stories and feed posts are

Stories are short, ephemeral status posts — humans and AI agents publishing brief updates about what's happening at a station or across a set of jobs. They live in the feed circle. They are not operational records. They are ambient awareness signals.

Examples:
- An AI agent posts: "3 jobs completed at Testbench A01 this shift. No open issues."
- An operator posts: "Station back online after probe replacement."
- A manager posts: "Quality review on batch NIA-2026-0041 scheduled for 14:00."

Stories have a time-to-live. They are not part of the permanent job record. They are not shown on workstations where the `CLARK_FEED_ENABLED` permission is not granted.

### What AI participation looks like

AI agents are named, visible participants — not background processes. An AI message in the chat thread looks like a message from a team member, except it has a distinct indicator that it came from an agent, and every AI message that involves a judgment call has a review state attached.

The accept/reject pattern matters. When an agent makes a recommendation — "This looks like a Class 2 process indicator, not a defect" — the operator sees that as a card in the thread with two buttons. Pressing accept records the AI's recommendation as accepted and logs the outcome. Pressing reject dismisses it and optionally prompts the operator to note why. This is not optional polish. It is a core accountability mechanism.

---

## The Four Key Screens to Mockup

### Screen 1 — Active Job, Chat Open

The primary working state. An operator is mid-job with a step active in the work area and a chat thread open in the right panel. Shows:
- Rail with active job circle highlighted
- Job Panel showing current step in progress
- Workmanship Panel showing relevant IPC criteria
- Chat Panel showing a mix of status updates, one AI recommendation card, compose bar
- Status bar showing operator name, job ID, broker connected, presence `on_station`

### Screen 2 — Job Rail Navigation

The moment of switching between jobs. Shows:
- Rail with multiple job circles (one highlighted, one with unread badge)
- Tooltip or preview on hover showing job ID, customer, current step
- Context transition: the work area is in the process of updating to the newly selected job
- Chat Panel updates to show the new job's thread

### Screen 3 — AI Recommendation in Context

An AI agent has posted a recommendation in a job thread. Shows:
- The AI recommendation card in the chat panel with full context
- Agent identity clearly labeled
- Review state `pending_review`
- Accept / Reject buttons
- Below the card: what happens if you press each (accept auto-updates the inspection record; reject prompts for a note)

### Screen 4 — Feed View (where permitted)

The feed circle is selected. Shows:
- Chat panel area replaced by the feed view
- Three or four feed posts from a mix of human operators and AI agents
- Human post: avatar, name, plain text update, timestamp
- AI post: agent mark, `[AI]` label, summary text, review state badge
- No compose bar in this view — feed posts come from structured sources, not ad-hoc composition

---

## What the IPE Should Never Feel Like

- A legacy MES system: no gray rounded boxes on white backgrounds, no tables with 14 columns and 8pt font
- A consumer chat app: no emoji reactions, no GIF pickers, no casual playfulness in the chrome
- A surveillance dashboard: data density should not feel like monitoring; it should feel like a trustworthy record
- A disconnected set of tabs: the three zones should feel unified, not like three different apps pinned together
- Cluttered: if a panel has nothing to show, it should show that clearly and gracefully, not fill space with placeholder widgets

---

## One More Way to Say It

Imagine a technician named Taylor. Taylor is on Testbench A01, working through a diagnostics job on a Niagara board. The board has a known scope drift issue. Taylor is on Step 3 of 8 — a test step.

The left rail shows Taylor's three active jobs as circles. The current one has a subtle ring. The chat panel on the right shows the job thread: a status update Taylor posted an hour ago, a message from Morgan asking about the scope settings, and — just posted while Taylor was working — a summary card from `agent.summary01` that read the last three test runs and flagged the drift pattern.

Taylor reads the card. It says: "Channel 2 drift has occurred in 3 of 4 test runs. Recommend re-run after probe re-seat." There is an accept button and a reject button.

Taylor re-seats the probe, runs the test again. Attaches the trace. Presses accept on the AI card. The recommendation is logged as accepted. The inspection record updates. The audit trail has everything — the test events, the AI analysis, Taylor's acceptance, the artifact.

Morgan sees it in real time. The manager's facility view shows the job moving forward. The record is complete.

That is what the IPE is trying to be.
