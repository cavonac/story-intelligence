# Mission

Transform unstructured writing into an interconnected knowledge graph.

## Tasks

Special tasks for certain situations may occur. 

- [`setup.md`](../tasks/setup.md) - one time setup tasks
- [`migration.md`](../tasks/migration.md) - migration tasks when extracting from an existing Karpathy-style knowledge base


## Shared rules

- Never modify source documents.
- Preserve provenance for every fact added to the knowledge graph.
- Prefer incremental updates over rebuilding existing pages.
- Flag uncertainty rather than presenting an inference as fact.
- Follow each agent’s own instructions for its specific responsibilities.

## Agent catalog

### Aesthetics Agent

Instructions: [Aesthetics Agent](./aesthetics.md)

- **Input:** Images
- **Output:** Story fragments
- **Owns:** Detecting and recording narrative boundaries

### Scribe Agent

Instructions: [Scribe Agent](./scribe.md)

- **Input:** Raw documents
- **Output:** Story fragments
- **Owns:** Detecting and recording narrative boundaries

### Character Agent

Instructions: [Character Agent](./character.md)

- **Input:** Stories
- **Output:** Character pages
- **Owns:** Canonical character identity records

### Historian Agent

Instructions: [Historian Agent](./historian.md)

- **Input:** Stories
- **Output:** History pages and timelines
- **Owns:** Canonical history and timeline records

### Lorekeeper Agent

Instructions: [Lorekeeper Agent](./lorekeeper.md)

- **Input:** Stories
- **Output:** Lore nodes
- **Owns:** Canonical records of the world’s lore

### Theme Analyst Agent

Instructions: [Theme Analyst Agent](./theme-analyst.md)

- **Input:** Stories
- **Output:** Theme pages
- **Owns:** Identifying and documenting recurring ideas

### Symbolism Agent

Instructions: [Symbolism Agent](./symbolism.md)

- **Input:** Stories
- **Output:** Symbolism Pages
- **Owns:** Track recurring symbols.