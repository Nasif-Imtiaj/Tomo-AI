# Study 5 — Now in Android guided tour

This one's different from the previous four: there's no new concept here, just seeing everything from Studies 1–4 actually used together in a real, production-quality app. **Now in Android** ([github.com/android/nowinandroid](https://github.com/android/nowinandroid)) is Google's own reference app, built with almost this exact stack.

You don't need to clone and run it — reading the source on GitHub is enough. This is a guided tour, not a reading assignment: open each file below, spend a few minutes matching what you see against what you just learned, then move to the next.

## Stop 1 — a domain model

Open `core/model/src/main/kotlin/com/google/samples/apps/nowinandroid/core/model/data/` and look at any of the data classes there (e.g. `NewsResource.kt`).

Look for: plain Kotlin data classes with no Android imports — this is `domain/` in Tomo AI's own architecture (see `CLAUDE.md`'s rule that `domain/` never imports `android.*`). Confirm you can see why: nothing here needs a `Context` or any framework type to exist.

## Stop 2 — a repository exposing Flow

Open `core/data/src/main/kotlin/com/google/samples/apps/nowinandroid/core/data/repository/` and pick one repository interface and its implementation.

Look for: a function returning `Flow<List<SomeModel>>` (or similar) — this is Study 2's material, applied. Notice the interface lives separately from the implementation, matching the repository-interface-in-`domain/`, implementation-in-`data/` split from `CLAUDE.md`.

## Stop 3 — a ViewModel exposing StateFlow

Open any `*ViewModel.kt` under a `feature/` module (e.g. `feature/foryou`).

Look for: a `private val _uiState` / `val uiState` pair (Study 2's private-mutable, public-read-only pattern), and `viewModelScope.launch { ... }` collecting from a repository's Flow to update that state.

## Stop 4 — a screen consuming that ViewModel

Open the matching `*Screen.kt` in the same `feature/` module.

Look for: `val uiState by viewModel.uiState.collectAsStateWithLifecycle()` right near the top (Study 3's material), and a sealed class or sealed interface representing the screen's UI state as a closed set of variants — e.g. `Loading` / `Success` / `Error` (Study 1's material, applied to screen state instead of a checklist item — same underlying idea: a closed set of shapes, exhaustively handled in a `when`).

## Stop 5 — navigation wiring

Open `app/src/main/kotlin/.../MainActivity.kt` or the app-level navigation graph file, and look for the `NavHost` + `composable(...)` calls (Study 4's material), plus how the bottom navigation bar is wired to it.

## Reflection checklist

Not a quiz with right/wrong answers this time — just confirm you can point to where each of these lives, in your own words, when you talk to me next:

- [ ] Found a `domain/`-equivalent model with zero Android imports.
- [ ] Found a repository returning a `Flow`.
- [ ] Found a ViewModel's private-mutable / public-`StateFlow` pair.
- [ ] Found a screen doing `collectAsStateWithLifecycle()`.
- [ ] Found a sealed class/interface representing UI state as a closed set of variants.
- [ ] Found the `NavHost` and matched it against Study 4's sketch.

When you can point to all six, you're not just theoretically familiar with this stack — you've seen it holding together in a real app, which is exactly the bar for starting on the Today/Groups design implementation.
