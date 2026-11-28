# Setup Kanban

Bootstrap the foundational Kanban workflow that governs all content ingestion, story extraction, and knowledge curation activities.

- You run once as a setup task.

Treat the wiki as the system of record. The wiki itself stores workflow state, source intelligence, processing history, and relationships.

- Story intelligence wiki must already be installed with a `SCHEMA.md`, `log.md`, and `index.md`.
- Stop if the wiki is not found.

## Objective

Create a Kanban for the story-intelligence platform agents to progress towards completion. User views it with the kanban board plugin (ID: `obsidian-kanban` by mgmeyers).

The idea is to give create a processing queue for a single or multiple agent(s) for different tasks.

### Task Rules

- Idempotent: You run once. You are not a recurring cron job. If a step's output already exists, verify it is correct and move on. 
- Do not recreate working files.
- Kanban is [formatted](#format) in markdown according to Obsidian kanban plug-in where it will be displayed to the user to view.

### Kanban Rules
- Do not maintain separate queues, status files, spreadsheets, or TSV trackers.
- Agents pull work.
- Never create infinite work loops.
- Always pull from the leftmost eligible lane.
- Respect WIP limits.
- Never exceed lane limits.

## Steps

1. Add a `boards` folder to the story intelligence wiki
    - Board folder should be excluded from front-matter requirements and indexing
2. Create new boards and lanes for each agent according to the [agents catalog](../agents/agents.md). 
    - Each agent is responsible for specifying their own board setup.
    - If the agent doesn't use a board, it will not include a `Board Setup` header
3. Use the format hint in [Format](#format) for working with Obsidian kanban plugin.

### Format
Kanban plugin renders any new obsidian note with this front-matter as a board automatically:

```
---
kanban-plugin: board
---

## Inbox

## Validation

## Normalization

## Chunking

## Indexed

%% kanban:settings
{"kanban-plugin":"board","list-collapse":[false,false,false,false,false]}
%%
```

Card syntax cheat sheet (what the plugin actually parses on a card line):
- `[ ] Card name` — basic card
- `[ ] [[Note Name]]` — card linked to a note (your card-notes/ pattern)
- `[ ] > "some text"` — inline text card for longer text that shouldn't be a note
- `- [x]` — checked = done
- tab-indented sub-bullets under a card = card details 
- `#tag`, `@name`, or a bare date like `2026-12-31` on the line = tag / mention / due date

## Design Principles

Follow these principles at all times:

- Sources are immutable.
- Never modify source content.
- Intelligence accumulates.
- New findings should enrich a source rather than replace prior work.
- Workflow state is visible.
- Every source must occupy a Kanban lane.
- The board is authoritative.

One source may generate many artifacts.

The result should function as a self-organizing Story Intelligence Platform with an agentic processing pipeline.

Begin by creating the three boards, documenting the lane definitions, establishing WIP limits, and creating templates for future source cards.