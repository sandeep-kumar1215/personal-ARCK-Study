[← Previous](02-data.md) · [All chapters](../README.md) · [Next →](04-reminders.md)

# 3. Screens: describe, do not command

In Compose you never tell the screen what to change. You describe how it should look for the data you have, and let the library work out the difference.

> [!NOTE]
> **You will learn**
> - what recomposition is, and why your function runs again and again
> - which of the three places a value should live in
> - how lists, animation and themes work in a real app
> - small choices that decide whether an app feels cheap or cared for
>
> **Read it with the code open.** About 20 minutes.

## The problem

The Today screen shows the date, a greeting, a focus card, a streak, to-dos, leftovers from yesterday and reminders. All of it changes: a tick, a new minute, a finished session, a restored backup.

In the older style you would write code for each change: "if a to-do is ticked, find its row, change the icon, change the header, maybe hide the card". With ten kinds of change and ten things on the screen, that is a hundred small jobs, and the one you forget becomes a bug.

Compose turns it around. You write *one* function that answers: "given this data, what does the screen look like?" When the data changes, the function runs again. That second run is called **recomposition**.

## From a table to a pixel

```mermaid
flowchart LR
  T[("Todo table")] --> F["Flow"]
  F --> S["StateFlow in MainViewModel"]
  S --> C["collectAsStateWithLifecycle"]
  C --> R["TodayScreen runs again"]
  R --> P["Only changed parts are drawn"]
```

Think of a cook who gets an order slip. They do not remember yesterday's plates. Slip in, plate out. If the slip changes, a new plate is made. A Compose function should be like that cook: same input, same output, and no secrets kept in between.

## The frame around all screens

**[`AppRoot.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/AppRoot.kt#L46-L60)** · lines 46–60

```kotlin
enum class Tab(val label: String, val icon: ImageVector) {
    TODAY("Today", Icons.Rounded.WbSunny),
    NOTES("Notes", Icons.Rounded.EditNote),
    FOCUS("Focus", Icons.Rounded.Bolt),
    DIARY("Diary", Icons.Rounded.AutoStories),
    GOALS("Goals", Icons.Rounded.Flag),
}

@Composable
fun AppRoot(model: MainViewModel) {
    var tab by rememberSaveable { mutableStateOf(Tab.TODAY) }
    var jobs by rememberSaveable { mutableStateOf(false) }
    var sheets by rememberSaveable { mutableStateOf(false) }
    var focusTask by rememberSaveable { mutableStateOf("") }
    var burst by remember { mutableIntStateOf(0) }
```

`Tab` is an enum: a fixed list of possible values, each with its label and icon. To add a sixth tab you add one line here, and Kotlin then forces you to handle it: the `when (current)` further down does not compile until every tab has a screen.

Now the two words that look almost the same:

- `remember` keeps a value while the function runs again and again. It is lost when the phone is rotated.
- `rememberSaveable` also survives rotation, and even Android closing the app in the background.

The chosen `tab` uses the second. Nobody wants to be thrown back to the first tab because they turned the phone. `burst` only counts how often confetti was thrown, so `remember` is enough. If it were saved, you would get confetti for turning the phone.

**[`AppRoot.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/AppRoot.kt#L82-L101)** · lines 82–101

```kotlin
CompositionLocalProvider(LocalContentColor provides content) {
    Box(Modifier.fillMaxSize().then(if (onSky) Modifier.background(vibe.skyBrush) else Modifier.background(vibe.background))) {
        Column(Modifier.fillMaxSize()) {
            Box(Modifier.weight(1f).statusBarsPadding()) {
                Crossfade(tab, label = "tab") { current ->
                    when (current) {
                        Tab.TODAY -> TodayScreen(model, { task -> focusTask = task; tab = Tab.FOCUS }, { jobs = true; tab = Tab.GOALS }, celebrate)
                        Tab.NOTES -> {
                            val header = @Composable { TwoWay(if (sheets) "Sheets" else "Notes", "Notes", "Sheets", sheets) { sheets = it } }
                            if (sheets) SheetsScreen(model, header) else NotesScreen(model, header)
                        }
                        Tab.FOCUS -> FocusScreen(model, focusTask) { focusTask = it }
                        Tab.DIARY -> DiaryScreen(model)
                        Tab.GOALS -> {
                            val header = @Composable { TwoWay(if (jobs) "Job hunt" else "Goals", "Goals", "Jobs", jobs) { jobs = it } }
                            if (jobs) JobsScreen(model, header, celebrate) else GoalsScreen(model, header)
                        }
                    }
                }
            }
```

`TodayScreen(model, { task -> focusTask = task; tab = Tab.FOCUS }, ...)` is the idea called **state hoisting**: lifting the state up. The Today screen does not know that tabs exist. It is given a function and calls it when the user wants to focus. The owner of the state decides what that means. So you can change the navigation without touching the Today screen.

## Where the data comes from

**[`MainViewModel.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/MainViewModel.kt#L51-L55)** · lines 51–55

```kotlin
private fun <T> Flow<T>.state(initial: T) = stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)

val notes = dao.notes().state(emptyList())
val todos = dao.todos().state(emptyList())
val reminders = dao.reminders().state(emptyList())
```

This one line of helper does a lot. `stateIn` turns a Flow from the database into a **StateFlow**, a stream that always has a current value. The three parameters:

- `viewModelScope`: when the ViewModel dies, listening stops by itself. No forgotten work in the background.
- `WhileSubscribed(5_000)`: listen to the database only while a screen is looking, and for 5 more seconds after that. Why 5 seconds? A rotation takes the screen away for a moment. Without the pause, every rotation would stop the query and start it again.
- `initial`: what to show before the first answer. Here an empty list.

An empty list as the first value is fine for to-dos. For the diary it would be dangerous:

**[`MainViewModel.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/MainViewModel.kt#L76-L77)** · lines 76–77

```kotlin
/** Null until loaded, so the editor never starts blank over existing text. */
val diary = dao.diary().state<List<DiaryEntry>?>(null)
```

Imagine that you open the diary. For a tenth of a second the data has not arrived. If the editor showed an empty page in that moment and you typed one letter, the app would save that letter *over* your real text. So "not loaded yet" is `null`, and "loaded, nothing there" is an empty list. Two different facts need two different values. This small line has probably protected more data than any other in the file.

## The Today screen

**[`TodayScreen.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/TodayScreen.kt#L86-L101)** · lines 86–101

```kotlin
val vibe = LocalVibe.current
val now = rememberNow(15_000)
val today = Stats.dayOf(now)
val todos by model.todos.collectAsStateWithLifecycle()
val reminders by model.reminders.collectAsStateWithLifecycle()
val sessions by model.sessions.collectAsStateWithLifecycle()
val goals by model.goals.collectAsStateWithLifecycle()
val jobs by model.jobs.collectAsStateWithLifecycle()
val mine = todos.filter { it.day == today }
val left = todos.filter { it.day < today && it.doneAt == null }
val open = reminders.filter { !it.done }
val streak = Stats.streak(sessions.filter { it.endedAt != null }.map { Stats.dayOf(it.startedAt) }.toSet(), today)
var editing by remember { mutableStateOf<Reminder?>(null) }
var picking by remember { mutableStateOf(false) }
var account by remember { mutableStateOf(false) }
var checking by rememberSaveable { mutableStateOf(false) }
```

Read `mine`, `left`, `open` and `streak`. They are not stored anywhere. They are **derived**: worked out from the lists each time. If you stored the streak as its own value, you would have to remember to update it in every place that touches a session. A value that is calculated cannot be out of date.

The cost: this work is repeated on every recomposition, and `rememberNow(15_000)` causes one at least every 15 seconds. For a few hundred rows you will never notice it. With tens of thousands you would wrap it in `remember(todos) { ... }`, so that it is only redone when the list changes, or you would ask the database.

**[`TodayScreen.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/TodayScreen.kt#L110-L117)** · lines 110–117

```kotlin
fun toggle(todo: Todo) {
    haptics.performHapticFeedback(HapticFeedbackType.TextHandleMove)
    model.toggle(todo)
    if (todo.doneAt != null) return
    val goal = goals.firstOrNull { it.id == todo.goalId }
    val reached = goal != null && todos.count { it.goalId == goal.id && it.doneAt != null } + 1 == goal.targetSteps
    if (reached || mine.all { it.doneAt != null || it.id == todo.id }) celebrate()
}
```

`toggle` is a good example of reading before you write. It asks: is this the last open task of today, or the step that completes a goal? Then celebrate. Notice `it.id == todo.id`. At this moment the database does not know yet that the to-do is finished, so the code has to count it by hand.

## A long list that stays quick

**[`TodayScreen.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/TodayScreen.kt#L208-L210)** · lines 208–210

```kotlin
items(mine, key = { "todo-${it.id}" }) { todo ->
    TodoRow(todo, goals.firstOrNull { it.id == todo.goalId }?.let { accent(it.color) }, { toggle(todo) }, { onFocus(todo.title) }, { model.delete(todo) }, Modifier.animateItem())
}
```

`LazyColumn` builds only the rows you can see, plus a few more. "Lazy" is praise here. With 500 to-dos, about ten rows exist at a time.

`key` gives each row an identity. Without keys, Compose knows rows only by position: the first, the second, the third. Delete the first, and it believes that *every* row has changed. With keys it knows that row 41 is still row 41, and it can slide the others up smoothly. That is what `animateItem` does.

Why `"todo-${it.id}"` and not only the id? The same list also contains reminders. To-do 5 and reminder 5 would have the same key, and a duplicate key crashes the app. The prefix keeps them apart.

## A tick that feels good

**[`TodayScreen.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/TodayScreen.kt#L249-L261)** · lines 249–261

```kotlin
@Composable
private fun TodoRow(todo: Todo, goalColor: Color?, onToggle: () -> Unit, onFocus: () -> Unit, onDelete: () -> Unit, modifier: Modifier) {
    val vibe = LocalVibe.current
    val done = todo.doneAt != null
    val pop by animateFloatAsState(if (done) 1.25f else 1f, spring(Spring.DampingRatioHighBouncy, Spring.StiffnessMedium), label = "pop")
    val tint by animateColorAsState(if (done) Accents[2] else goalColor ?: vibe.muted, label = "tint")
    Row(modifier.fillMaxWidth().clip(RoundedCornerShape(22.dp)).background(vibe.surface).padding(4.dp), verticalAlignment = Alignment.CenterVertically) {
        IconButton(onToggle) {
            Icon(
                if (done) Icons.Rounded.CheckCircle else Icons.Rounded.RadioButtonUnchecked,
                if (done) "Mark ${todo.title} as not done" else "Mark ${todo.title} as done", Modifier.scale(pop), tint,
            )
        }
```

You describe two states, "done is 1.25 times as large" and "open is normal size", and `animateFloatAsState` fills in everything between them. The spring overshoots a little and swings back, and that is the small "pop" you feel.

Look at the text for the icon: `"Mark Buy milk as done"`. A person who cannot see the screen uses TalkBack, which reads it aloud. If it only said "Button", that person would hear "Button, button, button" for the whole list. Doing it properly costs one line.

## One place for all colours

**[`Theme.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/Theme.kt#L23-L33)** · lines 23–33

```kotlin
/** A look the user can pick. [sky] stays dark enough for white text; [glow] is the bright colour used on it. */
data class Vibe(
    val key: String, val label: String, val light: Boolean,
    val background: Color, val surface: Color, val raised: Color,
    val text: Color, val muted: Color,
    val pop: Color, val onPop: Color, val link: Color,
    val hero: List<Color>, val sky: List<Color>, val glow: Color, val onGlow: Color,
) {
    val heroBrush get() = Brush.linearGradient(hero)
    val skyBrush get() = Brush.verticalGradient(sky)
}
```

The app has four looks, called vibes. Each is one object with named roles: background, surface, text, muted, pop. The screens never say `Color(0xFF...)`. They say `vibe.muted`. A fifth look is about seven new lines in one list, and no screen has to change.

The names describe the *job* and not the colour. If it were called `orange`, the Matcha look would contain an `orange` that is green.

**[`Theme.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/Theme.kt#L67-L112)** · lines 67, 98–99, 111–112

```kotlin
val LocalVibe = staticCompositionLocalOf { Vibes.first() }
// ...
@Composable
fun FocusTheme(vibe: Vibe, content: @Composable () -> Unit) {
// ...
    CompositionLocalProvider(LocalVibe provides vibe) { MaterialTheme(scheme, typography = Type, content = content) }
}
```

`staticCompositionLocalOf` is a value that is available everywhere below a certain point, without handing it through twenty functions as a parameter. Use it for things that truly belong to everything, such as the theme. If you use it for ordinary data, nobody can see any more where a value comes from.

## Why it is built this way

- **One ViewModel for all screens.** Easy to understand: every action of the app is in one file of about 210 lines. The price is that each screen receives the whole `model`, though it needs only a small part. In a bigger team every screen would get its own.
- **No navigation library.** Five tabs and some sheets are one enum and a few booleans. A library pays off when you need deep links ("open note 12") or a real history of screens.
- **Own small building blocks.** `SoftCard`, `ChoicePill`, `Sheet` and `BoxedField` in [`Components.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/Components.kt) are used on nearly every screen. That is why the cards look alike: the shape of a `SoftCard` is written down in one place, not on every screen.

## When things go wrong

- **A sheet is open and Android closes the app.** The reminder form uses `rememberSaveable` for its fields, so the half-written text is still there when you come back.
- **The user taps Save with a time in the past.** The button is switched off as long as the form is not valid, so the wrong state cannot be sent at all. Preventing an error is better than explaining it.
- **Translation.** Most texts on the screens are written directly in the Kotlin files. Only notifications use `strings.xml`. A Hindi version would first need all of them moved. If you plan to translate, do it from the beginning.

> [!WARNING]
> Never start work directly in the body of a composable, such as saving to the database. It runs on every recomposition, which can be many times a second. Work belongs in a click handler, or in `LaunchedEffect`, which starts once per key.

## Try it yourself

1. **Easy.** Add a fifth vibe to the list `Vibes` in [`Theme.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/Theme.kt). Give it a new `key`. Open the palette on the Today screen and choose it. Is white text still readable on your `hero` colours?
2. **Medium.** Show under the to-do title how many are left, such as "3 to go". Derive the number from `mine` in [`TodayScreen.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/TodayScreen.kt). Do not store it. Tick a to-do and check that it changes by itself.
3. **Hard.** Delete the `key` from the reminders list and install the app. Create three reminders and delete the first one while you watch closely. Then put the key back and compare. Describe the difference in your own words, as you would in an interview.

## Check yourself

<details><summary>What is recomposition?</summary>

Compose calls your function again because a value that it read has changed. Parts whose inputs are unchanged can be skipped. You do not control when or how often it happens, so the function must not have side effects.

</details>

<details><summary>Name the three places where a value can live, with an example each.</summary>

`remember` for something short, such as the confetti counter. `rememberSaveable` for what the user would miss after a rotation, such as the open tab. The database for what must still be there next week, such as a to-do.

</details>

<details><summary>Why is <code>diary</code> null at first and not an empty list?</summary>

Because "I do not know yet" and "there is nothing" are different. With an empty list the editor would appear blank for a moment, and typing then could overwrite the real entry.

</details>

<details><summary>What does <code>WhileSubscribed(5_000)</code> do?</summary>

It keeps the database query running only while someone collects it, and for five seconds after the last one has left. That covers a rotation without a new query, and saves work when the app is really in the background.

</details>

<details><summary>Interview: "What is state hoisting and why do you use it?"</summary>

Move the state to the caller, hand the value down and get events back up. The lower composable becomes free of state, so it can be reused, previewed and tested. In this app the screens report "the user wants to focus on this", and the root decides to change the tab.

</details>

[← Previous](02-data.md) · [All chapters](../README.md) · [Next →](04-reminders.md)
