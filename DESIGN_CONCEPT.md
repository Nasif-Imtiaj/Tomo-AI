# Tomo AI — Design Concept Brief

## What it is

Tomo is a personal assistant app for capturing anything on your mind in plain language — tasks with a deadline, or things you just want to keep track of (a job posting, a PhD program page, a note to yourself) — and organizing it two ways at once: by *when* it's due, and by *what it's about*.

## Core interaction

The primary input is free text or a pasted link. Type "remind me to call the dentist next Tuesday afternoon" and it becomes a scheduled task. Paste a URL and it becomes a saved reference item you can attach a note to and check off later. Both live side by side in the same lists — there's no separate "notes app" vs "todo app" split.

## Navigation

Two tabs, always visible: **Today** and **Groups**. A single persistent add action (floating button or similar) is available from both.

## Today tab

Shows everything with a due date or reminder attached, regardless of which Group it belongs to, split into two sections:

- **Today** — things due today, in time order
- **Tomorrow** — things due tomorrow

Each row: a checkbox, the title, and the time (if one was set). Checking a row marks it done — it stays visible with a strikethrough rather than disappearing immediately, so you can see what you got through today. No overdue/upcoming clutter here — this tab is deliberately just "today and tomorrow," kept short and glanceable.

## Groups tab

A list of user-created Groups — categories the person defines themselves. Examples: Study, Jobs, PhDs, Personal. Not a fixed set — creating a new Group is a first-class action here (name + an icon/color).

Each Group row shows: an icon, the Group name, and a completion count ("4 of 9 done"). Tapping a Group opens its detail view.

## Group detail view

A single unified checklist for that Group. Each item is one of two kinds, displayed in the same list:

- **Task item** — a title, optionally a due date/time (if set, it also surfaces in the Today tab). Checkbox to mark done.
- **Link item** — created by pasting a URL. Displays as a small card: a link icon, the domain/page title, and an optional note/message typed alongside it (e.g., "Deadline mentioned: Dec 1"). Checkbox to mark reviewed/done, same as a task.

At the bottom of the Group detail view: a single quick-add bar. Type a task, or paste a link — the app detects which one it is and adds it to that Group's list immediately, no separate "add task" vs "add link" flow.

## States to design

- **Empty Today** — nothing due today or tomorrow; inviting, not apologetic.
- **Empty Group** — a newly created Group with nothing in it yet; quick-add bar is the obvious next action.
- **Parse failure** — free text that couldn't be turned into a structured task falls back to a manual-entry form, pre-filled with what was typed. Never silently dropped.
- **Completed items** — stay in place, visually muted (strikethrough / reduced opacity), not hidden — both in Today and inside a Group.

## Visual direction

Material 3, clean and minimal — no dense chrome, generous whitespace, checklist-first (rows, not cards, for individual items — the Group cards themselves are the one place cards make sense). Light and dark mode both need to work. Each Group can optionally carry its own accent color/icon so Groups are visually distinguishable from a glance in the Groups list, but individual task/link rows stay neutral so the checklist itself doesn't feel busy.

## Explicitly not in scope for this concept

Recurrence details, priority levels, and category tagging beyond Groups themselves — those are data-model concerns already decided elsewhere, not part of this visual concept.
