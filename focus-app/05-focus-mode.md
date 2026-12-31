[← Previous](04-reminders.md) · [All chapters](../README.md) · [Next →](06-backup-and-google.md)

# 5. Focus mode: making a phone be quiet

One button silences a phone, filters calls and closes the door to Instagram. Behind it are three separate Android systems, and each has a different idea of what an app is allowed to do.

> [!NOTE]
> **You will learn**
> - how one "engine" keeps three systems in step
> - how an app may answer a phone call before the phone rings
> - how to see which app is open, and how to cover it
> - how to think about safety when your app can block a phone
>
> **Read it with the code open.** About 25 minutes.

## The problem

Try to list what "do not disturb me for 45 minutes" really means:

- No sounds from other apps, but your own alarm must still ring.
- No calls, except from the three people you chose.
- But what if somebody has an accident and calls from an unknown number?
- Instagram must not open. The phone app must *always* open.
- And at the end everything has to go back to normal, even if the app has been killed in the meantime.

The last two are the serious ones. A to-do app with a bug is annoying. An app that blocks calls and has a bug can be dangerous. You will see this thought in nearly every file of this chapter.

## One engine, three systems

```mermaid
flowchart TD
  B["Lock in, 45 min"] --> E["FocusEngine.start"]
  E --> D[("FocusSession row")]
  E --> A["Alarm for the end"]
  E --> Q["QuietMode: silence"]
  E --> G["FocusGuardService: apps"]
  C["Incoming call"] --> S["FocusCallScreeningService"]
  S -- "session open?" --> D
```

**[`FocusEngine.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/FocusEngine.kt#L14-L31)** · lines 14–31

```kotlin
object FocusEngine {
    suspend fun start(context: Context, minutes: Int, task: String) {
        val dao = AppDatabase.dao(context)
        val now = System.currentTimeMillis()
        dao.closeSessions(now)
        val end = now + minutes * 60_000L
        dao.insert(FocusSession(task = task, startedAt = now, plannedEnd = end))
        Alarms.setExact(context, end, endIntent(context))
        QuietMode.turnOn(context, end)
        FocusGuardService.start(context)
    }

    suspend fun stop(context: Context) {
        AppDatabase.dao(context).closeSessions(System.currentTimeMillis())
        Alarms.cancel(context, endIntent(context))
        QuietMode.turnOff(context)
        FocusGuardService.stop(context)
    }
```

`start` writes the session into the database *first* and only then switches things on. `stop` does the same in reverse. Everything else in the app can now ask one simple question: is there an open session in the table? The call service in the diagram is not started by the engine at all. When a call comes, it looks into the table itself.

This is worth copying. When several parts have to agree, do not let them send messages to each other. Let them all read the same row.

**[`FocusEngine.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/FocusEngine.kt#L40-L50)** · lines 40–50

```kotlin
/** Restores or finishes a session after a restart, an update or a clock change. */
suspend fun resume(context: Context) {
    val session = AppDatabase.dao(context).openSession() ?: return QuietMode.turnOff(context)
    if (session.plannedEnd <= System.currentTimeMillis()) {
        finish(context, session)
    } else {
        Alarms.setExact(context, session.plannedEnd, endIntent(context))
        QuietMode.turnOn(context, session.plannedEnd)
        FocusGuardService.start(context)
    }
}
```

`resume` is called whenever the process starts. It has three possible answers: no session, so make sure that silence is off; the time is over, so finish properly; the time is still running, so switch everything on again. A phone restart in the middle of a session changes nothing for the user.

## Silence that ends by itself

Android has one Do Not Disturb setting for the whole phone. If your app switched it on and off directly, it would overwrite what the user had chosen. So the app adds its *own rule* instead:

**[`QuietMode.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/QuietMode.kt#L39-L59)** · lines 39–59

```kotlin
fun turnOn(context: Context, until: Long): Boolean {
    if (!canSilence(context)) return false
    // When this app screens calls, let the ones it approves ring. Otherwise silence every call.
    val callers = if (canScreenCalls(context)) ZenPolicy.PEOPLE_TYPE_ANYONE else ZenPolicy.PEOPLE_TYPE_NONE
    val policy = ZenPolicy.Builder()
        .disallowAllSounds()
        .allowAlarms(true)
        .allowMedia(true)
        .allowCalls(callers)
        .hideAllVisualEffects()
        .build()
    val rule = AutomaticZenRule(
        context.getString(R.string.focus_rule_name),
        // Android only keeps the time itself for a rule that has a service and no settings screen.
        ComponentName(context, WakeService::class.java),
        null,
        endsBySelf(until),
        policy,
        NotificationManager.INTERRUPTION_FILTER_PRIORITY,
        true,
    )
```

Read the policy as a sentence: no sounds, except alarms and media, and calls according to `callers`. That one is interesting. If FocusApp is allowed to check calls itself, the silence rule lets *all* calls through, because the app filters them. If it is not allowed, the rule blocks all of them. Two filters in a row must know about each other, otherwise the first one stops the call that the second one wanted to allow.

Now the question from the list above: what if the app dies while the phone is silent? In an earlier version the phone stayed silent. Think about what that means: a phone that nobody can call, and an owner who does not know it.

**[`QuietMode.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/QuietMode.kt#L87-L96)** · lines 87–96

```kotlin
/** Kept free of Android classes so it can be unit tested. */
object QuietTimes {
    /** Android's own form for a daily schedule, limited to the day of [from]. It works in whole minutes. */
    fun schedule(from: Long, until: Long, zone: ZoneId = ZoneId.systemDefault()): String {
        val start = Instant.ofEpochMilli(from).atZone(zone)
        val end = Instant.ofEpochMilli(until + 59_999).atZone(zone)
        val day = start.dayOfWeek.value % 7 + 1 // Calendar's numbering, where Sunday is 1
        return "condition://android/schedule?days=$day&start=${start.hour}.${start.minute}&end=${end.hour}.${end.minute}&exitAtAlarm=false"
    }
}
```

The answer is to give the end time *to Android*. The rule carries a small schedule, "Sunday from 9:05 to 9:31". Even if FocusApp is dead or deleted from memory, Android ends the silence by itself.

`until + 59_999` rounds up to the next full minute, because the schedule knows only minutes. If the session ends at 9:30:40, silence until 9:30 would let 40 seconds of noise into your focus. And `dayOfWeek.value % 7 + 1` translates between two ways of counting: in one, Monday is 1, in the other, Sunday is 1. Such small translations deserve a test, and it has one in [`ReliabilityTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/ReliabilityTest.kt).

> [!TIP]
> Whenever your code switches something on, ask: "Who switches it off if I die now?" Hand the ending to somebody who will survive you.

## Answering before the phone rings

An app can become the **call screening app** of a phone. Android then asks it about every incoming call, before the first ring.

**[`FocusCallScreeningService.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/FocusCallScreeningService.kt#L16-L46)** · lines 16–46

```kotlin
override fun onScreenCall(details: Call.Details) {
    if (details.callDirection != Call.Details.DIRECTION_INCOMING) return
    val caller = details.handle?.schemeSpecificPart.orEmpty()
    scope.launch {
        // If anything goes wrong the call rings: a missed emergency is worse than an interruption.
        val block = try {
            shouldBlock(caller)
        } catch (e: Exception) {
            Log.e("FocusCalls", "Could not check the caller, letting the call ring", e)
            false
        }
        respondToCall(
            details,
            CallResponse.Builder()
                .setDisallowCall(block)
                .setRejectCall(block)
                .setSkipNotification(block)
                .build(),
        )
    }
}

private suspend fun shouldBlock(caller: String): Boolean {
    val dao = AppDatabase.dao(this)
    val now = System.currentTimeMillis()
    val session = dao.openSession()?.takeIf { it.plannedEnd > now } ?: return false
    val recent = dao.blockedSince(now - CallRules.REPEAT_WINDOW_MS).map { it.number }
    if (CallRules.shouldRing(caller, dao.allowedNumbersNow().map { it.number }, recent)) return false
    dao.insert(BlockedCall(sessionId = session.id, number = caller, at = now))
    return true
}
```

The most important line is `false` in the `catch` block, and the comment above it says why: *a missed emergency is worse than an interruption*. If the database cannot be read, the phone rings. This is called **fail open**: when in doubt, let it through. A door in a cinema works like that during a fire.

The opposite is **fail closed**: when in doubt, refuse. A bank vault, a login. Neither is always right. You have to decide it for each case, and it is a decision about *people*, not about code.

Android does not wait forever for the answer. After about five seconds it lets the call ring. So this function may do nothing slow, such as asking a server.

Who gets through?

**[`CallRules.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/CallRules.kt#L8-L22)** · lines 8–22

```kotlin
private fun digits(number: String) = number.filter(Char::isDigit).trimStart('0')

/** True for the same line written differently, such as "+91 98765 43210" and "098765 43210". */
fun sameNumber(a: String, b: String): Boolean {
    val x = digits(a)
    val y = digits(b)
    if (x.isEmpty() || y.isEmpty()) return false
    if (x == y) return true
    val (short, long) = if (x.length < y.length) x to y else y to x
    return short.length >= MIN_SUFFIX && long.endsWith(short)
}

/** [recentBlocked] holds the numbers blocked within the last [REPEAT_WINDOW_MS]. */
fun shouldRing(caller: String, allowed: List<String>, recentBlocked: List<String>): Boolean =
    allowed.any { sameNumber(it, caller) } || recentBlocked.any { sameNumber(it, caller) }
```

`recentBlocked` is the answer to the accident question. If the same number calls a second time within 3 minutes, it rings. An advertising call rarely tries twice in a row. Somebody in trouble does.

`sameNumber` solves a problem that is very Indian and very common: `+91 98765 43210`, `098765 43210` and `9876543210` are the same person. The code keeps only the digits, removes zeros at the front, and asks whether the longer one *ends with* the shorter one.

Why `MIN_SUFFIX = 7`? Without a minimum, the short number `100` would match everybody whose number ends in 100. And there is an empty text: a hidden caller has no number, so both sides are empty. The code says false, otherwise every hidden caller would match every other hidden caller.

## Which app is open?

**[`FocusGuardService.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/FocusGuardService.kt#L58-L85)** · lines 58–85

```kotlin
private suspend fun watch() {
    val end = withContext(Dispatchers.IO) { AppDatabase.dao(this@FocusGuardService).openSession()?.plannedEnd } ?: return stopSelf()
    val essential = withContext(Dispatchers.IO) { AppBlock.essential(this@FocusGuardService) }
    val homes = withContext(Dispatchers.IO) { AppBlock.homes(this@FocusGuardService) }
    val usage = getSystemService(UsageStatsManager::class.java)
    val power = getSystemService(PowerManager::class.java)
    val hasIcon = mutableMapOf<String, Boolean>()
    var open: String? = null
    var since = System.currentTimeMillis() - LOOK_BACK_MS

    while (System.currentTimeMillis() < end && AppBlock.isReady(this)) {
        if (power.isInteractive) {
            val now = System.currentTimeMillis()
            val latest = withContext(Dispatchers.IO) { lastOpened(usage, since, now) }
            if (latest != null) open = latest
            since = now - OVERLAP_MS // Android can record an app a moment late
            val app = open
            val icon = app != null && hasIcon.getOrPut(app) { packageManager.getLaunchIntentForPackage(app) != null }
            when {
                app != null && AppRules.blocks(app, icon, essential, AppBlock.allowed(this)) -> block(app, end)
                // The message stays over the home screen until it is read, but never over a call, an alarm or an allowed app.
                app !in homes && app !in PERMISSION_PROMPTS -> uncover()
            }
        }
        delay(CHECK_EVERY_MS)
    }
    stopSelf()
}
```

Android does not tell an app "Instagram was opened just now". It only offers a diary of events, and only if the user has given **usage access**. So the service looks into this diary twice a second. Asking again and again like this is called **polling**.

Polling is often called bad style, and with reason: it costs battery. Look at what limits the damage:

- The service exists only during a focus session.
- `power.isInteractive`: when the screen is off, it does not look.
- It ends as soon as the time is over or a permission is taken away.
- The expensive question "does this app have an icon?" is asked once per app and then remembered in `hasIcon`. This is a **cache**.
- `since = now - OVERLAP_MS`: it always looks back a little further than necessary, because Android sometimes writes an event a moment late.

What should be blocked is decided by one tiny, pure function:

**[`AppBlock.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/AppBlock.kt#L17-L21)** · lines 17–21

```kotlin
object AppRules {
    /** Only apps with an icon can be blocked, so permission prompts, keyboards and other system screens always work. */
    fun blocks(app: String?, hasIcon: Boolean, essential: Set<String>, allowed: Set<String>): Boolean =
        app != null && hasIcon && app !in essential && app !in allowed
}
```

`hasIcon` is a clever filter. Only apps with an icon on the home screen can be blocked. The keyboard, permission windows and other parts of the system have none, so they always work.

## The user must always have a way out

**[`AppBlock.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/AppBlock.kt#L67-L88)** · lines 67–88

```kotlin
/** Never blocked: calling, emergencies, alarms, settings and the home screen. The user must always have a way out. */
fun essential(context: Context): Set<String> {
    val telecom = context.getSystemService(TelecomManager::class.java)
    val builtIn = listOf(
        Intent(Settings.ACTION_SETTINGS),
        Intent(AlarmClock.ACTION_SHOW_ALARMS),
        Intent(Intent.ACTION_DIAL),
        Intent.makeMainSelectorActivity(Intent.ACTION_MAIN, Intent.CATEGORY_APP_CONTACTS),
        Intent(Intent.ACTION_OPEN_DOCUMENT).setType("*/*").addCategory(Intent.CATEGORY_OPENABLE),
    ).flatMap { context.packageManager.queryIntentActivities(it, 0) }
        .map { it.activityInfo.applicationInfo }
        .filter { it.flags and ApplicationInfo.FLAG_SYSTEM != 0 }
        .map { it.packageName }
    return buildSet {
        add(context.packageName)
        addAll(homes(context))
        addAll(builtIn)
        listOfNotNull(telecom?.defaultDialerPackage, telecom?.systemDialerPackage).forEach(::add)
        add("com.android.emergency")
        add("com.google.android.apps.safetyhub")
    }
}
```

This list is never blocked, whatever the user has chosen: the phone app, contacts, clock, settings, the file picker, emergency apps and the home screen. It asks the phone which apps do these jobs instead of writing down fixed names, because on every brand the phone app has a different name.

There is one more safety check: `FLAG_SYSTEM`. Only apps that came with the phone count as built in. Otherwise any downloaded app could claim "I can make calls" and would never be blocked.

## Why it is built this way

- **An allow list, not a block list.** You choose what may open; everything else is closed. With a block list you would have to know every distraction before it is invented.
- **Usage access and "display over other apps", not an accessibility service.** An accessibility service would react at once and need no polling. But it can also read everything on the screen, including messages and passwords. The app asks for the smaller permission and accepts the cost. This is called **least privilege**.
- **Decisions are separate from Android.** `CallRules` and `AppRules` have no Android import. Rules about emergencies are exactly what you want to test a hundred times without a phone.

## When things go wrong

- **The app is killed for good during a session.** Silence ends by itself. There is a known side effect: the rule is a weekly schedule, so if FocusApp *never* runs again, the same minutes could be silent once more a week later. `turnOff` removes the schedule as soon as the app runs again.
- **Android refuses to start the service.** `start` catches it and writes it to the log. The session goes on without app blocking.
- **The phone was restarted.** Blocking comes back with Android's start-up signal. Until then, apps can be opened.
- **Two different people whose numbers end the same way.** With seven equal digits at the end and no country code, they would be treated as one. It is unlikely, and the harm is small: one call too many rings.

## Try it yourself

1. **Easy.** Change `REPEAT_WINDOW_MS` in [`CallRules.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/CallRules.kt) to 5 minutes. The text on the Focus screen still says 3. Find it, and make sure that the two can never disagree again.
2. **Medium.** Add an assertion to [`RulesTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/RulesTest.kt): `CallRules.sameNumber("1234567", "9991234567")`. Think first: true or false? Is this the behaviour you want?
3. **Hard.** Add a five minute break to a session: silence and blocking are off, then come back by themselves. What do you store in the table, so that a phone restart during the break also works?

## Check yourself

<details><summary>What does "fail open" mean, and where is it wrong?</summary>

When a check itself fails, the request is allowed. It is right for calls, because a missed emergency is the greater harm. It is wrong for a login or a payment, where the check failing must mean "no".

</details>

<details><summary>Why does the app create its own silence rule?</summary>

So that the user's own Do Not Disturb settings stay untouched. When focus ends, only the app's rule is switched off, and everything the user had set before is still there.

</details>

<details><summary>What makes the polling loop acceptable here?</summary>

It runs only during a session the user started, only while the screen is on, twice a second, and it stops by itself. The alternative would need a much more powerful permission.

</details>

<details><summary>How do the engine, the call service and the guard service agree that focus is running?</summary>

They do not talk to each other. All of them read the open `FocusSession` row from the database. One truth, many readers.

</details>

<details><summary>Interview: "What does least privilege mean? Give an example from your work."</summary>

Ask only for the access that the job needs. Example: to know which app is open, usage access is enough. An accessibility service would have been easier to program, but it could read every message on the screen. The second example is the contact picker, which hands over one chosen contact without any permission for the whole address book.

</details>

[← Previous](04-reminders.md) · [All chapters](../README.md) · [Next →](06-backup-and-google.md)
