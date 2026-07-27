# Study 1 — Kotlin sealed classes

## The problem this solves

In the Today/Groups design, a checklist item is either a **task** (a title, maybe a due date/time) or a **link** (a URL, a domain, a note) — never both, never something else. You need a type that says "this is exactly one of these shapes, and the compiler will make sure you handle every one of them."

A plain class hierarchy (`open class` + subclasses) lets anyone subclass it from anywhere, so the compiler can never be sure it's seen every possible variant. An `enum` can represent a closed set of *options*, but each option can't carry different data shapes. Sealed classes solve exactly this: a closed set of variants, each free to carry its own data.

## The syntax

```kotlin
sealed class ChecklistItem {
    abstract val id: String
    abstract val done: Boolean

    data class Task(
        override val id: String,
        override val done: Boolean,
        val title: String,
        val dueDay: DueDay?,   // Today, Tomorrow, or null
        val dueTime: String?
    ) : ChecklistItem()

    data class LinkItem(
        override val id: String,
        override val done: Boolean,
        val domain: String,
        val note: String?
    ) : ChecklistItem()
}

enum class DueDay { Today, Tomorrow }
```

A `sealed class` can only be subclassed from within the same file (or same module, depending on how it's declared) — that restriction is the entire point. The compiler knows the complete list of possible subtypes at compile time, because nothing outside can add a new one.

## Why `when` becomes powerful

```kotlin
fun describe(item: ChecklistItem): String = when (item) {
    is ChecklistItem.Task -> "Task: ${item.title}"
    is ChecklistItem.LinkItem -> "Link: ${item.domain}"
    // no `else` branch needed — and if you added a third variant later,
    // this `when` would fail to COMPILE until you handled it too.
}
```

This is the payoff: because the sealed class is closed, the compiler can verify a `when` expression covers every case. Forget to handle `LinkItem`? Compile error, not a runtime bug discovered later. This is what "exhaustiveness checking" means, and it's the single biggest reason to reach for a sealed class instead of a generic base class.

## Sealed class vs. enum vs. plain inheritance

- **Enum** — a closed set of variants that all carry the *same* shape (or no extra data at all). Use for `Priority { Low, Medium, High }`.
- **Sealed class** — a closed set of variants that carry *different* data. Use for `ChecklistItem`, where a Task and a LinkItem genuinely have different fields.
- **Plain open class** — an extensible hierarchy where you *want* other modules/consumers to be able to add new subclasses. Rare in app-internal domain models; more common in library design.

## Data classes as the variants

Notice both `Task` and `LinkItem` above are declared as `data class`. That's not required by sealed classes, but it's the normal pattern — you get `equals()`, `copy()`, and a readable `toString()` for free, which matters constantly when these are flowing through `StateFlow` and Compose recomposition (both rely on comparing old vs. new state).

## Where this shows up in Tomo AI

- `ChecklistItem` (Task / LinkItem) — directly from the design handoff.
- Later, the `create_task` tool-call response could reasonably be modeled as a sealed result: `ParseResult.Success(Task)` / `ParseResult.Failure(rawText, reason)` — same pattern, different problem (representing "it worked" vs. "it didn't" as distinct, compiler-checked shapes instead of a nullable field and a boolean flag).

---

## Quiz

Don't check these against an answer key — write down your answers and bring them to me, and I'll tell you where you're solid and where to go back and re-read.

1. What's the key restriction that makes a `sealed class` different from a regular `open class`, and why does that restriction matter?
2. Why would `Priority` (Low/Medium/High, no extra data per variant) be a better fit for an `enum` than a `sealed class`?
3. Given the `ChecklistItem` example above, write a `when` expression that returns `true` if a `Task` has a `dueDay` of `Today`, and `false` for everything else (including `LinkItem`). Do you need an `else` branch? Why or why not?
4. Someone adds a third variant, `ChecklistItem.Note(id, done, text)`, to the sealed class. What happens to the existing `describe()` function above the moment that's added, and why is that a good thing rather than a bug?
5. Why does it matter that `Task` and `LinkItem` are `data class`es specifically, rather than plain `class`es with the same fields?
6. In one or two sentences: why is a sealed class a better fit than "one `ChecklistItem` class with a nullable `title` field and a nullable `url` field" for this specific problem?
