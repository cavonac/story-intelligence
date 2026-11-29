# Setup Kanban

Bootstrap the foundational Kanban workflow that governs all content ingestion, story extraction, and knowledge curation activities. It will be used by both the user(s) and the agent(s).

- You run once as a setup task.

## Task

1. Create a new obsidian vault named `Kanban` in `storage.wiki_root`
    - If the setup.yaml `preferences.existing_kanban_folder` is set, use this as the root
    - If folder already exists but the preference is unset, do not target. Stop and warn user if they'd like to proceed.
2. Create a new board named `agent-board.md` in the appropriate [format](#format)
3. Create a `card-notes` folder in the Kanban vault to store card-notes.
4. Create at least the following lanes for setup pipeline:
    - Planning
    - Processing
    - Validating
    - Done
5. Create new cards for agents in the [agents catalog](../agents/agents.md) that requires a kanban board. Those that do will include a `Board Setup` heading in its agent manifest.
    - Place a new card in Planning to represent the work need for the agent
    - Card should at least include:
        - Agent name
        - Link to a card-note with the agent board setup text.
6. For each card, begin moving it through and processing it until Done. 
    - Processing cards is up to the agent to plan, move, and validate for each agent.

### Task Rules

- Kanban is separate from the story-intelligence wiki due to the volatile nature of moving cards
- Idempotent: You run once. You are not a recurring cron job. If a step's output already exists, verify it is correct and move on. 
- Do not recreate working files.
- Kanban is [formatted](#format) in markdown according to Obsidian kanban plug-in where it will be displayed to the user to view.
- Each agent is responsible for specifying their own board setup.
- If the agent doesn't use a board, it may not include a `Board Setup` header
- Defer to user's requirements and expectations. 
- Do not search, go online, post, or message outside of the context of this session

## Objective

Create a Kanban for the story-intelligence platform agents to progress towards completion. User views it with the kanban board plugin (ID: `obsidian-kanban` by mgmeyers).

The idea is to give create a processing queue for agent(s).

## Kanban Rules
- Do not maintain separate queues, status files, spreadsheets, or TSV trackers.
- Agents pull work.
- Never create infinite work loops.
- Always pull from the leftmost eligible lane.
- Respect WIP limits.
- Never exceed lane limits.

## Format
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