I want to build a simple todo app with Vite and Vue 3, using plain JavaScript.
For the first version I only want to add a todo, mark it done, delete it, filter by all, active and completed, and show how many items are left.
No saving yet and no login.
Help me plan it. Suggest the components, where the state should live, and the order to build it in. Keep it short.

---

Turn that into a short brief I can give to a coding agent.

---

What's in this project so far?

---

Build the first version of this app from this brief.

# Todo App (Vite + Vue 3, plain JavaScript)

## Goal

Build a minimal todo app. No persistence, no login, no TypeScript, no extra dependencies.

## Features (v1 only)

- Add a todo (ignore empty/whitespace-only input, trim)
- Mark a todo done / undone
- Delete a todo
- Filter list: All / Active / Completed
- Show count of items left ("N items left" = todos not done)

## Non-goals

No saving (state resets on reload), no backend, no accounts, no editing, no clear-completed, no routing.

## Structure

App.vue
├── TodoForm.vue input + Add button → emits `add`
├── TodoItem.vue checkbox + text + delete button → emits `toggle`, `remove`
└── TodoFilters.vue All / Active / Completed buttons → emits `update:filter`
Render the list with v-for keyed by `todo.id`. Count shown in App.vue.

## State (single source of truth in App.vue, props down / events up)

- todos: ref([]) — each todo `{ id, text, done }`; id via `crypto.randomUUID()`
- filter: ref('all') — 'all' | 'active' | 'completed'
- filteredTodos: computed from todos + filter
- itemsLeft: computed — todos not done count
  Children never mutate todos. No Pinia.

## Setup

npm create vite@latest todo-app -- --template vue
cd todo-app && npm install
Remove starter content. Verify with npm run dev.

## Build order

1. App shell + hardcoded todos rendered via TodoItem
2. TodoForm → add
3. TodoItem → toggle + delete
4. TodoFilters + filteredTodos
5. itemsLeft count

## Done when

npm run dev runs cleanly; all five features work; `npm run build` passes.

---

Commit this to main as the first version.

---

Walk me through what happens when I tick a todo, from the checkbox to the count in the footer. Give me the file and line for each step.

---

Why does the form only use defineEmits, when the other components use defineEmits and defineProps?

Why does the footer use defineModel for the filter, when the other components send events up instead?

---

@src/components/TodoFooter.vue#18-29 Add a "Clear completed" button after these filter buttons, styled like them.
Clicking it removes every completed todo. Only show it when at least one todo is completed.
Don't change anything else about the footer.
Done means: there's a test for it in App.spec.js, and the tests and lint pass.

---

If this project needed a date library, would you just add one?

---

AGENTS.md

# Todo app

## Commands

- Tests: 'npm run test: unit -- --run'
- Lint: 'npm run lint'. It fixes what it can, so check the diff after running it.

## How this project works

- All todo state lives iniApp.vue'. Components get props and emit events. Don't add a store.
- Plain CSS in scoped style blocks. No CSS frameworks or UI libraries.
- Ask before adding any dependency.

## Before you say you're done

- New behaviour has a test in 'src/**tests**/'
- Run the tests and the lint, and show me the output.

---

Let me mark todos as high priority.

---

Plan mode on.

Let's plan this feature: mark todos as high priority.

High priority todos go to the top of the list. You can set it when you add a todo, and toggle it on any todo with a flag button. No new filter.

---

Esc to cancel the plan.

Give the flag buttons a tooltip that says Mark as high priority, then carry on with the plan.

---

Open the app in Chrome. Add three todos, flag the second one, and check it moves to the top and stays flagged when you switch between the filters. Tell me what you see.

---

- Running Agents in parallel

claude --cloud "Save todos to a SQLite database so they're still there after a page refresh. Add a small Node API for the app to talk to, and make npm run dev start both the API and the Vite dev server. Keep every current feature working, including priority flags, and keep the database file out of git. You can add the dependencies you need for the server and the database. List them in your summary and say why. Add tests for the API, and run the tests and the lint before you finish. When you're done, push your branch and open a pull request."

claude -w restyle

Restyle the todo app with a dark, modern look that works well on a phone first. Don't change how anything works, only how it looks, and don't add any dependencies. High priority todos should still stand out. Install the dependencies in this worktree first. When you're done, run the tests and the lint. Then commit, push the branch and open a pull request.

---

claude --teleport <session_id>

/code-review high 2 --comment

---

The app and the database both keep a copy of the todo list. Where could they get out of step, and how would someone using the app notice?

---

/permissions
/sandbox
settings.json

Run the tests and tell me how many pass.

| Feature            | Claude Code                              | Codex                                                                                   | Cursor                                                                  | GitHub Copilot in VS Code                               |
| ------------------ | ---------------------------------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------- |
| Rules for commands | `permissions` in `.claude/settings.json` | Rules files in `~/.codex/rules/`, or a trusted project's `.codex/rules/` (experimental) | An allowlist in `.cursor/permissions.json` (no deny list in the editor) | `chat.tools.terminal.autoApprove` in VS Code's settings |
| Sandbox            | `/sandbox`, off by default               | On by default, writing only to the workspace                                            | Used by its Auto-review mode, configured in `sandbox.json`              | `chat.agent.sandbox.enabled`, off by default            |

---

SKILL

| Claude Code       | Codex             | Cursor                                                      | GitHub Copilot in VS Code                                   |
| ----------------- | ----------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `.claude/skills/` | `.agents/skills/` | `.agents/skills/`, `.cursor/skills/`, and `.claude/skills/` | `.github/skills/`, `.agents/skills/`, and `.claude/skills/` |

---

Subagent

Use a subagent to find every place the app reads or changes a todo's priority, in the front end and the API, and give me a list with file and line.

agents/checker.md

```
---
name: checker
description: Runs the tests and the lint and reports only what failed. Use after changing code, before saying the work is done.
tools: Bash, Read, Grep, Glob
model: haiku
---

Run the tests with `npm run test:unit -- --run`, then the lint without fixing anything, with `npx oxlint. && npx eslint .`.
If everything passes, reply with one line saying how many tests passed and that the lint is clean.
If anything fails, list each failure with its file, line and the error, and nothing else. Don't fix anything.
```

| Claude Code           | Codex                  | Cursor                                            | GitHub Copilot in VS Code                                   |
| --------------------- | ---------------------- | ------------------------------------------------- | ----------------------------------------------------------- |
| `.claude/agents/*.md` | `.codex/agents/*.toml` | `.cursor/agents/`, and it reads `.claude/agents/` | `.github/agents/*.agent.md`, and it reads `.claude/agents/` |

---

claude mcp add --transport http context7 https://mcp.context7.com/mcp

---

```
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq -e .stop_hook_active > /dev/null && exit 0; npm run test:unit -- --run >&2 || { echo 'The tests are failing. Tell me which test and why, and ask before you change anything.' >&2; exit 2; }"
          }
        ]
      }
    ]
  }
```

| Feature     | Claude Code                      | Codex                                      | Cursor                                                     | GitHub Copilot in VS Code                                                |
| ----------- | -------------------------------- | ------------------------------------------ | ---------------------------------------------------------- | ------------------------------------------------------------------------ |
| Skills      | `.claude/skills/`                | `.agents/skills/`                          | `.agents/skills/`, `.cursor/skills/`, `.claude/skills/`    | `.github/skills/`, `.agents/skills/`, `.claude/skills/`                  |
| Subagents   | `.claude/agents/`                | `.codex/agents/`                           | `.cursor/agents/`, `.claude/agents/`                       | `.github/agents/`, `.claude/agents/`                                     |
| MCP servers | `claude mcp add`, `.mcp.json`    | `codex mcp add`                            | `.cursor/mcp.json`                                         | `MCP: Add Server`, `.vscode/mcp.json`                                    |
| Hooks       | Hooks in `.claude/settings.json` | `.codex/hooks.json`, trusted with `/hooks` | `.cursor/hooks.json`, and it also runs Claude Code's hooks | `.github/hooks/` (in preview), and it also reads `.claude/settings.json` |
| Plugins     | `/plugin`                        | `/plugins`                                 | Cursor Plugins                                             | Agent plugins                                                            |
