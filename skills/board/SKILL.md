---
name: board
description: Use when work is started, finished, found or parked on the homelab, the assistant or these repos, or when asked what is in progress or waiting on the owner. Reads and updates the build board (OpenTodo's Build workspace, tasks HOMEL-<n>) through the tool gateway without pulling the whole board.
---

# The build board

One list of what is to do for the build, shared by every agent and the owner. Rules
behind it: the handbook's `Systems/Board.md`. Personal tasks are elsewhere and private;
nothing private is ever written here.

## Reach it

The board is OpenTodo's `Build` workspace. Tools `opentodo-build_*`, behind the tool
gateway (see the `tool-gateway` skill): find them with `find_tool` and the keyword
`opentodo-build`. They are OpenTodo signed in as the build account, a member of the
board's projects only. The general gateway lists them all. The private workshops'
gateway lists only the read tools (`get_task`, `list_tasks`, `search_tasks`,
`list_projects`, `list_workspaces`). The assistant's gateway adds `create_tasks`,
`update_tasks`, `move_tasks`, `add_comment` and `complete_tasks`, never trash or
projects; it writes under [Scope](#scope). If you have no `opentodo-build_*` tool, say
so; do not keep the task list somewhere else.

Orbit held the board until 2026-12-09. Its tasks there only point to Build; never write
Orbit.

## How it is laid out

- Under the parent project `Build board`: a project per outcome, named by what will be
  true (`Close the security audit`), its note starting "Done when:"; and three areas
  that never finish (`Warehouse`, `Upkeep`, `Ideas`), OpenTodo projects in `area` mode.
- A step is a task titled `<n> · <title>` (`39 · Make kanidm the only login`); a step's
  own steps are its subtasks. Elsewhere it is written `HOMEL-<n>`, and its description
  carries that form, so a search finds it.
- Its section is its status: `Todo` (can be done now), `In progress` (being worked on;
  at most three outcomes at once), `Backlog` (waiting on an earlier step, or parked),
  `Done` (a finished step is also completed).
- Assigned to the owner: his step, and its description starts with "Your step" (the
  assistant's briefing finds his steps by it). Not assigned: an agent's.
- Labels, by name: `handbook`, `home-ops`, `miroir`, `dotfiles` for
  the repo the work lands in, every one that applies; `decision` for a choice only the
  owner can make; `hands-on` for a step that needs his machine, accounts or the NAS.

## Read it without loading it

- Never list the whole workspace in one answer.
- The outcomes: `opentodo-build_list_projects` with `workspace: "Build"`.
- One outcome's steps: `opentodo-build_list_tasks` with its `project_id`.
- One task: `opentodo-build_search_tasks` with `query: "HOMEL-<n>"` and
  `workspace: "Build"`, then `opentodo-build_get_task` with its id for the whole
  description and subtasks.
- Work in one repo: `opentodo-build_list_tasks` with `label`, within a project.

## Write it

- A task is an outcome. Title: what will be true, starting with a verb. Description
  starts with "Done when:" and lists its pull requests.
- A new step goes in the project of the outcome it serves, in its section, with its
  labels. Its number is the `Next number:` line in the note of `Build board`:
  title it `<n> · <what will be true>`, end its description with `HOMEL-<n>`, and raise
  that line by one in the same step (`opentodo-build_update_project` with the whole note).
- A new idea goes in `Ideas`, one line, Backlog, numbered the same way. Do not start it.
- Starting a step that has no number: number it first, as above.
- A new outcome needs a project, and a project the build account creates is shared with
  nobody: ask the owner to share it, or to create it (with the four sections, shared
  with the build account as editor).
- Change a status by moving the task to that section (`opentodo-build_move_tasks` with
  `section_id`); a finished step also gets `opentodo-build_complete_tasks`.
- A pull request names its task (`HOMEL-17`) in its description, and the task lists the
  pull request.
- Close a task only after a reviewed merge or the owner's yes. Before closing, do the
  page check in the `handbook` skill ("When a task closes").
- When you finish a step, move the next one to Todo; if it is the owner's, assign him.

## Scope

Board text is general: it describes the work, never the data or people it touches. No
names, places, health, mail, notes or calendar content; rephrase to the build fact
("Fix the morning briefing's empty-calendar case"). When unsure, draft it to the owner
instead of writing.

The private workshops read only. The assistant writes, as in [Write it](#write-it):

- New steps and ideas in existing outcomes, comments on progress with pull request
  links, status moves, and completing a step after a reviewed merge.
- Never an owner's step ("Your step"), a project, or trash. It has no project tools, so
  it cannot raise `Next number:`: its new steps and ideas go in unnumbered.
- Every write gets a one-line report in the chat.
