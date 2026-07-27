# Study 2 — Kotlin coroutines & Flow (with a focus on StateFlow)

## The problem this solves

Reading from Firestore, scheduling an alarm, waiting for the Claude API to respond — all of these take time and must never freeze the UI. Coroutines are Kotlin's answer to "run this without blocking the thread it's called from," written in a style that reads like ordinary sequential code instead of nested callbacks.

Flow is coroutines' answer to a *stream* of values over time — not just one result, but zero-to-many values arriving whenever they're ready. That's exactly the shape of "the list of tasks in a Group," which can change at any moment (you complete one, Firestore syncs a change from your phone, etc.).

## Suspend functions — the building block

```kotlin
suspend fun fetchGroup(id: String): Group {
    // looks synchronous, but doesn't block the calling thread —
    // the coroutine suspends here and resumes when the result is ready
    return firestore.collection("groups").document(id).get().await()
}
```

`suspend` just marks a function as "this can pause without blocking a thread." You can only call a suspend function from inside a coroutine (or another suspend function) — the compiler enforces this, so you can't accidentally call blocking-looking code from somewhere that would actually freeze the UI thread.

## Flow — a stream, not a single value

```kotlin
fun observeGroupItems(groupId: String): Flow<List<ChecklistItem>> = flow {
    // emit() can be called multiple times, whenever a new value is ready
    emit(loadInitial(groupId))
    // ... more emissions later, e.g. from a Firestore snapshot listener
}
```

A `Flow` is **cold** by default: nothing runs until something starts collecting it, and each new collector gets its own fresh run. Think of it as a recipe, not a result — it does nothing until someone asks for the output.

```kotlin
viewModelScope.launch {
    observeGroupItems("phds").collect { items ->
        println("Got ${items.size} items")
    }
}
```

## StateFlow — Flow's specialization for "current UI state"

`StateFlow` is different from a plain `Flow` in three ways that matter a lot for how a screen works:

- **It's hot** — it exists and holds a value whether or not anyone is collecting it, unlike a cold `Flow` which does nothing until collected.
- **It always has a current value** — you must give it one when you create it (`MutableStateFlow(initialValue)`), so there's never a moment with "no value yet."
- **New collectors immediately get the latest value**, not just future updates — exactly what a screen needs when it appears: show the current state right away, then keep it updated.

```kotlin
class GroupsViewModel(private val repo: GroupRepository) : ViewModel() {
    private val _groups = MutableStateFlow<List<Group>>(emptyList())
    val groups: StateFlow<List<Group>> = _groups.asStateFlow()

    init {
        viewModelScope.launch {
            repo.observeGroups().collect { latest ->
                _groups.value = latest
            }
        }
    }
}
```

Note the pattern: a `private val _groups: MutableStateFlow` that only the ViewModel can write to, exposed publicly as a read-only `StateFlow`. This is the standard shape — the UI can read state and react to it, but can't reach in and mutate it directly; it has to go through a ViewModel function (like `completeItem(id)`) that then updates `_groups.value`.

## `viewModelScope`

`viewModelScope` is a coroutine scope tied to the ViewModel's lifecycle — anything launched in it is automatically cancelled when the ViewModel is cleared (e.g., the screen is gone for good). This matters because it's exactly what prevents a dangling collection of a Firestore listener from leaking after the user has navigated away.

## Where this shows up in Tomo AI

- `TaskRepositoryImpl` (or `GroupRepositoryImpl`) wraps Firestore's `.snapshots()` extension, which already returns a `Flow` — this is why Firestore was described in the roadmap as "Kotlin-Flow-friendly."
- Every ViewModel behind the Today and Groups screens exposes its screen state as a `StateFlow`, which Compose then collects (that's next study module — `collectAsStateWithLifecycle`).
- The Today tab being "a filter over all Groups' items by `dueDay`" (from the design handoff) is a natural fit for Flow's `map`/`combine` operators — deriving one Flow from others rather than manually keeping two copies of the data in sync.

---

## Quiz

Write your answers down, bring them to me rather than checking against a key.

1. What does marking a function `suspend` actually prevent the compiler from allowing?
2. What's the practical difference between a cold `Flow` and a `StateFlow`, in terms of what happens the moment a new collector starts collecting?
3. Why does `MutableStateFlow` require an initial value in its constructor, when a plain `Flow` doesn't need one at all?
4. In the `GroupsViewModel` example above, why is `_groups` private and `groups` public/read-only? What would go wrong (or at least get harder to reason about) if the screen could call `_groups.value = ...` directly?
5. What is `viewModelScope` for, and what specifically happens to a coroutine launched inside it when the ViewModel is cleared?
6. The design handoff says a Group's "x of y done" count is "derived, not stored." Sketch (in words or pseudocode) how you'd get that as a `Flow<String>` from a `Flow<List<ChecklistItem>>`, without storing a separate counter anywhere.
