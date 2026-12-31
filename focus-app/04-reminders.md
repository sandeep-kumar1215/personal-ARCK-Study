[← Previous](03-screens.md) · [All chapters](../README.md) · [Next →](05-focus-mode.md)

# 4. Reminders that survive a closed app

Setting an alarm takes one line of code. Making sure that it still rings after the phone was restarted, cleaned and put to sleep takes a whole chapter.

> [!NOTE]
> **You will learn**
> - how Android wakes a closed app at an exact time
> - why "every day at 7" is harder than adding 24 hours
> - what a force stop does, and how the app comes back from it
> - the difference between "at least once" and "at most once"
>
> **Read it with the code open.** About 25 minutes. This is the most important chapter about FocusApp.

## The problem

This really happened. Version 1.3.1 worked in every test. Then a real person set a focus session and a reminder on a real phone, closed the app, and cleared it in the phone's cleaner. The time came. Nothing rang. The phone also stayed silent, because the end of the focus session never came either.

"I set an alarm and it did not ring" is the worst bug that such an app can have. People stop trusting it after the first time, and they are right.

The cause was found by repeating it on an emulator. Swiping the app away did no harm. A **force stop** did: Android then throws away every alarm the app has set. Many phone cleaners do a force stop.

## How a reminder travels

```mermaid
sequenceDiagram
  participant U as You
  participant S as ReminderScheduler
  participant A as AlarmManager (Android)
  participant R as ReminderReceiver
  U->>S: "Submit form, 6 PM"
  S->>A: wake me at 6 PM with this message
  Note over S,A: the app may be closed now
  A->>R: it is 6 PM
  R->>U: notification or ringing alarm
  R->>S: set the next one, if it repeats
```

`AlarmManager` is a part of Android and does not belong to your app. You leave a note there, like asking the hostel reception for a wake-up call. You can sleep, the reception does not.

## Leaving the note

**[`Reminders.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Reminders.kt#L26-L41)** · lines 26–41

```kotlin
fun setExact(context: Context, at: Long, intent: PendingIntent) {
    val manager = manager(context)
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.S || manager.canScheduleExactAlarms()) {
        manager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, at, intent)
    } else {
        manager.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, at, intent)
    }
}

/** For alarms: shown in the phone's status bar, and never delayed by battery saving. */
fun setAlarmClock(context: Context, at: Long, intent: PendingIntent) {
    val manager = manager(context)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S && !manager.canScheduleExactAlarms()) return setExact(context, at, intent)
    val open = PendingIntent.getActivity(context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE)
    manager.setAlarmClock(AlarmManager.AlarmClockInfo(at, open), intent)
}
```

`setExactAndAllowWhileIdle` has a long name because Android is strict. When a phone lies unused, it goes into a deep sleep called **Doze**, in which normal alarms are collected and delivered later in a bundle. This function says: exactly at this time, even in Doze.

Exact alarms cost battery, so from Android 12 the user can forbid them. If it is forbidden, the `else` branch uses the less exact version. Late is better than never, and much better than a crash with a `SecurityException`.

`setAlarmClock` is stronger still. It is meant for real alarm clocks. Android shows the alarm symbol in the status bar and does not delay it.

## How two alarms stay two alarms

**[`Reminders.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Reminders.kt#L110-L117)** · lines 110–117

```kotlin
private fun intent(context: Context, id: Long, lead: Int): PendingIntent =
    PendingIntent.getBroadcast(context, 0, broadcast(context, id, lead), PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE)

private fun broadcast(context: Context, id: Long, lead: Int): Intent = Intent(context, ReminderReceiver::class.java)
    .setData(Uri.parse("focusapp://reminder/$id/$lead"))
    .putExtra(EXTRA_ID, id)
    .putExtra(EXTRA_LEAD, lead)
    .addFlags(Intent.FLAG_INCLUDE_STOPPED_PACKAGES)
```

A **PendingIntent** is a message in a sealed envelope that you give to somebody else to send later, in your name. Now the trap: Android compares envelopes to decide whether two are the same, and it ignores the extras (`putExtra`) in this comparison. If the envelopes for reminder 5 and reminder 6 differed only in their extras, the second would *replace* the first. One of your reminders would disappear with no error at all.

`setData(Uri.parse("focusapp://reminder/$id/$lead"))` solves it, because the data is part of the comparison. Nobody ever opens this address. It is only there to make each envelope different, and even each early notice of the same reminder.

`FLAG_IMMUTABLE` means that whoever holds the envelope cannot change what is inside.

## Every day at seven

**[`Reminders.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Reminders.kt#L60-L67)** · lines 60–67

```kotlin
/** The next time a repeating reminder is due after [now], keeping the same clock time across DST changes. */
fun next(at: Long, repeat: Repeat, now: Long, zone: ZoneId = ZoneId.systemDefault(), days: List<Int> = emptyList()): Long? {
    if (repeat == Repeat.NONE) return null
    val step = if (repeat == Repeat.WEEKLY) 7L else 1L
    var time = Instant.ofEpochMilli(at).atZone(zone)
    do { time = time.plusDays(step) } while (time.toInstant().toEpochMilli() <= now || !allowed(time.dayOfWeek, repeat, days))
    return time.toInstant().toEpochMilli()
}
```

Why not `at + 24 * 60 * 60 * 1000`? Because not every day has 24 hours. In countries with daylight saving time, one day in spring has 23 hours and one in autumn has 25. After the change, "every day at 7" would ring at 8. `plusDays(1)` on a date *with a time zone* keeps the clock time and lets the library do the hard part.

The `do ... while` loop handles two more cases: days that were missed because the phone was off (`<= now`), and days that are not allowed, such as Saturday for "Monday to Friday".

Look at the parameters again: `now` and `zone` come from outside. The function never asks for the current time. So a test can say "pretend it is 9 March in New York" and check the answer.

## The moment itself

**[`Reminders.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Reminders.kt#L120-L146)** · lines 120–124, 126–146

```kotlin
class ReminderReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) = goAsync {
        val vibrates = Keeper.alone { deliver(context, intent.getLongExtra(ReminderScheduler.EXTRA_ID, 0), intent.getIntExtra(ReminderScheduler.EXTRA_LEAD, 0)) }
        if (vibrates) delay(Buzz.LONG_MS) // stays awake until the phone has finished vibrating
    }
// ...
    private suspend fun deliver(context: Context, id: Long, lead: Int): Boolean {
        val dao = AppDatabase.dao(context)
        val reminder = dao.reminder(id) ?: return false
        if (reminder.done || lead > 0 && lead !in reminder.leads) return false
        if (lead > 0) {
            Notifications.reminder(context, reminder, lead)
            return reminder.vibrate
        }
        // Already delivered and moved on to its next day.
        if (reminder.at > System.currentTimeMillis() + EARLY_MS) return false
        announce(context, reminder)
        if (Health.arrived(context, id)) {
            dao.delete(reminder)
            return reminder.vibrate
        }
        val next = ReminderTimes.next(reminder.at, reminder.repeat, System.currentTimeMillis(), days = reminder.days)
        val updated = if (next == null) reminder.copy(done = true) else reminder.copy(at = next)
        dao.save(updated)
        ReminderScheduler.schedule(context, updated)
        return reminder.vibrate
    }
```

Android gives a receiver a few seconds and may then end the process. Database work needs a background thread, and as soon as `onReceive` returns, Android thinks you are finished. `goAsync` (a small helper in [`Notifications.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/Notifications.kt)) tells Android "wait, I will say when I am done". It has a `finally` block so that it says so even after an error.

Then follow `deliver` line by line. It is full of doubt, and this is a good thing:

1. The reminder may have been deleted since: `?: return false`.
2. It may be finished already, or this early notice was removed.
3. It may have been delivered already and moved to its next day.
4. Only then does it announce, calculate the next time, save, and schedule.

### At least once

The order in step 4 is a real design decision. What if the process dies exactly between "announce" and "save"?

- *Announce first* (as here): the reminder is still open in the database. On the next start it is delivered again. You see it **twice**.
- *Save first*: the database says it was delivered, but you never saw it. It is **lost**.

These are called **at least once** and **at most once**. For a reminder, twice is slightly annoying and never is a disaster. For a payment you would think the other way round. Large systems such as message queues have exactly the same choice, and interviewers like to ask about it.

## Coming back from the dead

**[`Keeper.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Keeper.kt#L22-L46)** · lines 22–46

```kotlin
object Keeper {
    private val lock = Mutex()

    /** Delivering a reminder and setting the alarms again must not overlap, or one could come twice. */
    suspend fun <T> alone(work: suspend () -> T): T = lock.withLock { work() }

    /** Safe to call at any time and as often as needed. */
    suspend fun rearm(context: Context) = alone {
        val open = AppDatabase.dao(context).openReminders()
        Health.notice(context, open)
        open.forEach { ReminderScheduler.schedule(context, it) }
        EventScheduler.scheduleAll(context)
        FocusEngine.resume(context)
    }

    fun rearmSoon(context: Context) {
        CoroutineScope(Dispatchers.IO).launch {
            try {
                rearm(context)
            } catch (e: Exception) { // the app itself must still open
                Log.e("FocusKeeper", "Could not set the reminders again", e)
            }
        }
    }
}
```

`rearm` reads all open reminders and sets them again. It is **idempotent**: calling it once or ten times gives the same result, because `schedule` first cancels and then sets. That is a very valuable property. You do not need to know whether the alarms are still there. You set them, and it is right.

The `Mutex` (a lock where only one coroutine may pass at a time) prevents a subtle error. Without it, `rearm` could read "due at 6:00" at the same moment as the receiver is delivering it, and then schedule it a second time.

But who calls it if the app was force stopped? Four doors:

**[`Keeper.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Keeper.kt#L53-L57)** · lines 53–57

```kotlin
class WakeService : ConditionProviderService() {
    override fun onConnected() = Keeper.rearmSoon(applicationContext)
    override fun onSubscribe(conditionId: Uri) = Unit
    override fun onUnsubscribe(conditionId: Uri) = Unit
}
```

- the user opens the app,
- the phone restarts, or the clock or the app version changes (`RescheduleReceiver`),
- any other alarm or event starts the process, because `FocusApplication` calls `rearmSoon`,
- and `WakeService`. Android itself keeps this kind of service connected for apps that have Do Not Disturb access, and connects it again about ten seconds after the app was closed, even by a force stop.

The service does nothing except exist. Being started is its whole purpose. A normal background service would not come back after a force stop, and would need a permanent notification.

> [!IMPORTANT]
> Look for a part of the system that already does what you need. Here, one small class with three short functions replaced a permanent background service.

## An alarm that really rings

A notification makes one sound. An alarm rings until you stop it. That needs a **foreground service**: work that Android does not end, in exchange for a notification the user can always see.

**[`AlarmService.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/AlarmService.kt#L64-L94)** · lines 64–94

```kotlin
private fun ring(alarm: Ringing) {
    current.value?.let { Notifications.missedAlarm(this, it.id, it.title, it.at) }
    silence()
    current.value = alarm
    ServiceCompat.startForeground(
        this, NOTIFICATION_ID, Notifications.ringing(this, alarm),
        if (Build.VERSION.SDK_INT >= 34) ServiceInfo.FOREGROUND_SERVICE_TYPE_SYSTEM_EXEMPTED else 0,
    )
    wakeLock = getSystemService(PowerManager::class.java)
        .newWakeLock(PowerManager.PARTIAL_WAKE_LOCK, "focusapp:alarm").apply { acquire(RING_FOR_MS + 10_000) }

    // During a phone call the alarm only vibrates, so it does not blare into the user's ear.
    val inCall = audio.mode == AudioManager.MODE_IN_CALL || audio.mode == AudioManager.MODE_IN_COMMUNICATION
    val sound = Sounds.uri(this, alarm.sound, alarm = true)
    if (sound != null && !inCall) {
        audio.requestAudioFocus(focus)
        ringtone = RingtoneManager.getRingtone(this, sound)?.apply {
            audioAttributes = ALARM_AUDIO
            isLooping = true
            play()
        }
    }
    if (alarm.vibrate || inCall) @Suppress("DEPRECATION") {
        vibrator.vibrate(VibrationEffect.createWaveform(Buzz.ALARM, 0), ALARM_AUDIO)
    }
    timeout = scope.launch {
        delay(RING_FOR_MS)
        Notifications.missedAlarm(this@AlarmService, alarm.id, alarm.title, alarm.at)
        stopSelf()
    }
}
```

- `startForeground` comes almost first. After `startForegroundService` you have only a few seconds to call it, otherwise Android stops the app.
- The **wake lock** keeps the processor awake. It has a time limit of ringing time plus ten seconds. A wake lock without a limit that is forgotten once will empty the battery overnight.
- `inCall`: if you are on the phone, the alarm only vibrates. Somebody thought about what it is like to have an alarm at full volume in your ear.
- After five minutes it gives up and leaves a "missed" notification. An alarm in an empty room should not ring for hours.
- If a second alarm starts while the first is ringing, the first line reports the first one as missed instead of letting it vanish.

## Why it is built this way

- **AlarmManager and not WorkManager.** WorkManager is for work that has to be done *some time*, such as a backup. Android may move it by minutes or hours. For "6 PM sharp" it is the wrong tool. The app uses both, each for its own job.
- **The database is the truth, alarms are a copy.** At any time all alarms can be thrown away and built again from the table. Whenever you have the same fact in two places, decide which one is the original.
- **Honesty towards the user.** [`Health.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Health.kt) checks what this phone allows and explains it in plain words, with a test reminder that you can try. Some phone makers have an own "Autostart" switch that no app can read or change. The code cannot fix that, so it tells you.

## When things go wrong

| What happens | What the code does |
|---|---|
| Phone was off at 6 PM | Delivers right after the start, because the time is set to "now plus one second" |
| An *alarm* was missed by more than 5 minutes | Reports it, instead of ringing at a random moment |
| Android refuses to let the service start | Catches the error and sends a normal notification |
| Exact alarms are forbidden | Uses the less exact kind, and the check screen shows it |
| The user travels to another time zone | A gap: the reminder keeps its *moment*, not its clock time |

The last row is honest work for you. A reminder is stored as milliseconds, so "7 AM in Delhi" becomes 1:30 AM in London. Birthdays do not have this problem, because they are stored as a day.

## Try it yourself

1. **Easy.** Change `SNOOZE_MINUTES` in [`AlarmService.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/AlarmService.kt) to 5. The text on the button changes too. Find out why, without searching for "Snooze 10".
2. **Medium.** Write a unit test for `ReminderTimes.next` with `Repeat.WEEKLY`. Start on Monday at 9:00, set `now` to the Wednesday two weeks later, and work out the answer on paper *before* you run it.
3. **Hard.** Add `Repeat.MONTHLY`. What should happen on the 31st in a month with 30 days? Decide, write the decision as a comment, then a test, then the code. Watch out: if you repeat `plusMonths(1)` from the *last* date, 31 January becomes 28 February and then 28 March.

## Check yourself

<details><summary>Why are the alarms gone after a phone restart?</summary>

AlarmManager keeps them only while the phone runs. The app has to listen for `BOOT_COMPLETED` and set them again from its own database.

</details>

<details><summary>Two reminders were saved, but only the second one rings. What do you suspect first?</summary>

Their PendingIntents are equal, so the second replaced the first. Extras do not count in the comparison. The action, the data, the type, the class or the request code has to be different.

</details>

<details><summary>What does idempotent mean, and where does it help here?</summary>

Doing something several times has the same result as doing it once. `rearm` can be called from four places without checking whether somebody else has already done it.

</details>

<details><summary>Why does a wake lock get a time limit?</summary>

If the code that releases it never runs, for example because of a crash or a mistake, the phone could never sleep again. The limit is the safety net.

</details>

<details><summary>Interview: "At least once or at most once: which one would you choose for sending an SMS with a one-time code?"</summary>

At least once is usually right: a second SMS does little harm, a missing one stops the login. But make the receiver safe against repeats: both messages should carry the same code. For taking money you would combine "at least once" with an idempotency key, so that the second attempt is recognised and ignored.

</details>

[← Previous](03-screens.md) · [All chapters](../README.md) · [Next →](05-focus-mode.md)
