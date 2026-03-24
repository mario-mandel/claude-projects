# Claude + GitHub: A Living Tutorial

This document is both the guide and the artifact. As we work through each concept together, this file gets updated to reflect what we've learned.

---

## Progress

- [x] 0. Setup — confirmed GitHub connection works (`hello.md`)
- [x] 1. How Claude reads a codebase
- [ ] 2. Creating and editing files
- [ ] 3. Git branching and commits
- [ ] 4. Pull requests via GitHub MCP
- [ ] 5. `CLAUDE.md` — giving Claude persistent instructions
- [ ] 6. Hooks — automating Claude's behavior
- [ ] 7. Agentic workflows — breaking big tasks into steps

---

## Chapter 1: How Claude Reads a Codebase

### The core idea

When you ask Claude to help with code, it doesn't have the whole codebase loaded in its head. It uses tools to **search and read files on demand** — much like a developer who just joined a project would.

The main tools Claude uses to navigate:

| Tool | What it does |
|------|-------------|
| `Glob` | Find files by pattern (e.g. `**/*.md`, `src/**/*.ts`) |
| `Grep` | Search file *contents* for a pattern (e.g. find all uses of a function) |
| `Read` | Read the contents of a specific file |

### Why this matters

Because Claude reads files on demand, **the structure and naming of your project matters**. A well-organized repo with clear file names is easier for Claude to navigate than a flat folder of cryptically named files.

### Try it yourself

Ask Claude something like:
> "What files are in this repo?"
> "Find everywhere the word 'hello' appears in this project."
> "Read the hello.md file and summarize it."

Watch which tools Claude uses in response. That's chapter 1 in action.

---

## Chapter 2: Creating and Editing Files

### The core idea

Claude has two tools for putting content into files:

| Tool | When to use it |
|------|---------------|
| `Write` | Creating a new file, or completely replacing an existing one |
| `Edit` | Making a targeted change to part of an existing file |

`Edit` is preferred for modifications because it only sends the diff — Claude finds the exact text to replace and swaps it out. This is safer and more reviewable than rewriting an entire file.

### What good file hygiene looks like

- Claude should always `Read` a file before editing it — never edit blind
- Small, focused edits are better than large rewrites
- New files should only be created when truly necessary

### The git side of things

Every meaningful file change should be:
1. **Staged** — `git add <file>`
2. **Committed** — with a clear message describing *why*, not just *what*
3. **Pushed** — to the remote branch

You've already seen this in action. The commit message for this very update will follow that pattern.

### Try it yourself

Ask Claude to:
> "Add a line to hello.md that says today's date."
> "Create a new file called notes.md with some placeholder content."

Watch whether Claude uses `Write` or `Edit`, and why.

---

---

## Chapter 3: Git Branching and Commits

*Coming soon.*

---

## Chapter 4: Pull Requests via GitHub MCP

*Coming soon.*

---

## Chapter 5: CLAUDE.md — Persistent Instructions

*Coming soon.*

---

## Chapter 6: Hooks — Automating Claude's Behavior

*Coming soon.*

---

## Chapter 7: Agentic Workflows

*Coming soon.*
