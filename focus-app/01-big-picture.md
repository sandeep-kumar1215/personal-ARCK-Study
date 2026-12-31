[← Previous](../job-hunter/07-tests-and-shipping.md) · [All chapters](../README.md) · [Next →](02-data.md)

# 1. FocusApp: the big picture

An Android app does not start at one `main` function and run to the end. It is a small building with many doors, and Android decides which door to open.

> [!NOTE]
> **You will learn**
> - what FocusApp does and how its 47 Kotlin files are arranged
> - the four kinds of "doors" every Android app is made of
> - what happens in the code from a tap on "+" until a to-do shows on the screen
> - why an app with no server is still a serious piece of engineering
>
> **Read it with the code open.** About 15 minutes.

## The problem

You sit down to study for 45 minutes. Ten minutes in, a friend calls. Then a message arrives. Then you open Instagram "for a second". When you look up, the evening is gone, and you also forgot the form that was due at 6 PM.

FocusApp tries to solve exactly that evening. During a focus session it silences the phone, blocks calls from people who are not on your list, and covers the apps you did not allow. Around that it keeps the things you would otherwise have five apps for: to-dos, reminders and alarms, notes, a diary, goals, a job hunt tracker and a calendar.

Two decisions shape everything else you will read:

1. **There is no server.** All data lives in a database file on the phone. A backup goes to the user's own Google Drive, only if they sign in.
2. **It has to work when the app is closed.** A reminder that only comes while the app is open is useless. Most of the difficult code exists for this one sentence.

## The map

```mermaid
flowchart TD
  U["You tap something"] --> UI["ui: screens in Compose"]
  UI --> VM["MainViewModel"]
  VM --> DB[("data: Room database")]
  DB -- "new list" --> VM
  VM --> R["reminders: alarms"]
  VM --> F["focus: silence, calls, apps"]
  VM --> G["google: Drive backup"]
  R --> A["Android system"]
  F --> A
```

Read it like a small office. The **ui** package is the front desk: it shows things and takes requests, but decides nothing. The **ViewModel** is the clerk who takes a request to the right room. **data** is the register where everything is written down. **reminders**, **focus** and **google** are the departments that deal with the outside world.

| Package | Files | Lines | Job |
|---|---|---|---|
| `ui` | 19 | 3,028 | Everything you can see and tap |
| `reminders` | 6 | 674 | Alarms, ringing, vibration, surviving a closed app |
| `focus` | 7 | 561 | Focus session, silence, call and app blocking |
| `google` | 5 | 469 | Sign-in, Drive backup, links to Google Sheets |
| `data` | 4 | 447 | Tables, queries, backup format, statistics |
| `calendar` | 2 | 122 | Birthdays, events, Indian festivals |

More than half of the code is screens. That is normal for a mobile app, and it is a useful thing to know when somebody asks you to estimate work.

## The doors: components

Android builds an app from four kinds of **components**. A component is a class that Android itself creates and calls. You never write `new MainActivity()`.

| Component | Think of it as | In FocusApp |
|---|---|---|
| Activity | a window the user looks at | `MainActivity`, `AlarmActivity` |
| Service | work with no window | ringing an alarm, watching which app is open |
| Broadcast receiver | a doorbell: wakes up, handles one event, sleeps | "it is 6 PM", "the phone restarted" |
| Content provider | a counter that hands files to other apps | sharing a sound file or a picture |

Every door has to be listed in one file, the **manifest**. If it is not in the manifest, Android does not know it exists. Here is the main window:

**[`AndroidManifest.xml`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/AndroidManifest.xml#L46-L65)** · lines 46–65

```xml
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop"
    android:windowSoftInputMode="adjustResize">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
    <intent-filter>
        <action android:name="android.app.action.AUTOMATIC_ZEN_RULE" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
    <!-- Share a sheet to the app from Google Sheets. -->
    <intent-filter android:label="@string/share_target">
        <action android:name="android.intent.action.SEND" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:mimeType="text/plain" />
    </intent-filter>
</activity>
```

An **intent** is a message that says "I want this done". An **intent filter** says "I can handle messages like that". The first filter here (`MAIN` plus `LAUNCHER`) is what puts the icon on your home screen. The third one says "I accept shared text", and that is why FocusApp appears in the list when you press Share in Google Sheets.

Look at `android:exported="true"`. It means other apps may open this door. The launcher is another app, so it must be true here. Now compare it with the receivers:

**[`AndroidManifest.xml`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/AndroidManifest.xml#L116-L126)** · lines 116–126

```xml
<receiver android:name=".focus.FocusEndReceiver" android:exported="false" />
<receiver android:name=".reminders.ReminderReceiver" android:exported="false" />
<receiver android:name=".calendar.EventReceiver" android:exported="false" />
<receiver android:name=".reminders.RescheduleReceiver" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
        <action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
        <action android:name="android.intent.action.TIME_SET" />
        <action android:name="android.intent.action.TIMEZONE_CHANGED" />
    </intent-filter>
</receiver>
```

The first three have `exported="false"`. Only FocusApp itself may ring those bells. If `ReminderReceiver` were open to everybody, any app on the phone could send it fake reminders. The last one is open because the *system* rings it: after a restart, after an app update, after the clock or the time zone changes. You will see in [chapter 4](04-reminders.md) why all four matter.

> [!TIP]
> When you open an unknown Android project, read the manifest first. In one page it tells you every way the app can be started and every permission it wants.

## The first code that runs

Whichever door Android opens, it first starts a **process** (a running copy of your program with its own memory) and creates one `Application` object. This happens before any screen.

**[`FocusApplication.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/FocusApplication.kt#L7-L14)** · lines 7–14

```kotlin
class FocusApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Notifications.createChannels(this)
        GoogleLink.load(this)
        Keeper.rearmSoon(this)
    }
}
```

Three lines, and each one was chosen carefully because it runs *every* time, even when the phone wakes the app for one second to ring a bell:

- `createChannels` tells Android which kinds of notifications the app has. Without a channel, a notification is not shown at all on modern Android.
- `GoogleLink.load` reads whether the user is signed in.
- `Keeper.rearmSoon` sets all reminders again. Its name ends in "Soon" because it only *starts* the work on a background thread and returns at once. Slow work here would delay the opening of the app every single time.

## One window, many screens

**[`MainActivity.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/MainActivity.kt#L17-L28)** · lines 17–28

```kotlin
class MainActivity : ComponentActivity() {
    private val model: MainViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()
        super.onCreate(savedInstanceState)
        if (savedInstanceState == null) takeShared(intent)
        setContent {
            val vibe by model.vibe.collectAsStateWithLifecycle()
            FocusTheme(vibe) { AppRoot(model) }
        }
    }
```

This is the whole visible app: one Activity. Older Android apps had one Activity per screen. With **Compose** (the modern way to describe screens in Kotlin code), one Activity is enough and Kotlin functions are the screens.

`by viewModels()` looks strange and is worth a minute. When you rotate the phone, Android *destroys* the Activity and creates a new one. Everything stored in the Activity is lost. A **ViewModel** is an object that survives this. `by viewModels()` means: give me the existing one if there is one, and create it only the first time.

`if (savedInstanceState == null)` is there for the same reason. `savedInstanceState` is null only on a fresh start. Without the check, a sheet that you shared to the app would be added again on every rotation.

The other half of the class deals with leaving and coming back:

**[`MainActivity.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/MainActivity.kt#L43-L51)** · lines 43–51

```kotlin
override fun onStop() {
    super.onStop()
    BackupWorker.soon(this)
}

override fun onResume() {
    super.onResume()
    model.onAppOpened()
}
```

Android calls `onStop` when the user leaves and `onResume` when they come back. Leaving is the right moment for a backup: the user has finished editing. Coming back is the right moment to check permissions, because the user may have changed them in Settings in the meantime.

## Follow one tap

Type "Buy milk" on the Today screen and press "+". What runs?

```mermaid
sequenceDiagram
  participant S as TodayScreen
  participant V as MainViewModel
  participant D as AppDao (Room)
  S->>V: addTodo("Buy milk", today)
  V->>D: save(Todo) in a coroutine
  D-->>V: the todos list changed
  V-->>S: new list
  S->>S: draws itself again
```

**[`MainViewModel.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/MainViewModel.kt#L48-L59)** · lines 48–59

```kotlin
class MainViewModel(private val app: Application) : AndroidViewModel(app) {
    private val dao = AppDatabase.dao(app)

    private fun <T> Flow<T>.state(initial: T) = stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), initial)

    val notes = dao.notes().state(emptyList())
    val todos = dao.todos().state(emptyList())
    val reminders = dao.reminders().state(emptyList())
    val goals = dao.goals().state(emptyList())
    val sessions = dao.sessions().state(emptyList())
    val allowed = dao.allowedNumbers().state(emptyList())
    val blocked = dao.blockedCalls().state(emptyList())
```

**[`MainViewModel.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/MainViewModel.kt#L125-L128)** · lines 125–128

```kotlin
fun addTodo(title: String, day: Long, goalId: Long? = null) = run {
    dao.save(Todo(title = title.trim(), day = day, goalId = goalId, createdAt = System.currentTimeMillis()))
}
fun toggle(todo: Todo) = run { dao.save(todo.copy(doneAt = if (todo.doneAt == null) System.currentTimeMillis() else null)) }
```

Notice what is *missing*. Nobody writes "add a row to the list on the screen". The screen shows whatever is in the database, and when the database changes, the screen is told. This is called **unidirectional data flow**: requests go down, data comes up, always in a circle and never sideways.

Compare it with a railway station. The clerk who cancels a train does not run to every platform to shout. He changes the central system, and every display board updates itself.

Why does it matter? In the other style, each button changes the database *and* the screen. Sooner or later somebody forgets one of the two, and the screen shows something that is not true. Many "refresh the page and it is fine" bugs come from exactly this.

## Why it is built this way

- **No server.** The simpler sounding idea is "put the data online". It costs money every month, needs login, security and a privacy policy for a database of private diaries, and fails without internet. The price of the other way: no website version, and two phones do not update each other live.
- **Packages by topic, not by type.** Everything about focus is in `focus`, not spread over folders called `services`, `receivers` and `utils`. When focus has a bug, you open one folder.
- **Rules apart from Android.** Objects such as `CallRules`, `AppRules`, `ReminderTimes` and `SyncRules` use nothing from Android. They can be tested in milliseconds on a laptop, without a phone. [Chapter 7](07-tests-and-release.md) shows how much this pays back.
- **No dependency injection library.** Larger projects use Hilt or Koin to hand objects to each other. Here a few Kotlin `object`s (classes with exactly one instance) do the job. That is less to learn, but it also makes it harder to swap the database for a fake one in a test.

## When things go wrong

- **The user denies a permission.** The app keeps working without that part and shows a card asking again. It never closes itself in protest.
- **Android closes the app to free memory.** Nothing is lost, because every change was written to the database at once. There is no "Save" button for a to-do.
- **The phone restarts.** Android forgets all alarms of all apps at a restart. The `BOOT_COMPLETED` line in the manifest is the reason yours come back.

## Try it yourself

1. **Easy.** Open `strings.xml` and change `share_target` to your own words. Install the app, share any Google Sheet, and find your text in the share list.
2. **Medium.** Add a line `Log.d("Study", "process started")` to [`FocusApplication.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/FocusApplication.kt) and one to `onCreate` in [`MainActivity.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/MainActivity.kt). Set a reminder for two minutes from now and swipe the app away. In Logcat, find out which of the two lines appears when the reminder comes. Explain why.
3. **Hard.** Draw the path of "Buy milk" again, but for a *reminder*. Start at `save(reminder: Reminder)` in [`MainViewModel.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/MainViewModel.kt) and stop when Android has been told about it. How many files do you pass?

## Check yourself

<details><summary>Why does a rotated phone not lose the data on the screen?</summary>

The Activity is destroyed and created again, but the ViewModel survives and still holds the current lists. Small things such as the chosen tab are kept with `rememberSaveable`. And the real data was in the database all along.

</details>

<details><summary>What is the difference between an Activity and a Service?</summary>

An Activity has a window for the user. A Service has no window and does work that should go on without one, such as ringing an alarm. Important for interviews: a Service does not automatically run on another thread. It runs on the main thread unless you move the work yourself.

</details>

<details><summary>What does <code>exported="false"</code> protect you from?</summary>

Other apps on the phone starting that component with data of their choice. The rule: closed by default, open only when somebody outside really has to come in.

</details>

<details><summary>Why is slow work in <code>Application.onCreate</code> a bad idea?</summary>

It runs before everything else, on the main thread, every time the process starts. The user sees an empty screen for that long, and a receiver that should only ring a bell waits as well.

</details>

<details><summary>Interview: "Explain the architecture of an app you built" in five sentences.</summary>

Try this shape: what it does; the layers (screens in Compose, one ViewModel, Room as the only source of truth); how data moves (events down, Flow up); how it reaches outside the app (alarms, services, Drive); and one hard problem you solved, such as reminders that survive a force stop. Then stop talking and let them ask.

</details>

[← Previous](../job-hunter/07-tests-and-shipping.md) · [All chapters](../README.md) · [Next →](02-data.md)
