# Handoff: Tomo AI — Today / Groups Concept

## Overview
A visual + interaction concept for Tomo's two core screens: **Today** (everything due today/tomorrow, across all Groups) and **Groups** (user-created categories, each holding a unified checklist of tasks and saved links). Includes the add flow (free text or pasted link, auto-detected), the manual fallback form for text the parser can't handle, and Group creation. Built to explore layout, states, and micro-interactions before implementation.

## About the Design Files
The bundled file (`tomo-ai-prototype.html`) is a **design reference built in HTML/React**, running in a phone-frame mockup — it is not production code and should not be copied into the app as-is. The task is to **recreate this design natively in Kotlin/Compose (Jetpack Compose + Material 3)**, per the existing `com.nidev.tomoai` architecture (`presentation/` Compose screens + ViewModels, `domain/` pure Kotlin models/use cases, `data/` repositories) — reusing the codebase's existing Compose theme setup, navigation (Compose Navigation), and state patterns (StateFlow) rather than the JS state machine used here to drive the mockup.

## Fidelity
**High-fidelity.** Colors, type, spacing, and copy below are final for this concept and should be recreated precisely — translated into Compose `Color`, `TextStyle`, and `Dp` values (see Design Tokens). Icon shapes in the mockup are hand-drawn placeholders standing in for a real icon set — see Assets.

## Visual language
Editorial/serif system (not stock Material 3 defaults): warm near-white ground, a single warm-gold accent used as **stroke/outline, never fill** (buttons are outlined, not solid), hairline dividers instead of card shadows, Cormorant Garamond for headings over Lora for body text. Checklist rows are plain rows (no card chrome); the Group chip rail and the Group-creation dialog are the only card/pill surfaces. Both light and dark variants are specified below.

## Screens / Views

### 1. Today
- **Purpose**: glanceable view of everything with a due date/reminder, regardless of Group, restricted to just today + tomorrow (no overdue/upcoming list).
- **Layout**: single scrolling column, 20px horizontal padding. Page title "Today" (heading font, 26px). Two stacked sections, each: an uppercase label (11px, letter-spacing 0.08em, accent color) + a 1px hairline divider, then rows.
- **Row (task)**: 20×20px rounded-square checkbox (1.5px accent border; filled accent + white checkmark when done) + title (15px body) + a small pill tag showing the parent Group's name (tinted 18% of the Group's color, text in the Group's color) + optional time on the right (12px, muted). Completed rows: title gets `line-through`, whole row opacity 0.5 — stays in place, never removed.
- **Row (link)**: same checkbox, then a link icon, then a two-line block (title 14px / domain 11px muted), Group tag on the right. Wrapped in a 1px hairline border box (the one place a "row" gets a light card treatment, per spec).
- **Empty state**: centered icon + "All clear for today and tomorrow" (18px heading) + "Nothing's due yet. Type or paste something whenever it's on your mind." (13px muted) + an outlined "Add something" button opening the add dialog.

### 2. Groups
- **Purpose**: see all user-created Groups and drill into one's checklist without a full navigation stack — switching Groups should be a single tap, not enter/exit.
- **Layout**: header row — "Groups" title (26px) + ghost "New Group" button (icon + label) top-right. Below it, a **horizontally scrollable chip rail** (one chip per Group: icon + name, 20px pill radius, 1.5px border) — tapping a chip instantly swaps the panel beneath it (no accordion, no push navigation). The selected chip gets a colored border/fill/text in that Group's own color; others are neutral. Below the rail, a hairline divider, then the selected Group's panel: small header (icon, name, "x of y done" or "No items yet"), its item rows (same task/link row styles as Today, minus the Group tag since context is implicit), and a quick-add bar pinned at the panel's bottom.
- **Group chip states**: unselected — 1.5px `color-divider` border, transparent fill, default text color. Selected — 1.5px border in the Group's own accent color, 18%-tint fill of that color, text in that color.
- **Empty Group panel**: "Nothing here yet" (16px heading) + "Add a task or paste a link below to get started." (12.5px muted), quick-add bar still visible below.

### 3. Quick-add (bottom-right FAB, both tabs)
- 52×52px rounded-square (16px radius) filled-accent button, `+` icon, fixed bottom-right, sits above the bottom tab bar.
- Opens a dialog: textarea (placeholder "Type a task, or paste a link…"), a "Add to" row of Group-picker chips (same selected/unselected chip styling as the Groups rail), Cancel / Add actions. Add is disabled until text + a Group are set.
- **Parsing (mock, illustrative only — replace with the real `create_task` tool call)**: a bare URL-like string → link item (domain becomes the title). Text containing "tomorrow" → task due tomorrow. Text containing "today"/"tonight" or a time like "3:00 PM" → task due today (time captured if present). Anything else → **parse failure**, opening the fallback form below pre-filled with the raw text — never silently dropped, matching the non-negotiable in the app's own CLAUDE.md.

### 4. Parse-failure fallback (dialog)
- Title: "Let's fill in the details" + explanatory line ("I couldn't quite parse that — here's what you typed. Fill in the rest and I'll save it.").
- Fields: Title (pre-filled with the raw text, editable), Group (chip picker), Due (three chips: Today / Tomorrow / No date), Time (optional text field). Cancel / "Save Task" (disabled until title + Group are set).

### 5. New Group (dialog)
- Fields: Name (text), Icon (row of 5 selectable icon swatches, accent-bordered when selected), Color (row of 5 selectable color dots, ring highlight when selected). Cancel / Create (disabled until name is non-empty). On create, jumps straight into that (empty) Group's panel on the Groups tab.

### Bottom navigation
- Two persistent tabs, **Today** and **Groups** (checklist icon / folder icon), always visible except behind an open dialog. Active tab: accent-colored icon+label; inactive: ~55%-opacity text color.

## Interactions & Behavior
- Checkbox tap toggles `done` immediately, in place (no reorder, no removal, no confirmation).
- Group chip tap swaps the visible panel with no transition delay — this was an explicit revision from an earlier "tap into a full detail screen" pattern, specifically to avoid an enter/exit round-trip when comparing Groups.
- Opening the Groups tab for the first time auto-selects the first Group so a panel is always visible (never a blank rail with nothing below it).
- All dialogs: backdrop click target not wired in the mock (Cancel button only) — implement standard modal dismissal (backdrop tap + Cancel) in production.
- No page-level transition animations were used in the mock; keep motion minimal per the design system's restrained elevation stance (hairlines over shadows).

## State Management
Suggested shape, expressed against the existing architecture (`domain/` models, `presentation/` StateFlow):
- `Group { id, name, icon, color, items: List<ChecklistItem> }`
- `ChecklistItem` sealed: `Task { id, title, done, dueDay: Today|Tomorrow|null, dueTime: String? }` / `LinkItem { id, domain, note, done }`
- Screen state: active bottom tab, selected Group id (Groups tab), open dialog (none/newGroup/quickAdd/parseFailure), the quick-add draft text, the parse-failure draft (title/groupId/day/time).
- Derived, not stored: Today/Tomorrow lists are a filter over all Groups' items by `dueDay`; a Group's "x of y done" is a fold over its items.
- Per the app's non-negotiables: agent-parsed and manually-entered items must terminate in the same `AddTask`/`AddItem` use case, and any parse failure (including a real network/timeout failure from the Claude agent call, not just an unrecognized string) must route to this same fallback form pre-filled with the raw input.

## Design Tokens

### Color — light
- Background `#f3f2f2` · Surface `#eae9e9` · Text `#201f1d` · Accent `#b68235` · Divider `rgba(32,31,29,0.16)`
- Neutral ramp 100→900: `#f8f4f4 #eae7e7 #d7d3d3 #bab6b6 #9b9797 #7d7979 #605d5d #444141 #2d2b2b`
- Accent ramp 100→900: `#fff3e4 #ffe3bf #facb8d #e1ad66 #c28d41 #a06f24 #7d5411 #5a3b0a #3a270d`
- Shadows: sm `0 1px 2px rgba(45,43,43,.14)` · md `0 3px 10px rgba(45,43,43,.16)`

### Color — dark
- Background `#211f1c` · Surface `#2b2825` · Text `#f1ede7` · Accent `#c99552` · Divider `rgba(241,237,231,0.16)`
- Neutral ramp 100→900: `#2d2b2b #444141 #605d5d #7d7979 #9b9797 #bab6b6 #d7d3d3 #eae7e7 #f8f4f4`
- Accent ramp 100→900: `#3a270d #5a3b0a #7d5411 #a06f24 #c28d41 #e1ad66 #facb8d #ffe3bf #fff3e4`
- Shadows: sm `0 1px 2px rgba(0,0,0,.4)` · md `0 3px 10px rgba(0,0,0,.45)`

### Group accent palette (assignable per Group, independent of theme)
`#b68235` (gold, default) · `#6b7a4f` (sage) · `#b6572f` (rust) · `#4f6a7a` (slate blue) · `#7a4f6a` (plum)

### Typography
- Headings: Cormorant Garamond, weight 600 (semibold — never bold). Screen titles ~26px, panel/dialog titles ~17–20px.
- Body: Lora, 400. Row titles 14–15px, meta/domain/time text 11–12px, uppercase section labels 11px at 0.08em tracking.

### Spacing / radius
- Spacing scale (×1.15 density): 4.6 / 9.2 / 13.8 / 18.4 / 27.6 / 36.8px.
- Radius: sm 2px · md 4px · lg 7px (chips use a pill radius, 20px, as the one deliberate exception).

## Assets
- All icons in the mock are **hand-drawn placeholder line icons** (24×24, 1.8px stroke, round caps) standing in for **Lucide** (the design system's specified icon set — see `book`, `briefcase`, `graduation-cap`/grad-cap, `user`, `folder`, `link-2`, `plus`, `chevron-left/right`, `check`, `moon`). Swap in the real Lucide set (or an Android-native equivalent library already in use) rather than recreating these paths.
- No photographic or illustrative imagery is used on these two screens.

## Files
- `tomo-ai-prototype.html` — the interactive design reference (open directly in a browser; toggles for initial tab, initial theme, and seeded vs. empty demo data are exposed at the top of the file's props).
