# Study 4 — Compose Navigation

## The problem this solves

The app has (at least) two top-level destinations — Today and Groups — reachable from a persistent bottom bar, plus a handful of dialogs (quick-add, parse-failure fallback, new-group) that layer on top. Compose Navigation is the library that manages "what's currently shown," lets you move between destinations, and (importantly for this app) lets you pass a back stack correctly so the system back button behaves the way users expect.

## The three core pieces

```kotlin
val navController = rememberNavController()

NavHost(navController = navController, startDestination = "today") {
    composable("today") { TodayScreen() }
    composable("groups") { GroupsScreen() }
}
```

- **`NavController`** — the object you call to navigate (`navController.navigate("groups")`) and that tracks the back stack.
- **`NavHost`** — the container that actually swaps composables in and out as the current destination changes.
- **`composable("route") { ... }`** — registers one destination and the composable to show for it.

## Wiring up a bottom bar

```kotlin
Scaffold(
    bottomBar = {
        NavigationBar {
            NavigationBarItem(
                selected = currentRoute == "today",
                onClick = { navController.navigate("today") },
                icon = { Icon(Icons.Default.CheckCircle, contentDescription = null) },
                label = { Text("Today") }
            )
            NavigationBarItem(
                selected = currentRoute == "groups",
                onClick = { navController.navigate("groups") },
                icon = { Icon(Icons.Default.Folder, contentDescription = null) },
                label = { Text("Groups") }
            )
        }
    }
) { padding ->
    NavHost(navController, startDestination = "today", modifier = Modifier.padding(padding)) {
        composable("today") { TodayScreen() }
        composable("groups") { GroupsScreen() }
    }
}
```

`currentRoute` here would come from observing `navController.currentBackStackEntryAsState()` — a small bit of boilerplate to know which tab is currently active so you can highlight it.

## Passing data between destinations

Two options, and which one fits depends on the situation:

- **Route arguments** — `composable("group/{groupId}") { backStackEntry -> ... }` — good for "this destination fundamentally needs an id to know what to show," and it survives process death (the argument is part of the saved navigation state).
- **A shared ViewModel scoped to the nav graph** — `hiltViewModel(remember { navController.getBackStackEntry("graph_route") })` — good for state that multiple destinations need to read/write together.

For Tomo AI, the Group chip rail *doesn't* need route arguments at all — per the design handoff, switching Groups is "a single tap, not enter/exit," meaning it's not really navigation in this sense. `selectedGroupId` is just a piece of state inside the Groups screen (see Study 3), not a route parameter. Save route arguments for genuine navigation, like moving from Today to Groups.

## Where do dialogs fit?

This is worth being explicit about, because it's a real design decision, not just following a tutorial: dialogs in Compose don't have to be navigation destinations at all. The simpler and more common pattern for something like the quick-add dialog is:

```kotlin
var showQuickAdd by remember { mutableStateOf(false) }

if (showQuickAdd) {
    QuickAddDialog(onDismiss = { showQuickAdd = false }, onAdd = { ... })
}
```

This is just conditional composition driven by a boolean piece of state — no `NavHost` involvement. Reserve actual navigation destinations for full-screen content the user should be able to back-button away from as "a place they were." The quick-add dialog, parse-failure fallback, and new-Group dialog described in the handoff are all this simpler pattern: state-driven overlays, not nav destinations. (Compose does have a dedicated `dialog()` builder inside `NavHost` for cases where a dialog genuinely needs to be a distinct back-stack entry — worth knowing it exists, but not the default choice here.)

## Where this shows up in Tomo AI

- Two nav destinations: `today` and `groups`, wired to the bottom bar exactly as sketched above.
- Group switching within the Groups screen: plain hoisted state, not navigation (see Study 3's chip rail note).
- The three dialogs (quick-add, parse-failure, new-Group): boolean/nullable state flags on the relevant screen's ViewModel state, rendered conditionally — not routes.

---

## Quiz

Write your answers down, bring them to me rather than checking against a key.

1. What are the three core pieces of Compose Navigation, and what's the one-sentence job of each?
2. Why doesn't the Group chip rail (tap a chip, panel swaps instantly) need to be modeled as navigation, per the design handoff's own explicit note about avoiding "an enter/exit round-trip"?
3. Give one concrete reason you'd choose a route argument (`"group/{groupId}"`) over just holding an id in a ViewModel's state, and one concrete reason you might choose the opposite.
4. Why are the quick-add, parse-failure, and new-Group dialogs modeled as conditional composition (`if (showDialog) { ... }`) rather than as `NavHost` destinations?
5. If a user is on the Groups screen, opens the quick-add dialog, and presses the system back button — what should happen, and which mechanism (nav back stack vs. a state flag) is responsible for making that happen correctly?
