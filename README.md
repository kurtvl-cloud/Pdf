# Personal agents

A small set of custom Claude Code subagents tailored for personal, day-to-day
use. Each lives in `.claude/agents/` and can be invoked automatically (Claude
picks the right one for the task) or explicitly by name.

| Agent | What it's for | Connectors used |
|-------|---------------|-----------------|
| **financial-advisor** | Household financial reporting, budgeting, and guidance | Gmail, Google Drive |
| **research-assistant** | Sourced deep-dives combining the web and your own files | Web, Google Drive, Dropbox, Box |
| **file-organizer** | Find, rename, and tidy files across cloud storage | Google Drive, Dropbox, Box |
| **music-curator** | Build Spotify playlists that actually flow | Spotify |

## Using them

- **Automatic:** just describe the task ("build me a budget from last quarter",
  "clean up my project folder", "make a focus playlist") and Claude will route
  it to the matching agent.
- **Explicit:** ask for one by name, e.g. *"use the research-assistant to look
  into X."*

## Design principles baked into these agents

- **Read-only by default** — the financial agent reads email to understand
  your spending but never sends/deletes mail or moves money; the file agent
  never deletes/overwrites files without an explicit, specific ask.
- **Show your sources** — the research agent cites everything and never invents
  a figure or citation.
- **Plan then confirm** — the file organizer proposes changes and gets approval
  before any batch move/rename/delete.

## Adding or tweaking an agent

Edit the Markdown file in `.claude/agents/`. Each has YAML frontmatter
(`name`, `description`) followed by the agent's system prompt. The
`description` is what Claude reads to decide when to use the agent, so keep it
specific about the triggers.
