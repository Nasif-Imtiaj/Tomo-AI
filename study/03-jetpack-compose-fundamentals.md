# Study 3 — Jetpack Compose fundamentals

## The mental model

Compose is declarative: instead of writing code that mutates existing UI widgets ("set this TextView's text to X"), you write a function that *describes* what the UI should look like for a given piece of state, and Compose figures out what actually changed on screen. When the state changes, Compose calls your description function again — this is called **recomposition** — and only re-draws the parts that actually differ.

## Composable functions

```kotlin
@Composable
fun ChecklistRow(item: ChecklistItem, onToggle: (String) -> Unit) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 8.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Checkbox(checked = item.done, onCheckedChange = { onToggle(item.id) })
        Spacer(modifier = Modifier.width(12.dp))
        Text(
            text = if (item is ChecklistItem.Task) item.title else "",
            style = if (item.done) MaterialTheme.typography.bodyMedium.copy(
                textDecoration = TextDecoration.LineThrough
            ) else MaterialTheme.typography.bodyMedium
        )
    }
}
```

A few things to notice, because they're the core rules of Compose, not incidental style:

- `@Composable` marks a function as participating in this description-based system. It can only be called from another `@Composable` function.
- **This function takes data in, and reports events out** (`item` in, `onToggle` callback out) — it doesn't own or mutate state itself. That's deliberate, and it's the next section.
- `Modifier` is a chainable set of decorations/behaviors (padding, size, click handling) applied to the composable — you'll write `Modifier.xxx().yyy().zzz()` constantly.

## State and state hoisting

```kotlin
@Composable
fun QuickAddBar() {
    var text by remember { mutableStateOf("") }
    TextField(value = text, onValueChange = { text = it })
}
```

`remember { mutableStateOf(...) }` creates a piece of state that survives recomposition (but not, by default, a full screen rotation or the composable leaving the screen entirely — that's what `rememberSaveable` is for, a detail you don't need yet). When `text` changes, Compose knows to recompose exactly the parts reading `text`.

**State hoisting** is the practice of moving that `remember`/`mutableStateOf` *up* to a caller and passing the value + a callback down, rather than every composable owning its own private state:

```kotlin
@Composable
fun QuickAddBar(text: String, onTextChange: (String) -> Unit) {
    TextField(value = text, onValueChange = onTextChange)
}
```

Now `QuickAddBar` is "stateless" — it just renders whatever it's given and reports changes upward. This is exactly why `ChecklistRow` above takes `item` and `onToggle` instead of managing a `done` boolean itself: the *ViewModel* owns the real state (via `StateFlow`), and every composable below it is just a description of that state, plus a way to report user actions back up to whoever can actually change it.

## Consuming a StateFlow in Compose

This is where Study 2 connects directly to this one:

```kotlin
@Composable
fun TodayScreen(viewModel: TodayViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    Column {
        uiState.todayItems.forEach { item ->
            ChecklistRow(item = item, onToggle = viewModel::toggleItem)
        }
    }
}
```

`collectAsStateWithLifecycle()` bridges a `StateFlow` into Compose's `State` type, and does it lifecycle-safely — it stops collecting when the screen isn't visible (e.g., backgrounded), rather than wasting work. Every time the underlying `StateFlow` emits a new value, `uiState` updates, and Compose recomposes whatever reads `uiState`.

## Layouts: Column, Row, Box

- `Column` — stacks children vertically.
- `Row` — stacks children horizontally.
- `Box` — stacks children on top of each other (for overlays, badges, the FAB sitting above content).

These three, combined with `Modifier` (padding, size, alignment, weight), cover the large majority of the Today/Groups layout — a `Column` of section headers and rows, a `Row` per checklist item, a `Box` for the floating quick-add button positioned in a corner.

## Why recomposition rules matter in practice

Compose only recomposes a function if a piece of `State` it *actually reads* changes. A common early mistake: passing a whole mutable list around and mutating it in place — Compose can't detect that a mutation happened inside a list, because the reference to the list object didn't change. This is why `ChecklistItem` being an immutable `data class`, and lists being *replaced* (`_groups.value = newList`) rather than mutated in place, isn't a style preference — it's what makes recomposition actually fire when it should.

## Where this shows up in Tomo AI

- Every row style in the design handoff (task row, link row, Group chip) is one composable function taking data + a callback, exactly like `ChecklistRow` above.
- The Group chip rail's "tapping a chip instantly swaps the panel beneath it" is just `selectedGroupId` living as state (hoisted up to a ViewModel-backed `StateFlow`), and the panel composable reading whichever Group matches that id — no navigation, no screen transition, just a different value being read.

---

## Quiz

Write your answers down, bring them to me rather than checking against a key.

1. What does it mean that `ChecklistRow` above "takes data in and reports events out," and why does that make it easier to test or reuse than a version that manages its own `done` state internally?
2. What's the difference between `remember { mutableStateOf(...) }` living inside a composable versus being hoisted up to a caller — what capability do you lose if you *don't* hoist it?
3. What specifically does `collectAsStateWithLifecycle()` do that a plain `.collect { }` call inside a `LaunchedEffect` wouldn't give you for free?
4. Why would mutating a `MutableList` in place (`list.add(newItem)`) and keeping the same list reference likely fail to trigger a recomposition, even though the list's contents changed?
5. In the Group chip rail scenario (tap a chip, panel swaps instantly, no navigation), where does `selectedGroupId` most sensibly live — inside the chip-rail composable itself, or hoisted to the screen's ViewModel? Why?
6. Sketch (words or pseudocode is fine) the composable structure you'd use for the Today screen's two sections (Today / Tomorrow), given a `uiState` that has `todayItems: List<ChecklistItem>` and `tomorrowItems: List<ChecklistItem>`.
