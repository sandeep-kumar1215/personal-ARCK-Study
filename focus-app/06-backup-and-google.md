[← Previous](05-focus-mode.md) · [All chapters](../README.md) · [Next →](07-tests-and-release.md)

# 6. Backup: two phones, one truth

Uploading a file is easy. Deciding which of two different copies is the right one, without ever destroying somebody's diary, is the real work.

> [!NOTE]
> **You will learn**
> - how a whole database becomes one JSON file and comes back
> - what a transaction protects you from
> - how to decide between two copies without a server
> - how to sign in with Google while asking for as little as possible
>
> **Read it with the code open.** About 25 minutes.

## The problem

You have used the app for a year. Your phone falls into a bucket of water. You buy a new one, install FocusApp, sign in, and expect everything to be there.

Now think like the app. It has just been installed. Its own database is empty. In Google Drive lies a file with a year of notes. The rule of the app is "save the phone's data to Google". If it follows this rule blindly, it uploads the empty database over a year of notes. The backup function would then destroy exactly what it was made for.

## The way of a backup

```mermaid
flowchart TD
  L["You leave the app"] --> W["BackupWorker waits for internet"]
  W --> S["snapshot: database to JSON"]
  S --> D{"SyncRules.decide"}
  D -- "only this phone has data" --> U["UPLOAD"]
  D -- "phone is empty" --> R["RESTORE"]
  D -- "nothing changed" --> N["NOTHING"]
  D -- "both have different data" --> A["ASK the user"]
```

## Everything in one object

**[`Backup.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Backup.kt#L12-L33)** · lines 12–33

```kotlin
@Serializable
data class Backup(
    val app: String = "FocusApp",
    val format: Int = FORMAT,
    val savedAt: Long = 0,
    val vibe: String? = null,
    val notes: List<Note> = emptyList(),
    val todos: List<Todo> = emptyList(),
    val reminders: List<Reminder> = emptyList(),
    val diary: List<DiaryEntry> = emptyList(),
    val goals: List<Goal> = emptyList(),
    val jobs: List<Job> = emptyList(),
    val jobSteps: List<JobStep> = emptyList(),
    val focusSessions: List<FocusSession> = emptyList(),
    val allowedNumbers: List<AllowedNumber> = emptyList(),
    val blockedCalls: List<BlockedCall> = emptyList(),
    val sheets: List<SheetLink> = emptyList(),
    /** Whether focus blocks apps, and the package names that stay open. */
    val blockApps: Boolean = false,
    val allowedApps: List<String> = emptyList(),
    val events: List<DayEvent> = emptyList(),
) {
```

`@Serializable` lets the compiler write the code that turns this class into JSON and back. Each table is one list. The same classes that are tables in [chapter 2](02-data.md) are used here again, so a new column travels into the backup by itself.

Nearly every property has a default value, and this is not laziness. A backup made by version 1.1 has no `events`. When version 1.4 reads it, the missing part becomes an empty list and not an error. An old file must always open in a new app. That is **backward compatibility**.

The other direction is dangerous:

**[`Backup.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Backup.kt#L43-L51)** · lines 43–51

```kotlin
companion object {
    const val FORMAT = 2 // 2 added events and chosen days, which older versions would drop
    private val json = Json { encodeDefaults = true; ignoreUnknownKeys = true; prettyPrint = true }

    fun fromJson(text: String): Backup {
        val backup = json.decodeFromString(serializer(), text)
        require(backup.format <= FORMAT) { "This backup was made by a newer version of FocusApp. Update the app first." }
        return backup
    }
```

An old app reading a *newer* file would ignore the parts it does not know (`ignoreUnknownKeys`), and then save its own version without them. Data would vanish silently. So `require` refuses with a sentence that tells the user what to do. The comment beside `FORMAT` says when to increase the number: when an older version would drop something.

## All or nothing

**[`Backup.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Backup.kt#L109-L117)** · lines 109–117

```kotlin
/** All or nothing: if any part fails, what was on the phone stays as it was. */
@Transaction
suspend fun replaceWith(backup: Backup) {
    clearNotes(); clearTodos(); clearReminders(); clearDiary(); clearGoals(); clearJobs()
    clearSteps(); clearSessions(); clearAllowed(); clearBlocked(); clearLinks(); clearEvents()
    addNotes(backup.notes); addTodos(backup.todos); addReminders(backup.reminders); addDiary(backup.diary); addGoals(backup.goals)
    addJobs(backup.jobs); addSteps(backup.jobSteps); addSessions(backup.focusSessions); addAllowed(backup.allowedNumbers)
    addBlocked(backup.blockedCalls); addLinks(backup.sheets); addEvents(backup.events)
}
```

Restoring means: delete everything, then insert everything. Imagine that the battery dies after the deletes. `@Transaction` makes sure that this cannot leave you with an empty app. SQLite first writes the changes in a safe place, and only at the end makes all of them valid in one step. If the process dies before that, the next start finds the *old* data, as if nothing had happened.

A bank transfer is the classic example: minus 500 here and plus 500 there have to happen both or not at all.

`snapshot` in the same file is a transaction as well, although it only reads. Without it, you could read the to-dos, then somebody deletes a goal, then you read the goals. The backup would contain to-dos of a goal that is not in it. A transaction gives you one consistent moment.

## Which copy wins?

**[`SyncRules.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/SyncRules.kt#L14-L27)** · lines 14–27

```kotlin
fun decide(local: Backup, remoteVersion: String?, knownVersion: String?, savedContents: String?, remote: () -> Backup): SyncStep {
    if (remoteVersion == null) return if (local.isEmpty) SyncStep.NOTHING else SyncStep.UPLOAD
    if (remoteVersion == knownVersion) return if (fingerprint(local) == savedContents) SyncStep.NOTHING else SyncStep.UPLOAD
    val theirs = remote()
    return when {
        theirs.sameAs(local) -> SyncStep.UPLOAD
        local.isEmpty -> SyncStep.RESTORE
        else -> SyncStep.ASK
    }
}

/** Changes only when the user's data does, so an unchanged app is not uploaded again. */
fun fingerprint(backup: Backup): String = java.security.MessageDigest.getInstance("SHA-256")
    .digest(backup.copy(savedAt = 0).toJson().toByteArray()).joinToString("") { "%02x".format(it) }
```

These ten lines are the heart of the chapter. The phone remembers two things from its last successful save: the *version* of the file in Google (`knownVersion`) and a *fingerprint* of its contents.

Go through it as a table:

| File in Google | This phone | Decision | Why |
|---|---|---|---|
| none | empty | nothing | nothing to protect |
| none | has data | upload | first backup |
| the one I saved | unchanged | nothing | saves battery and data |
| the one I saved | changed | upload | the normal case |
| written by someone else | same content | upload | only the note about the version is updated |
| written by someone else | empty | restore | new phone, or a reinstall |
| written by someone else | different data | **ask** | no program can know which one you want |

The last line is the wise one. A program can compare times and sizes, but it does not know that the older copy has your grandmother's recipe in it. If guessing wrong would destroy something, ask.

A **fingerprint** (or hash) turns any amount of text into 64 characters. Same text, same fingerprint. One changed letter, a completely different one. So the phone can find out whether something changed without keeping a second copy of everything. `savedAt` is set to 0 first; otherwise the time alone would make every fingerprint different, and the app would upload again and again.

`remote: () -> Backup` is a *function*, not a value. The download happens only if the first two lines did not already decide. In the normal case, nothing is downloaded at all.

> [!TIP]
> This pattern has a name: **optimistic concurrency**. "I last saw version 5. If it is still version 5, take my change. If not, somebody was faster, and we have to talk." Git does the same when it refuses your push and says "fetch first". Databases do it with a version column.

## Talking to Google without a library

**[`DriveClient.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/DriveClient.kt#L47-L69)** · lines 47–69

```kotlin
private fun call(method: String, path: String, body: String? = null, type: String? = null): String {
    val connection = URL(base + path).openConnection() as HttpURLConnection
    try {
        connection.connectTimeout = 20_000
        connection.readTimeout = 60_000
        connection.setRequestProperty("Authorization", "Bearer $token")
        // HttpURLConnection has no PATCH of its own; Google accepts it as a POST with this header.
        connection.requestMethod = if (method == "PATCH") "POST" else method
        if (method == "PATCH") connection.setRequestProperty("X-HTTP-Method-Override", "PATCH")
        if (body != null) {
            connection.doOutput = true
            connection.setRequestProperty("Content-Type", type)
            val bytes = body.toByteArray()
            connection.setFixedLengthStreamingMode(bytes.size)
            connection.outputStream.use { it.write(bytes) }
        }
        val code = connection.responseCode
        if (code !in 200..299) throw DriveException(code, connection.errorStream?.use { it.readBytes().decodeToString() }.orEmpty().take(2_000))
        return connection.inputStream.use { it.readBytes().decodeToString() }
    } finally {
        connection.disconnect()
    }
}
```

This is a complete HTTP client in 23 lines. Read it once slowly, because every library you will ever use does the same thing inside:

- Two time limits. `connectTimeout` for "nobody answers the door" and `readTimeout` for "they opened and then stopped talking". Without limits a bad network can block the work for ever.
- `Authorization: Bearer ...` is the ticket. Whoever carries it is let in, like a cinema ticket without a name. That is why a token must never appear in a log.
- A code from 200 to 299 is success. Everything else becomes a `DriveException` that *keeps the number*, because 401, 403 and 500 need different reactions.
- `finally { disconnect() }` cleans up in every case.

What happens when the ticket has expired?

**[`GoogleLink.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/GoogleLink.kt#L117-L127)** · lines 117–127

```kotlin
private suspend fun <T> withDrive(context: Context, email: String, work: suspend (DriveClient) -> T): T {
    val token = quietToken(context, email)
    return try {
        work(DriveClient(token))
    } catch (e: DriveException) {
        if (e.code != 401) throw e
        // The phone can hold on to a token that has stopped working. Drop it and try once more.
        finish(Identity.getAuthorizationClient(context).clearToken(ClearTokenRequest.builder().setToken(token).build()))
        work(DriveClient(quietToken(context, email)))
    }
}
```

On 401 ("I do not know you"), it throws the old token away, gets a new one, and tries **once** more. Not in a loop. If the new ticket is refused too, the problem is somewhere else, and trying a thousand times would only make Google block you.

## Asking for less

**[`GoogleLink.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/GoogleLink.kt#L57-L58)** · lines 57–58

```kotlin
private val BACKUP_SCOPE = Scope("https://www.googleapis.com/auth/drive.appdata")
private val FILE_SCOPE = Scope("https://www.googleapis.com/auth/drive.file")
```

A **scope** is what the user allows the app to do. `drive.appdata` opens one hidden folder that belongs to this app. With it, FocusApp cannot see your photos or your documents, so no bug in it could ever delete them. `drive.file` covers only files that you pick yourself in Google's own window.

It would have been easier to ask for the whole Drive. But users are right to refuse that, Google asks such apps to pass a long review, and one mistake would hurt much more.

The password is never seen by the app. Google shows its own window, the user agrees there, and the app receives a token that works for a short time and only for these scopes. This is **OAuth**. It is like the key card of a hotel: it opens your room, not the safe, and it stops working when you check out.

## At the right moment

**[`BackupWorker.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/BackupWorker.kt#L17-L36)** · lines 17–36

```kotlin
class BackupWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result = when {
        GoogleLink.save(applicationContext) -> Result.success()
        runAttemptCount < 5 -> Result.retry()
        else -> Result.failure()
    }

    companion object {
        private const val SOON = "google-backup-soon"
        private const val DAILY = "google-backup-daily"
        private val online = Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build()

        fun soon(context: Context) {
            if (!GoogleLink.isLinked(context)) return
            WorkManager.getInstance(context).enqueueUniqueWork(
                SOON, ExistingWorkPolicy.REPLACE,
                OneTimeWorkRequestBuilder<BackupWorker>().setConstraints(online).setInitialDelay(5, TimeUnit.SECONDS)
                    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 1, TimeUnit.MINUTES).build(),
            )
        }
```

`WorkManager` is for work that must be done, but not at an exact second. You describe the conditions ("when there is internet") and Android chooses a good moment. The work survives a restart of the phone.

- `ExistingWorkPolicy.REPLACE` with a delay of five seconds: if you leave and come back three times in ten seconds, only the last request survives. This is called **debouncing**.
- `BackoffPolicy.EXPONENTIAL`: after a failure it waits 1 minute, then 2, then 4. If a server is in trouble, a million phones asking every second would keep it in trouble.
- After five repeats it gives up. The daily job will try again tomorrow.

## Why it is built this way

- **The user's own Drive and no server.** No costs, and the developer cannot read anybody's diary. What it costs: you cannot help a user whose data is lost, and changes from two phones cannot be merged.
- **One file with everything.** For a personal app the whole backup is small. With many megabytes you would have to send only the changes, and that is a much harder problem.
- **"Disconnect" does not withdraw the permission at Google.** That could delete the hidden folder and the backup with it. The comment in [`GoogleLink.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/GoogleLink.kt) explains it. Strange code needs a comment about *why*; this is a good example.

## When things go wrong

- **No internet, storage full, permission expired.** `guarded` in [`GoogleLink.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/GoogleLink.kt) catches these errors in one place and turns each into a sentence with a next step, such as "Your Google storage is full, so the backup could not be saved."
- **Old reminders in a restored backup.** Without care, a backup from last month would ring thirty times at once. `settle` moves repeating reminders to their next date and marks the others as finished.
- **A gap.** During a restore, the alarms of the old reminders are cancelled *before* the database is replaced. If the replacing failed, the old reminders would still be in the table but without alarms until the app starts the next time. And `guarded` does not catch database errors, so the app would close. It would be better to cancel only after the transaction has succeeded.

## Try it yourself

1. **Easy.** Write in [`BackupTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/BackupTest.kt) a test that `Backup().isEmpty` is true, and that it is false as soon as there is one diary entry. Why is a backup with only a chosen theme still "empty"?
2. **Medium.** Repair the gap described above. Which list of reminders do you need to remember *before* the replacement?
3. **Hard.** Two phones are used in turns. Think of a way to merge two sets of notes instead of asking. Start with `updatedAt`. Then answer this: a note is missing on phone B. Was it deleted there, or created on phone A? What would you have to store to know that?

## Check yourself

<details><summary>Why does the phone store the version of the last file it saved?</summary>

To notice whether somebody else has written since. If the version in Google is the same, this phone may overwrite it. If it is different, another phone or an earlier install wrote it.

</details>

<details><summary>What exactly does a transaction guarantee here?</summary>

Either all twelve tables have the content of the backup, or all of them have the old content. There is no state in between that anybody could ever see, even after a crash.

</details>

<details><summary>Why wait longer after each failed attempt?</summary>

If the problem is a server under load, quick repeats make it worse. Growing pauses give it time to recover, and save the phone's battery.

</details>

<details><summary>What is the difference between 401 and 403?</summary>

401: I do not know who you are; sign in again. 403: I know you, but you may not do this. A new token helps in the first case and never in the second.

</details>

<details><summary>Interview: "How does sign in with Google work?"</summary>

The app asks Google for certain scopes. Google shows its own window, where the user signs in and agrees. The app never sees the password. It receives a short-lived access token and sends it with each request. When it expires, the app asks for a new one, usually without disturbing the user. Google also checks that the request comes from the real app, by its package name and the fingerprint of its signing key.

</details>

[← Previous](05-focus-mode.md) · [All chapters](../README.md) · [Next →](07-tests-and-release.md)
