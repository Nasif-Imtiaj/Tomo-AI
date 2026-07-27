# Tomo AI — Build Roadmap

Local-first Android task agent. You describe a task in plain language, an LLM parses it into a structured, scheduled task, and everything after that — viewing, editing, notifying — runs fully offline. This document is the engineering plan: what we build, in what order, with which technology, and why. It expands on the original product plan (`local-task-agent-plan.md`) into an actionable roadmap tied to the actual project skeleton already in this repo (`com.nidev.tomoai`, AGP 9.0.1, minSdk 24).

Last updated: 2026-07-15.

**Decision:** `compileSdk 37 / targetSdk 36`. Android 17 ("Cinnamon Bun", API 37, Build-Tools 37) is the latest available SDK as of this update, and Compose ≥1.12.0 requires compileSdk 37 — so compileSdk moves to 37 to unlock that. `targetSdk`, however, is a separate decision: it's what opts the app into a platform version's *runtime* behavior changes, not just its compile-time APIs, and Android 17's behavior changes haven't had time to shake out across the AndroidX ecosystem yet. Google Play only requires targeting API 36 through at least August 31, 2026, so there's no external pressure to go further. Given this project is also where Compose/Hilt/Room/AlarmManager are all being learned for the first time, staying at `targetSdk 36` removes one variable while everything else is new — it's a one-line bump later, any time, once the stack is stable and there's a specific reason to opt into Android 17's behavior changes. minSdk stays 24 (no reason to raise the floor; AlarmManager/Compose/Room all support it fine with desugaring).

---

## 1. Product scope (recap)

**v1 (must-have):** free-text task capture parsed by an LLM into a structured task; manual add/edit/delete/complete as the primary fallback path; today/upcoming/overdue/done list; local notifications that survive app kill and device reboot; zero network dependency once a task exists.

**v2 (only after v1 ships cleanly):** natural-language queries over existing tasks, smarter recurrence inference, on-device speech-to-text, home-screen widget.

Scope discipline matters more than feature count here — this is a portfolio piece, and a tight, reliable v1 reads as stronger engineering judgment than a half-finished v2.

---

## 2. Technology decisions

Each row is a real decision with an alternative that was considered and rejected, not just a default pick.

| Concern | Choice | Why this, not the alternative |
|---|---|---|
| UI toolkit | Jetpack Compose + Material 3 | XML/View system is legacy-maintenance territory now; Compose is what a 2026 reviewer expects, and it maps cleanly onto unidirectional state from ViewModels. The project currently has no Compose dependency wired up — that's the first thing Week 1 adds. |
| Language / compiler | Kotlin 2.3.x with the Compose Compiler Gradle plugin | Since Kotlin 2.0, the Compose compiler ships inside the Kotlin repo and versions in lockstep with the Kotlin version, which removes the old Compose-to-Kotlin compatibility-matrix problem entirely. AGP 9.0 (already in this project) enables built-in Kotlin support, so the standalone `org.jetbrains.kotlin.android` plugin is no longer required. |
| DI | Hilt | Compile-time-safe, the de facto standard for Android, and it removes a whole class of manual-wiring bugs that a reviewer will notice in a portfolio piece. Koin was considered — it's simpler to bootstrap but is runtime service-location, which is a weaker signal for "I understand DI" than Hilt's generated graph. Pin to Hilt 2.59+ specifically, since 2.59 is the first line whose Gradle plugin supports AGP 9 (this project is already on AGP 9.0.1). |
| Data store / sync | Cloud Firestore (Firebase), via `firebase-firestore-ktx` | **Superseded, see the cross-device sync addendum at the bottom of this document.** Originally planned as Room 2.7.x for a local-only app; replaced once phone+web sync became a requirement, since Firestore's own offline persistence does the "works with no network" job natively across Android, iOS, and Web, without a separate custom sync layer on top of Room. |
| Async | Kotlin Coroutines + Flow | Room and WorkManager both expose first-class coroutine/Flow APIs, so this isn't really a choice — it's what the rest of the stack assumes. |
| Reminders (exact) | `AlarmManager` with `setExactAndAllowWhileIdle`, gated behind a runtime `canScheduleExactAlarms()` check | As of Android 14 (and unchanged through 2026), `SCHEDULE_EXACT_ALARM` is **denied by default** for apps targeting API 33+; it must be granted by the user via Settings (`ACTION_REQUEST_SCHEDULE_EXACT_ALARM`), and Play policy restricts the always-granted `USE_EXACT_ALARM` permission to apps whose *core function* is alarms/calendaring. A task app arguably qualifies, but treat that as a judgment call to revisit at Week 3, not an assumption baked into the manifest. Either way, the app must degrade gracefully when exact-alarm permission is absent. |
| Reminders (fallback / non-critical) | `WorkManager` for reboot-time rescheduling batch work and any non-time-critical background work | WorkManager doesn't guarantee exact timing, so it's wrong for the reminder firing itself, but it's the right tool for "reschedule all pending alarms after boot" and future sync/cleanup jobs — it's durable across process death and battery-optimization-aware in a way a raw `BroadcastReceiver` scheduling loop isn't. |
| Reboot survival | `BOOT_COMPLETED` `BroadcastReceiver` → re-reads all non-done, future-dated tasks from Room → re-arms `AlarmManager` for each | This is the piece most to-do-app tutorials skip entirely; doing it correctly (and writing a test for it) is the single highest-signal item in this codebase for a reviewer. |
| LLM call (NL parsing) | Anthropic Claude API (Messages API with forced tool use / strict JSON schema via a single `create_task` tool) | Forcing a tool call rather than free-form generation means the model's output is structurally constrained before it ever reaches your validation code — this removes an entire category of "did the JSON parse" bugs and is a legitimate architecture point to defend in the README. |
| HTTP client | Ktor Client (CIO or OkHttp engine) or Retrofit + OkHttp — either is defensible; **default to Retrofit + OkHttp** | Retrofit's interface-based API mapping and mature Kotlin ecosystem support make it the lower-friction pick for a single external endpoint; Ktor is the better choice only if multiplatform is ever a goal, which it isn't here. Add `HttpLoggingInterceptor` at `BASIC` level in debug builds only — never log full request/response bodies in release, since they may contain the user's task text. |
| JSON | kotlinx.serialization (1.11.x) | First-party Kotlin, no reflection, works cleanly with `@Serializable` data classes for both the Room-adjacent DTOs and the LLM tool-call payload. Skip Moshi/Gson — no reason to pull a second serialization library in. |
| Navigation | Compose Navigation (`androidx.navigation.compose`) | Standard, type-safe-enough with sealed-class routes, and it's what every Compose reviewer expects to see. |
| Date/time | `kotlinx-datetime` for domain-layer date math, `java.time` (desugared via `coreLibraryDesugaring`) at the Android-framework boundary (AlarmManager epoch millis, formatting) | Keeps the domain layer platform-agnostic and testable on the JVM without an Android runtime, while still using the framework-native type where AlarmManager actually requires it. minSdk stays 24 (no reason to raise the floor — Compose, Room, and AlarmManager all support it fine), so core library desugaring stays required for `java.time` below API 26 regardless of how high compileSdk/targetSdk go. |
| Recurrence | `org.dmfs:lib-recur` for anything beyond `none/daily/weekly/monthly`, RFC 5545 (`RRULE`) as the on-disk format for `custom-rrule` | Rolling a custom recurrence engine is a classic place to introduce off-by-one and DST bugs; lib-recur is a mature, purpose-built RFC 5545 implementation and storing RRULE strings means the schema doesn't need to change if recurrence gets richer later. |
| Logging | Timber | Thin wrapper, standard choice, keep it out of release logcat via a no-op tree in release builds. |
| Static analysis | ktlint (formatting) + detekt (structural/complexity lint) | Both run in CI on every push; ktlint alone catches style, detekt catches things like long methods and god classes, which matters for keeping Clean Architecture boundaries honest. |
| Secrets | API key in `local.properties` (git-ignored) injected into `BuildConfig` at build time; **never committed, never bundled unobfuscated in a shipped release APK** | For a portfolio project, README should say explicitly that a production version of this app would proxy the LLM call through a backend so the API key never ships in the client at all — call this out as a known, deliberate scope cut, not an oversight. |
| Testing | JUnit4/5 + Turbine (Flow testing) + MockK + Compose UI test + Robolectric (for the boot-receiver/alarm-scheduling logic, which needs framework classes without a real emulator) | Turbine specifically because the domain layer will expose `Flow<List<Task>>` from Room and testing Flow emissions by hand is painful. |
| CI | GitHub Actions: ktlint + detekt + unit tests on every push; instrumented tests on PR to `main` | Cheap to set up, and a green CI badge is table stakes for a portfolio repo. |

**Version pins to set in `gradle/libs.versions.toml` in Week 1** (verified current as of July 2026 — re-check each against the AndroidX/Kotlin release pages before pinning, since these move fast):

- Kotlin: 2.3.21
- Compose BOM: 2026.06.00 (compatible with compileSdk 37, which Compose ≥1.12.0 requires)
- Hilt: 2.59.x (AGP 9-compatible line)
- Room: latest 2.7.x
- kotlinx.serialization: 1.11.0
- AGP: 9.0.1 (already pinned)
- compileSdk: 37 (Android 17, "Cinnamon Bun" — the highest available SDK as of this update; re-verify it's still current before Week 1 actually starts, since a newer preview/stable release may have shipped by then)
- targetSdk: 36 (deliberately one step behind compileSdk — see the decision note above)

---

## 3. Current repo state vs. Week 1 target

What exists today: a bare Android Studio "Empty Views" skeleton — `com.nidev.tomoai`, minSdk 24 / targetSdk 36 / compileSdk 36, only `core-ktx`, `appcompat`, and `material` as dependencies, Java 11 source compatibility, no Compose plugin, no `MainActivity`, no Hilt/Room wiring.

Week 1 setup work, concretely:

1. Bump `compileSdk` from 36 to 37; leave `targetSdk` at 36 (per the SDK decision above).
2. Add the Compose Compiler Gradle plugin and Compose BOM; remove the now-redundant standalone Kotlin Android plugin reference if present (AGP 9 provides it).
3. Add Hilt Gradle plugin + KSP plugin; annotate an `Application` class with `@HiltAndroidApp`.
4. Add Room + KSP; stub the `Task` entity and `AppDatabase`.
5. Enable `coreLibraryDesugaring` for `java.time` on minSdk 24.
6. Wire ktlint + detekt Gradle plugins and a GitHub Actions workflow that runs them plus `testDebugUnitTest` on push.
7. Set up the three source-set packages described below, even before they have real content, so every subsequent PR lands in the right place.

---

## 4. Architecture

Clean Architecture, three layers, one Gradle module (`:app`) to start — split into Gradle modules later only if build times actually demand it, not preemptively:

```
com.nidev.tomoai/
├── presentation/        Compose screens, ViewModels, UI state (StateFlow)
│   ├── today/           Today/Tomorrow reminder view, cross-Group
│   ├── groups/          Group chip rail + selected Group's checklist panel
│   └── components/      Shared composables (checklist rows, dialogs)
├── domain/               Pure Kotlin, no Android imports
│   ├── model/            Group, ChecklistItem (sealed: Task / LinkItem)
│   ├── usecase/          AddItem, CompleteItem, ScheduleReminder, ParseItemFromText
│   └── repository/       GroupRepository / TaskRepository interfaces
├── data/
│   ├── firestore/        Firestore document models, converters, listeners
│   ├── repository/       Repository implementations wrapping Firestore
│   ├── alarm/            AlarmScheduler, BootCompletedReceiver, ReminderReceiver
│   └── agent/            AgentClient, tool-schema DTOs, response validation
└── di/                   Hilt modules
```

(Renamed from an earlier draft of this diagram: `tasklist`/`addtask` → `today`/`groups` to match the Today/Groups design handoff, and `data/local` → `data/firestore` to match the Firebase decision in the cross-device sync addendum. The package skeleton on disk now matches this.)

The rule that matters: `domain/` never imports `android.*`. That's what makes `ParseTaskFromText` and the other use cases testable on the plain JVM without Robolectric or an emulator, and it's an easy thing for a reviewer to verify by grepping imports.

**Data flow for the agent path:** free-text input → `presentation` calls `ParseTaskFromText` use case → `data/agent/AgentClient` calls the Claude Messages API with the `create_task` tool forced → response validated against the schema in `data/agent` (bounds-check dates, enum-check recurrence/priority, reject if required fields missing) → on success, mapped to a domain `Task` and passed to the existing `AddTask` use case (the same one the manual-entry form uses) → `TaskRepositoryImpl` writes to Room → `AddTask` (or a dedicated `ScheduleReminder` use case) arms the `AlarmManager` alarm. On any failure — network, malformed response, schema validation — fall back to the manual entry form pre-filled with whatever raw text the user typed, never a silent failure.

---

## 5. Milestone plan (~6 weeks)

**Week 1 — Foundation**
Repo/CI setup as in §3. Room schema for `Task` (id, title, dueAt, recurrence, priority, category, isDone, createdAt). Compose list screen reading from Room, seeded with fake data. *Done when:* CI is green on a clean clone, and the list screen renders seeded tasks.

**Week 2 — Manual CRUD, no AI yet**
Add/edit/delete/complete via a manual form. This deliberately proves the entire data layer before any LLM complexity sits on top of it. Today/Upcoming/Overdue/Done grouping and sorting. Unit tests on every domain use case. *Done when:* you can fully use the app (add, edit, complete, delete, see it sorted correctly) with the LLM code not yet written.

**Week 3 — Reliable local reminders**
`AlarmManager` exact-alarm scheduling on task creation, gated on `canScheduleExactAlarms()` with a Settings deep-link when denied. `ReminderReceiver` → notification. `BootCompletedReceiver` re-arming all pending alarms from Room after restart — write an instrumented/Robolectric test that simulates boot and asserts alarms are re-scheduled, since this is the piece nobody can verify just by eyeballing the UI. *Done when:* a scheduled reminder fires after killing the app process, and after a simulated reboot.

**Week 4 — Agent integration**
`AgentClient` calling the Claude API with the forced `create_task` tool. Free-text screen → agent → schema validation → `AddTask`. Fallback to manual form on parse failure, timeout, or no network (check connectivity before the call, not just catch the exception after). Run a deliberately wide set of phrasings ("next Tuesday afternoon," "every other Monday," "tomorrow evening," ambiguous ones like "soon") and use what breaks to tighten the prompt and the schema. *Done when:* a representative phrasing set has a documented success rate and every failure path lands in the manual form, not a crash or a silent no-op.

**Week 5 — Polish + tests**
Compose UI tests for add/complete/reminder-fires flows. Edge cases: past due dates, ambiguous recurrence, empty input, extremely long titles. Empty/loading/error states. Dark mode + dynamic color (Material You). *Done when:* the full test suite (unit + Robolectric + Compose UI) is green in CI and every screen has a defined empty/loading/error state, not just the happy path.

**Week 6 — Ship it properly**
README with architecture diagram, the AlarmManager-vs-WorkManager rationale, the tool-schema design decision, and a demo GIF/video (add task by text → see it scheduled → notification fires, including one clip showing it survive a reboot). Tag `v1.0.0`, publish, pin on profile.

---

## 6. Best practices to hold the line on

**Never trust the LLM output blindly.** Every field from the `create_task` tool call gets validated before it touches the data store: `due_at` must parse as a valid ISO-8601 datetime and not be absurdly far in the past/future, `recurrence` and `priority` must be one of the enum values, `title` must be non-empty and length-bounded. Treat validation failure as a normal, expected code path with a test for it, not an edge case.

**Offline-first is a boundary, not a slogan — see the cross-device sync addendum for how this definition evolved.** Reading, adding, completing, and getting reminders must never wait on a network call, even with Firestore in the picture. If a feature needs an active network connection to *view* or *edit* an existing task, that's a bug, not a design choice — sync happening in the background when a connection exists is fine; the UI blocking on it is not.

**Exact alarms are a scarce, user-granted resource.** Check `canScheduleExactAlarms()` before scheduling, handle the case where the user revokes it later (listen for the permission-changed broadcast where applicable), and never assume the manifest permission alone is sufficient — Android 14+ denies it by default even when declared.

**Don't block the main thread — ever, including "small" work.** Room calls, AlarmManager scheduling, and the Claude API call all go through coroutines dispatched off `Main`. This is table stakes but is exactly the kind of thing a lead-level reviewer greps for.

**Test the domain layer without Android.** If a `domain` use case needs `Context` or any `android.*` import to unit test, that's a sign the abstraction leaked — push the platform dependency behind the `repository` interface instead.

**Secrets never ship unprotected.** API key from `local.properties` → `BuildConfig` → never logged, never committed. Document the backend-proxy alternative in the README as the production-correct approach, even though this project doesn't build one.

**Commit hygiene.** Conventional commits (`feat:`, `fix:`, `test:`, `chore:`), one logical change per commit, CI green before merging to `main`.

---

## 7. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Exact-alarm permission denied or revoked mid-use | Graceful degradation to an inexact `WorkManager`-scheduled notification, with a visible in-app banner explaining reduced precision, rather than a silently-missed reminder. |
| LLM misparses relative dates ("next Tuesday" across a DST boundary, "in two weeks") | Always pass current date/time *and* timezone in the system prompt; log parse failures locally (never remotely, to avoid shipping user task text off-device) during Week 4 testing to build the phrasing test set. |
| compileSdk 37 outruns AndroidX library support before it's had time to catch up | Mitigated by keeping targetSdk at 36 (see decision above) so the app doesn't opt into Android 17's runtime behavior changes yet; still worth checking that a given library's stable release supports compileSdk 37 before pinning its version. |
| Scope creep into v2 features before v1 is solid | The Week 5 "done when" criteria is the gate — v2 work doesn't start until unit/UI test suite is green and every screen has defined empty/error states. |

---

## 8. Appendix — where things live

- Original product plan: `local-task-agent-plan.md`
- This roadmap: `ROADMAP.md`
- Claude Code project instructions: `CLAUDE.md`
- Learning resources: `LEARNING_RESOURCES.md`, self-contained study docs: `study/`
- Design concept brief (handoff prompt used to produce the design below): `DESIGN_CONCEPT.md`
- Today/Groups design handoff spec + interactive prototype: `design/handoff/`

---

## Addendum (2026-07-25) — cross-device sync via Firebase

**Decision:** the original plan was Android-only and local-only (Room, zero background network). That's now expanded — the app needs to be usable from phone and web with the same data. Rather than a fully custom backend (API server + database + hosting + auth + sync logic + a separate web frontend to build from scratch), adopt **Firebase**: Cloud Firestore for data, Firebase Auth for identity. This is a backend-as-a-service, not a custom backend — there's no server to write or host. Reasoning: Firestore's Android and iOS SDKs persist data offline *by default*, and its Web SDK supports offline persistence too (opt-in, Chrome/Safari/Firefox) — so "offline-first, syncs when available" is close to what Firestore already does natively, rather than something to build on top of a generic database. The free (Spark) tier covers a single-user personal app comfortably — 50K reads / 20K writes / 1GB storage per day, and free auth up to 50K monthly users.

**This replaces Room, it doesn't sit alongside it.** Running Room as the local store *and* a separate sync engine to Firestore would mean two sources of truth and custom conflict-resolution logic — exactly the custom-backend-shaped work Firebase was chosen to avoid. Firestore's own local cache does that job. Practically: `TaskRepositoryImpl` wraps Firestore queries/listeners (via `firebase-firestore-ktx`'s `.snapshots()`, which exposes a `Flow`) instead of a Room DAO. `AlarmManager` scheduling reads due dates from that same local Firestore cache, so it keeps working with the device fully offline — the read is local either way, only the mechanism changed.

**This changes the offline-first non-negotiable.** It no longer means "the only network call is the agent parse" — there's now background sync traffic too. What it means instead, and what actually matters for the user: *the app is always fully usable with no network — reading, adding, completing, and getting reminders never wait on a network call — and sync to other devices happens transparently whenever a connection is available.* Same UX guarantee, different mechanism. Update `CLAUDE.md` non-negotiable #2 to reflect this.

**Auth:** Firebase Auth, Google Sign-In as the primary method (one-tap on Android, simple on web, no passwords to manage). Tasks get scoped per-user (`ownerId` field), enforced by Firestore security rules (`request.auth.uid == resource.data.ownerId`) — this is the access-control layer a custom backend would otherwise need middleware for.

**Web client:** a lightweight React + Vite single-page app talking directly to Firestore/Auth via the Firebase Web SDK — no separate API server needed, since Firestore's security rules *are* the backend logic. Hostable free on Firebase Hosting. Deliberately not Next.js/a full framework — there's no server-rendering need here, it's a thin client over Firestore, same as the Android app conceptually is.

**Impact on the existing tracker:** issue #4 ("Wire up Room + KSP, stub Task entity and AppDatabase") needs to be edited to instead cover Firebase/Firestore setup — Room work hadn't started yet, so nothing is wasted. New issues/milestones for Firebase Auth, the Firestore data model + security rules, and the web client still need to be scoped and added to the tracker as a follow-up.
- Learning resources for every technology above: `LEARNING_RESOURCES.md`
