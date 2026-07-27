# Tomo AI — Project Instructions

Local-first Android task agent (Kotlin/Compose). Full plan: `ROADMAP.md` (technology rationale, milestones, best practices) and `local-task-agent-plan.md` (original product plan). Read `ROADMAP.md` before making any architecture or dependency decision not already covered here — this file is the fast-reference summary, that one is the source of truth.

## Identity

- Package / namespace: `com.nidev.tomoai`
- minSdk 24, targetSdk 36, compileSdk 37 (Android 17 "Cinnamon Bun" — highest available SDK; re-verify still current before Week 1 build work starts)
- Single Gradle module (`:app`) — don't split into multi-module until build times demand it

## Tech stack quick reference

| Layer | Choice |
|---|---|
| UI | Jetpack Compose + Material 3 |
| Language | Kotlin 2.3.x, Compose Compiler Gradle plugin |
| DI | Hilt (2.59+, AGP 9-compatible) |
| Data store / sync | Cloud Firestore (`firebase-firestore-ktx`) — replaces Room, see ROADMAP.md cross-device sync addendum |
| Auth | Firebase Auth, Google Sign-In primary |
| Async | Coroutines + Flow |
| Exact reminders | AlarmManager (`setExactAndAllowWhileIdle`), gated on `canScheduleExactAlarms()` |
| Reboot rescheduling / non-critical work | WorkManager |
| LLM calls | Anthropic Claude Messages API, forced tool use (`create_task` tool) |
| HTTP | Retrofit + OkHttp |
| JSON | kotlinx.serialization |
| Navigation | Compose Navigation |
| Date/time | kotlinx-datetime in `domain/`, `java.time` (desugared) at the Android boundary |
| Recurrence | `org.dmfs:lib-recur`, RRULE strings on disk |
| Logging | Timber (no-op tree in release) |
| Lint | ktlint + detekt, run in CI on every push |

## Architecture rules (enforce these, don't just aspire to them)

```
com.nidev.tomoai/
├── presentation/   today/, groups/, components/ — Compose screens, ViewModels, StateFlow UI state
├── domain/         Pure Kotlin — Group, ChecklistItem (sealed: Task/LinkItem), use cases, repository interfaces
├── data/           firestore/, repository/, alarm/, agent/ — Firestore, AlarmScheduler/BootCompletedReceiver, AgentClient, Auth
└── di/             Hilt modules
```

- **`domain/` never imports `android.*`.** If a use case needs `Context` or any Android import, the abstraction has leaked — push it behind a `repository` interface implemented in `data/`. This is what keeps use cases unit-testable on the plain JVM.
- Manual entry and agent-parsed entry both terminate in the same `AddTask` use case. Don't build two code paths that write tasks differently.
- Every screen defines empty, loading, and error states explicitly — no bare happy-path-only composables.

## Non-negotiables

1. **Never trust LLM output blindly.** Validate every field from the `create_task` tool response (date parses and is in a sane range, recurrence/priority are valid enum values, title is non-empty and bounded) before it touches Firestore. Validation failure is a normal path with a test, not a crash.
2. **Offline-first is a hard boundary — redefined for Firestore.** Reading, adding, editing, completing, and notifying must never wait on a network call, even though Firestore syncs in the background when available. The guarantee is "always usable with no network," not "zero network calls ever." If a change would block the UI on network, stop and flag it rather than implementing it.
3. **Exact alarms are permissioned and can be denied or revoked.** Always check `canScheduleExactAlarms()` before scheduling; degrade to a WorkManager-based inexact reminder with a visible in-app notice rather than silently dropping it.
4. **Never block main thread.** Firestore calls, AlarmManager scheduling, and the API call are all off `Main` via coroutines — no exceptions for "small" work.
5. **Secrets never ship unprotected.** API key comes from `local.properties` → `BuildConfig`, is never logged (not even at `DEBUG`/`BASIC` interceptor level in release builds), and is never committed.
6. **On agent parse failure (network, timeout, malformed response, validation failure), fall back to the manual entry form pre-filled with the raw text.** Never fail silently, never crash.

## Working conventions

- Conventional commits: `feat:`, `fix:`, `test:`, `chore:`, `refactor:`. One logical change per commit.
- Every use case in `domain/usecase/` gets a unit test before it's considered done.
- Run before considering any change complete: `./gradlew ktlintCheck detekt testDebugUnitTest`.
- CI (GitHub Actions) must be green before merging to `main`.
- Don't start v2 features (NL queries, voice input, widget) until the Week 5 gate in `ROADMAP.md` §5 is met: full test suite green, every screen has defined empty/loading/error states.

## Collaboration workflow (author-reviewed, branch-per-task)

These rules govern how every task gets worked on, not just how the code is written. They apply starting now, to every issue in the tracker.

- **Ask before every commit and push — no exceptions.** Editing files, staging, and diffing locally is fine without asking. Running `git commit` or `git push` is not automatic, ever, even for docs-only or trivial changes — always confirm with Nasif first and wait for an explicit go-ahead.
- **Branch per task.** Every issue gets its own branch off `main`: `task/<issue-number>-<short-slug>` (e.g. `task/1-bump-sdk-37`). Never commit directly to `main`.
- **Decompose before starting.** If an issue is big enough that reviewing the diff in one pass would be a slog, split it into smaller sub-issues first — each sub-issue gets its own branch and its own PR. A PR should be small enough to actually review, not a dump of a whole milestone.
- **Every issue needs a problem statement and an intended solution, written before code is written.** Not after the fact as documentation — the approach gets written down first, so the author can weigh in on the plan before implementation time is spent on it. Use the issue template (`.github/ISSUE_TEMPLATE/task.md`).
- **Every PR targets `main`**, describes what changed and why, links its issue (`Closes #N`), and uses the PR template (`.github/PULL_REQUEST_TEMPLATE.md`).
- **Nothing merges without the author's explicit sign-off.** Claude opens PRs but never merges them. Merging is Nasif's call, always — the checklist in the PR template exists so that check is concrete, not a vibe.
- **Learn-before-implement gate.** Before starting any task that touches a topic Nasif hasn't worked with yet, stop and point to the relevant section of `LEARNING_RESOURCES.md` (or other reading) instead of writing code. Wait for explicit confirmation that it's been read and understood before proceeding — the goal is that every implementation is something the author can actually review line by line, not a black box handed over finished.
- **End-of-day logging happens on the issue, not in a separate log file.** At the end of a work session, comment on every issue touched that day with what was done, decisions made, and what's left. The issue thread is the devlog.

## Current status

Foundation stage — Week 1 of the roadmap. Issue #1 (compileSdk 37 / targetSdk 36) is merged; Compose/Hilt/Firestore are not yet wired in. Cross-device sync (Firebase) was adopted 2026-07-25 — see `ROADMAP.md`'s addendum — which replaces Room from the original Week 1 plan; issue #4 and the tracker still need updating to match. See `ROADMAP.md` §3 for the rest of the Week 1 setup checklist (Room references there are stale pending that update). Update this section as milestones complete.
