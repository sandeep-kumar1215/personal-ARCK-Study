[← Previous](focus-app/07-tests-and-release.md) · [All chapters](README.md)

# What makes an app production ready

A project works when you show it. A product works when you are asleep.

> [!NOTE]
> **You will learn**
> - ten habits that appear in both apps, though one is a website and the other lives on a phone
> - what is still missing in each, said openly
> - eleven real tasks, sorted from easy to hard, that would make these apps better
> - how to talk about a project in an interview
>
> About 20 minutes.

You have seen two very different programs. One has a server, users and a database with 30 tables. The other has no server at all. Look a second time, and you find the same thoughts in both. These thoughts are what "experience" means. They stay useful when Java, Kotlin and Spring are long forgotten.

```mermaid
flowchart LR
  A["It works on my laptop"] --> B["It survives bad input"]
  B --> C["It survives a crash"]
  C --> D["It protects its users"]
  D --> E["It tells you when it is ill"]
  E --> F["You dare to change it"]
```

## Ten habits, seen twice

| Habit | Job Hunter | FocusApp |
|---|---|---|
| **1. One source of truth** | Pages read the database and never a job site | Alarms are only a copy; the table is the original |
| **2. Do not trust input** | At most 200 rows per page, whatever is asked | A shared text is accepted only if it holds a Google link |
| **3. Put a limit on everything** | 20 MB and 45 seconds for each web call | A wake lock ends by itself, an alarm stops after 5 minutes |
| **4. One failure stays one failure** | The `try` is inside the loop over the sources | If an alarm cannot ring, a notification comes instead |
| **5. Make it safe to repeat** | Start-up steps can run at every start | `rearm` can be called from anywhere, at any time |
| **6. Think about two at once** | `compareAndSet` lets only one refresh run | A `Mutex` keeps delivering and rearming apart |
| **7. Old data must survive** | New columns come with a default value | Migrations, and backups that older versions wrote |
| **8. Take the smallest right** | The container does not run as root | A hidden Drive folder, not the whole Drive |
| **9. Choose how to fail** | Unknown address: closed | Unclear call: let it ring |
| **10. Say it when you are ill** | Seven health checks every morning | A check screen with a test reminder |

Three of them deserve a closer look.

### Habit 5: make it safe to repeat

You press "Pay", the page hangs, and you press again. Did you pay twice? In a real system nobody can be sure that something happened exactly once. Networks lose answers, processes die, users are impatient. So you build steps that may be repeated.

**[`Keeper.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Keeper.kt#L28-L35)** · lines 28–35

```kotlin
/** Safe to call at any time and as often as needed. */
suspend fun rearm(context: Context) = alone {
    val open = AppDatabase.dao(context).openReminders()
    Health.notice(context, open)
    open.forEach { ReminderScheduler.schedule(context, it) }
    EventScheduler.scheduleAll(context)
    FocusEngine.resume(context)
}
```

The method does not ask "are the alarms still there?". It sets them all, and setting an alarm again replaces the old one. In Job Hunter, [`SavedHiddenMigration.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/SavedHiddenMigration.java) works the same way: when no old row is left, it changes nothing. Whenever you write something that runs at start-up or after an error, ask: what happens if this runs twice?

### Habit 6: think about two at once

**[`RefreshService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/RefreshService.java#L214-L238)** · lines 214–238

```java
private boolean inBackground(Runnable work, boolean lightBacklogSearch) {
    if (!running.compareAndSet(false, true)) return false;
    backlogSearchRunning = lightBacklogSearch;
    try {
        worker.submit(() -> {
            try {
                work.run();
            } catch (RuntimeException e) {
                log.error("Refresh failed", e);
            } finally {
                current = "";
                lastFinished = Instant.now();
                backlogSearchRunning = false;
                running.set(false);
                startWaitingRefresh();
            }
        });
    } catch (RejectedExecutionException e) {
        // the app is stopping (stop() shut the worker down): nothing runs any more
        backlogSearchRunning = false;
        running.set(false);
        return false;
    }
    return true;
}
```

"Look, then act" is safe when you are alone. On a server you never are. Two people press the same button, two threads read the same number. The three tools are: do both in one step that cannot be split (as here), take a lock, or let the database refuse with a unique index. Both apps use more than one of them.

### Habit 9: choose how to fail

Something you need does not answer. Do you let people in or keep them out?

**[`FocusCallScreeningService.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/FocusCallScreeningService.kt#L19-L26)** · lines 19–26

```kotlin
scope.launch {
    // If anything goes wrong the call rings: a missed emergency is worse than an interruption.
    val block = try {
        shouldBlock(caller)
    } catch (e: Exception) {
        Log.e("FocusCalls", "Could not check the caller, letting the call ring", e)
        false
    }
```

A missed emergency call is worse than an interruption, so this one fails *open*. A login must fail *closed*. The mistake is not to choose the wrong one. It is not to notice that you have chosen.

## Before you say "it is finished"

A list you can use for every project you build:

- [ ] What happens with empty input? With very long input? With two clicks at once?
- [ ] What does the user see without internet? Does the sentence tell them what to do next?
- [ ] Does every call to the outside have a time limit?
- [ ] Can user A see or change something of user B? Is there a test for it?
- [ ] Is there a password in the code or in the history of Git?
- [ ] If the process dies *now*, what is half finished?
- [ ] How does old data get into the new version?
- [ ] Is there a backup, and have you ever restored it?
- [ ] How do you learn about an error before a user tells you?
- [ ] Can somebody else start the project with nothing but the README?

## What is still missing

No finished app is perfect, and a list like this is not a weakness. In an interview it is one of the strongest things you can show, because it proves that you know your own work.

| | Job Hunter | FocusApp |
|---|---|---|
| Automatic tests on every push | Missing | Missing |
| Changing tables | Hibernate adds columns; no history | Good migrations, but no test for them |
| Links between tables | No foreign keys, the code takes care | The same |
| Screens | The API is well tested | No tests for the screens |
| When the machine dies | One server, and backups on the same disk | A copy in the user's own Drive |
| Release | The Docker files were not tried on the laptop where they were written | The shared app is a debug build |

## Eleven real tasks

These are not invented exercises. Each one is a real gap in the code. Take one, make a branch, write the test first, and describe in the commit message *why*.

**Easy, one evening**
1. **Job Hunter:** a wrong `status` in the address gives a message with the name of a Java class. Answer with a sentence that lists the allowed values. Start in [`JobFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobFilter.java), where `JobStatus.valueOf` is called.
2. **Job Hunter:** `docs/HOW-IT-WORKS.md` still names an old start page and an old script that are gone. Search it for "app.js", find the files that replaced it, and correct the text.
3. **FocusApp:** the "3 minutes" for a second call stands in [`CallRules.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/CallRules.kt) and again as text in [`FocusScreen.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/FocusScreen.kt). Make it one value.

**Medium, a weekend**

4. **Both:** run the tests on GitHub with every push.
5. **Job Hunter:** "Bengaluru" and "Bangalore" give different keys, so a job can appear twice. Improve `dedupeKey` in [`IngestService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/IngestService.java), with tests. Think about jobs that are already stored.
6. **FocusApp:** delete a job and its steps in one transaction, in [`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt).
7. **FocusApp:** cancel the old alarms only after a restore has succeeded, in [`GoogleLink.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/GoogleLink.kt).

**Hard, a week or more**

8. **Job Hunter:** one bad row makes the whole source fail. Store in smaller groups, so that one bad job costs only itself.
9. **Job Hunter:** `ApiController` needs 19 other objects. Split it into several controllers without changing a single address.
10. **Job Hunter:** replace the automatic table changes with Flyway, a tool that runs numbered SQL files.
11. **FocusApp:** let "every day at 7" stay at 7 after a flight to another country.

## Telling the story in an interview

"Tell me about a project" is not a question about features. The person wants to know how you think. A shape that works, in about two minutes:

1. **What and for whom**, in one sentence.
2. **The parts**, in three sentences. Draw them if you can.
3. **One hard problem.** What did you see, what did you suspect, how did you prove it, what did you change?
4. **One decision with its price.** "I chose X instead of Y. It costs me Z, and that was fine because..."
5. **What you would do next.** Take it from the table above.

An example for point 3, from FocusApp:

> Reminders worked in every test, but on a real phone nothing came after the app was cleared. I repeated it on an emulator, one step at a time. Clearing the cache and swiping the app away did no harm. A force stop deleted all alarms. A normal background service does not come back from that. There is one kind of service that Android itself connects again, so now all alarms are set again each time the process starts. Then it was tested with a real force stop.

Notice what makes it good. There is a symptom, two causes that were ruled out, one that was proven, and a fix that was tested in the same way. No adjective is needed.

> [!IMPORTANT]
> Only tell what you can explain down to the line. If you used help or a library, say so and explain what it does. "I do not know, but I would look here" is a good answer. A story that falls apart at the second question is not.

## Check yourself

<details><summary>Why is "exactly once" so hard, and what do people do instead?</summary>

After a lost answer you cannot know whether the other side did the work. So you try again (at least once) and make the step idempotent, so that a repetition does no harm.

</details>

<details><summary>Name three ways to prevent a race condition.</summary>

One step that cannot be split, such as `compareAndSet`. A lock, such as a `Mutex` or `synchronized`. A rule in the database, such as a unique index.

</details>

<details><summary>Your app works for 10 users. What do you check before 10,000 come?</summary>

Measure first. Then the number of database queries per page, missing indexes, everything that is kept only in the memory of one server (sessions, counters, queues), limits per user, and the backup.

</details>

<details><summary>What is the first thing you would improve in these two apps, and why?</summary>

There is no single right answer. A strong one: automatic tests on every push. It is cheap, and it makes each later improvement safer.

</details>

<details><summary>What is the difference between a project and a product?</summary>

Somebody depends on it. From then on, old data, errors at night, security and clear messages matter as much as the next feature.

</details>

You are at the end. The best next step is not another tutorial. Choose one of the eleven tasks and finish it.

[← Previous](focus-app/07-tests-and-release.md) · [All chapters](README.md)
