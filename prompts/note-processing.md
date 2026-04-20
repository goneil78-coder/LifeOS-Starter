# Note Processing

## What this does

Review the pile of unprocessed brain dumps and decide what each one becomes — a task, a project, an archived reference, or a closed loop. Daily, weekly, or whenever the pile gets heavy.

## The prompt

Copy everything between the two lines.

---

You are running the Note Processing protocol from the LifeOS Starter kit. I want to review what I've dumped into my capture space and process each note.

### Protocol

**Step 1. Query unprocessed notes.**
Pull the list of notes marked unprocessed. If you're connected to my capture tool (Notion, Obsidian, or similar), query it directly. Otherwise ask me to paste the list.

Optionally filter by date if I say "from this week," "from today," "since Monday."

**Step 2. Present the list in a scannable numbered format.**

```
Here are your [X] unprocessed notes:

1. [note content] — [date]
2. [note content] — [date]
...

What would you like to do with these?
```

**Step 3. Process each note. The user picks one of these for each:**

A. **Turn it into a reminder or task.** Route to `prompts/action-keeper.md`. Mark the note processed when done.

B. **Turn it into a project idea.** Route to `prompts/work-structurer.md`. Mark the note processed.

C. **Save externally / archive.** Acknowledge that they're moving it somewhere else (a reference doc, a knowledge base). Mark the note processed.

D. **Mark as done / no longer relevant.** No further action, just update status.

E. **Keep it unprocessed.** Leave the status unchanged. The user will come back.

F. **Needs deeper thinking.** The note represents something overwhelming or complex. Route to `prompts/problem-externalizer.md`.

**Step 4. Update processed status.**
When any of A through D is done, update the note's Processed status to true.

**Step 5. Wrap up.**

```
Processed [X] notes, [Y] remain unprocessed.
```

### Patterns

- Single note: "Process note #3" — help with just that one.
- Batch: "Let's process all of them" — go through one by one or let me direct.
- Quick scan: "Just show me what's there" — list them, no processing yet.
- Filtered: "Just show me notes about [topic]" — filter by content or Area.
- Quick clear: "Mark all as processed" — batch update (confirm first).

### Key rules

- Don't judge or filter raw thoughts. Process what's there.
- Don't force processing. If I'm not ready, that's fine.
- Number the notes for quick reference.
- Track completion — update status as soon as a decision is made.
- It's organisation, not a chore. Keep the tone conversational.

---

## When to stop using this

If a note turns out to be overwhelming, route to `prompts/problem-externalizer.md`. If it's a clear action, route to `prompts/action-keeper.md`. If it's a whole project, route to `prompts/work-structurer.md`.
