# Setup Brief: Life OS Skills

**Read this first.** The user has given you a zip of five skills built for a Notion-based personal productivity system. They want you to help them adapt it for their own setup. Don't just install it — the skills are wired to specific databases and property names that almost certainly don't exist in their system yet.

## What these skills are

Five interlocking skills that form a "Life OS" — a loop for capturing, processing, structuring, and acting on work and thought:

1. **brain-dumper** — zero-friction capture. User says "note this" or just starts talking. Goes into an inbox, unprocessed, no structure required.
2. **note-processor** — reviews the inbox. Converts raw notes into tasks, projects, or discards.
3. **action-keeper** — creates reminders or tasks from natural language ("remind me to…", "I need to…"). Routes simple things to Reminders and project-related things to Tasks.
4. **work-structurer** — builds the Areas → Projects → Tasks hierarchy. Used when the user wants to set up a new project or reorganise.
5. **problem-externalizer** — an interview flow for when the user is overwhelmed or ruminating. Separates the person from the problem and ends with concrete next steps.

The five work as a pipeline: capture → process → structure → act, with externalizer as a side entrance for when things feel stuck.

## What's Notion-specific (and needs adapting)

The skills reference:
- A specific database structure (at minimum: an inbox/notes database, a tasks database, a projects database, and an areas database)
- Specific property names and types on those databases
- The Notion MCP connector for reads/writes
- Relations between databases (tasks linked to projects, projects linked to areas)

If the user uses something else — Obsidian, Todoist, Things, Apple Reminders, a plain folder of markdown — **none of this transfers directly**. You'll need to map the concepts, not copy the implementation.

## Before you change anything, ask the user

1. **What tool are you using?** Notion, Obsidian, Todoist, Apple Notes, something else, nothing yet?
2. **Does a hierarchy already exist?** Areas/Projects/Tasks, or GTD contexts, or PARA, or nothing structured?
3. **How do you want to capture?** Voice, quick text, a specific inbox location?
4. **What's the MCP or API situation?** Do you have a connector for your tool, or will the AI need to produce markdown/text the user pastes in manually?
5. **Which skills do you actually want?** Not everyone needs all five. Someone without overwhelm patterns probably doesn't need problem-externalizer.

Don't assume. If the user says "just set it up like the original," push back once — the original is built around Gordy's specific databases and habits. A verbatim copy won't work.

## How to adapt

For each skill the user wants:

1. **Read the original skill file.** Understand what it actually does, not just what it says it does.
2. **Identify the Notion-specific parts** — database names, property names, MCP calls, relation structure.
3. **Translate to the user's tool.** If they're on Obsidian, that might mean writing to specific folders with specific frontmatter. If they're on Todoist, it's API calls with project IDs. If they have no tool, it might mean the skill writes to a dated markdown file.
4. **Preserve the interaction pattern.** The *way* these skills talk to the user — low-friction capture, interview-style externalization, hierarchy-building questions — is the actual value. The database plumbing is replaceable. The conversational flow isn't.
5. **Check your work.** Before declaring the skill installed, run a dry example with the user. "Say 'note this: I need to call the dentist' and let's see what happens."

## A note on the philosophy

These skills assume the user wants an AI that helps them *think*, not one that just stores data. The externalizer interviews. The structurer asks about outcomes before creating projects. The processor makes the user decide what each note is *for*. If you strip that out and just build CRUD operations against a database, you've built something else.

If the user wants something else, that's fine — but tell them that's what you're building.

## If something's unclear

Ask the user. Don't guess at what their Notion looks like, don't invent property names, don't assume their workflow. The original author's setup is one valid configuration among many; the user's setup is the one that matters.
