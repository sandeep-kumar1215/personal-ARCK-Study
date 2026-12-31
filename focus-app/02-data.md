[← Previous](01-big-picture.md) · [All chapters](../README.md) · [Next →](03-screens.md)

# 2. Data: twelve small tables

Screens can be redesigned in a week. The shape of your data stays for years, and every mistake in it is a mistake you carry.

> [!NOTE]
> **You will learn**
> - how a Kotlin class becomes a table with Room
> - when to store a day and when to store an exact moment
> - how a query can keep telling the screen about changes
> - how to change a table that already lives on other people's phones
>
> **Read it with the code open.** About 20 minutes.

## The problem

Version 1.0 had reminders with a title and a time. In 1.1 people could choose a ringtone. In 1.3 they could choose days of the week. Each version needed a new column.

On your laptop that is easy: delete the database and start again. On a phone that already has 200 notes and a year of diary inside, "delete and start again" means you have destroyed something that cannot be replaced. This chapter is about storing data so that you never have to say sorry.

## The path of a query

```mermaid
flowchart LR
  E["Entities.kt: classes"] --> K["KSP writes code at build time"]
  D["AppDao: SQL"] --> K
  K --> S[("focus.db: SQLite file")]
  S -- "Flow: new result" --> V["MainViewModel"]
  V --> C["Compose screen"]
```

**SQLite** is a complete database in one file, and it is part of every Android phone. **Room** is Google's library on top of it. You write classes and SQL, and Room writes the boring code in between while the app is being built. If your SQL has a spelling mistake, the *build* fails. Finding a mistake on your own laptop is far cheaper than finding it on a user's phone.

## A class that is a table

**[`Entities.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Entities.kt#L20-L30)** · lines 20–30

```kotlin
@Serializable
@Entity(indices = [Index("day"), Index("goalId")])
data class Todo(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    /** LocalDate.toEpochDay() of the day this belongs to. */
    val day: Long,
    val goalId: Long? = null,
    val doneAt: Long? = null,
    val createdAt: Long,
)
```

`@Entity` says "this class is a table". Each property is a column. Read the details, because each one is a decision:

- `id: Long = 0` with `autoGenerate = true`. Zero means "not saved yet". The database replaces it with the next free number. You will see code that asks `if (reminder.id == 0L)` to find out whether something is new.
- `val`, not `var`. You cannot change a `Todo`. You make a changed *copy* with `todo.copy(doneAt = now)`. An object that cannot change can be used by two threads at once without surprises.
- `doneAt: Long?` instead of `done: Boolean`. The question mark means it may be null. Null is "not done", and a value is "done, at this time". One column answers two questions, and the share card can later count what was finished this week.
- `Index("day")` is like the index at the back of a book. Without it, "find the to-dos of today" reads every row. With it, the database jumps to them. An index costs some space and makes saving a little slower, so you add it where you search and not everywhere.

## A day is not a moment

Look again at the comment on `day`: "LocalDate.toEpochDay() of the day this belongs to". Other columns, such as `createdAt`, hold **milliseconds since 1 January 1970**.

This is a difference many developers learn the hard way:

- "The meeting is at 6 PM on Friday in Delhi" is a **moment**. It is the same instant for the whole world. Store milliseconds.
- "This is Friday's diary page" and "her birthday is 5 January" are **days**. They do not have an hour or a time zone. Store the number of the day.

Suppose you store a birthday as a moment: midnight in India. You fly to London, where the clock is behind. The same moment there is still the evening *before*, and the app congratulates your friend a day early. `DayEvent` in [`Entities.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Entities.kt) stores a day number, so this cannot happen.

To get from one to the other you need a time zone, and [`Stats.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Stats.kt) is the place that does it:

**[`Stats.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/Stats.kt#L6-L22)** · lines 6–22

```kotlin
object Stats {
    fun dayOf(millis: Long, zone: ZoneId = ZoneId.systemDefault()): Long =
        Instant.ofEpochMilli(millis).atZone(zone).toLocalDate().toEpochDay()

    /** Minutes of finished sessions that started on [day]. */
    fun focusMinutes(sessions: List<FocusSession>, day: Long, zone: ZoneId = ZoneId.systemDefault()): Int =
        (sessions.filter { it.endedAt != null && dayOf(it.startedAt, zone) == day }
            .sumOf { it.endedAt!! - it.startedAt } / 60_000).toInt()

    /** Days in a row up to today. Today still being empty does not break the streak. */
    fun streak(activeDays: Set<Long>, today: Long): Int {
        var day = if (today in activeDays) today else today - 1
        var count = 0
        while (day in activeDays) { count++; day-- }
        return count
    }
}
```

`streak` contains a tiny piece of kindness. If today has no focus session yet, it starts counting from yesterday. A streak that shows 0 every morning until you have worked would be correct and discouraging.

Both functions receive everything they need as parameters, even the time zone. `ZoneId.systemDefault()` is only the default value. A test can pass UTC and get the same answer on every computer in the world.

## A query that keeps talking

**[`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt#L23-L40)** · lines 23–40

```kotlin
@Dao
interface AppDao {
    @Query("SELECT * FROM Note ORDER BY pinned DESC, updatedAt DESC") fun notes(): Flow<List<Note>>
    @Upsert suspend fun save(note: Note)
    @Delete suspend fun delete(note: Note)

    @Query("SELECT * FROM Todo ORDER BY doneAt IS NOT NULL, createdAt") fun todos(): Flow<List<Todo>>
    @Upsert suspend fun save(todo: Todo)
    @Delete suspend fun delete(todo: Todo)

    @Query("SELECT * FROM Reminder ORDER BY done, at") fun reminders(): Flow<List<Reminder>>
    @Query("SELECT * FROM Reminder WHERE done = 0") suspend fun openReminders(): List<Reminder>
    @Query("SELECT * FROM Reminder WHERE id = :id") suspend fun reminder(id: Long): Reminder?
    @Insert suspend fun insert(reminder: Reminder): Long
    @Upsert suspend fun save(reminder: Reminder)
    @Delete suspend fun delete(reminder: Reminder)

    @Query("SELECT * FROM Reminder WHERE stepId = :stepId") suspend fun reminderForStep(stepId: Long): Reminder?
```

A **DAO** (data access object) is an interface with the questions you may ask the database. Two kinds live side by side here:

- `fun todos(): Flow<List<Todo>>`. A **Flow** is a stream of values over time. You subscribe once, and whenever the `Todo` table changes, a fresh list arrives. This is the display board from chapter 1. Screens use these.
- `suspend fun openReminders(): List<Reminder>`. One question, one answer. `suspend` means the function may pause without blocking the thread, so it must be called from a **coroutine** (a piece of work that can wait without holding up others). Receivers and services use these, because they need the answer now and then go away.

`@Upsert` is "update or insert": if a row with this id exists, replace it, otherwise add it. That is why `save` works for new and for edited notes.

`ORDER BY doneAt IS NOT NULL, createdAt` is a neat trick. In SQLite a condition is 0 or 1, so everything open (0) comes before everything finished (1), and each group is sorted by age. The screen does not have to sort anything.

Now a line where one word prevents a bug:

**[`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt#L59-L64)** · lines 59–64

```kotlin
@Query("SELECT * FROM FocusSession ORDER BY startedAt DESC") fun sessions(): Flow<List<FocusSession>>
@Query("SELECT * FROM FocusSession WHERE endedAt IS NULL ORDER BY startedAt DESC LIMIT 1")
suspend fun openSession(): FocusSession?
@Insert suspend fun insert(session: FocusSession): Long
@Query("UPDATE FocusSession SET endedAt = MIN(:now, plannedEnd) WHERE endedAt IS NULL")
suspend fun closeSessions(now: Long)
```

Suppose you start a 25 minute session and the phone's battery dies. You switch the phone on two hours later. The session is still open in the database. If the code wrote "ended now", you would get a proud statistic of 2 hours 25 minutes of focus. `MIN(:now, plannedEnd)` says: it ended now, or at the planned end, whichever was *earlier*.

> [!TIP]
> Values are written as `:now` and `:id`, never glued into the text of the query. Gluing text is how **SQL injection** happens: a user types a piece of SQL as their name, and your database runs it. With `:id` the value can never become a command.

## A list in one column

A table cell holds one value, but a reminder can have several early notices, such as 10 minutes and 1 day before. A **type converter** translates:

**[`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt#L18-L21)** · lines 18–21

```kotlin
class Converters {
    @TypeConverter fun fromLeads(leads: List<Int>): String = leads.joinToString(",")
    @TypeConverter fun toLeads(text: String): List<Int> = text.split(",").mapNotNull(String::toIntOrNull)
}
```

`[10, 1440]` is stored as the text `10,1440`. This is quick, and correct as long as you only ever read the list as a whole. If you wanted to ask "which reminders have a 10 minute notice?" in SQL, a second table with one row per notice would be the right design. `toIntOrNull` with `mapNotNull` means a damaged value is left out instead of crashing the app.

## Changing a table that already exists

**[`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt#L104-L118)** · lines 104–118

```kotlin
companion object {
    @Volatile private var instance: AppDatabase? = null

    /** Version 1.1: how a reminder alerts, and the list of Google files. */
    private val FROM_1_TO_2 = object : Migration(1, 2) {
        override fun migrate(db: SupportSQLiteDatabase) {
            db.execSQL("ALTER TABLE Reminder ADD COLUMN style TEXT NOT NULL DEFAULT 'PING'")
            db.execSQL("ALTER TABLE Reminder ADD COLUMN vibrate INTEGER NOT NULL DEFAULT 1")
            db.execSQL("ALTER TABLE Reminder ADD COLUMN sound TEXT")
            db.execSQL(
                "CREATE TABLE IF NOT EXISTS SheetLink (id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL, " +
                    "title TEXT NOT NULL, url TEXT NOT NULL, kind TEXT NOT NULL, addedAt INTEGER NOT NULL)",
            )
        }
    }
```

A **migration** is a list of steps from one version of the database to the next. When version 1.1 of the app is opened for the first time, Room sees "the file is version 1, the code wants version 2" and runs `FROM_1_TO_2`. If somebody skipped an update, Room runs 1 to 2 and then 2 to 3.

`NOT NULL DEFAULT 'PING'` is the most important part of the first line. Old reminders have no style. Without a default, SQLite would refuse to add a column that must not be empty. And look at the *choice* of the default: every existing reminder stays what it was, a normal notification. An update must not turn your old reminder into a loud alarm at 5 in the morning.

What happens if you change a class and forget the migration? Room compares the real table with what it expects and stops the app with an error. That is unpleasant, but it is much better than continuing with wrong data.

The build also writes every version of the structure into `app/schemas` as a JSON file. So version 4 can be compared with what version 3 really looked like.

## One database for the whole app

**[`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt#L105-L137)** · lines 105, 133–137

```kotlin
@Volatile private var instance: AppDatabase? = null
// ...
private fun get(context: Context): AppDatabase = instance ?: synchronized(this) {
    instance ?: Room.databaseBuilder(context.applicationContext, AppDatabase::class.java, "focus.db")
        .addMigrations(FROM_1_TO_2, FROM_2_TO_3)
        .build().also { instance = it }
}
```

Opening a database is expensive, and two open copies would not know about each other's changes. So there must be exactly one. This little function is a classic interview question, called **double-checked locking**:

1. `instance ?:` If it exists, return it. This is the normal case, and it needs no lock.
2. `synchronized(this)` Otherwise go through a door that lets one thread in at a time.
3. `instance ?:` again. Perhaps another thread created it while you were waiting at the door. Without this second look you would create a second one.
4. `@Volatile` makes sure that the moment one thread sets `instance`, all other threads see it.

`context.applicationContext` matters too. If you kept the Activity's context here, the old Activity could never be removed from memory after a rotation. That is a **memory leak**.

## Why it is built this way

- **SQL instead of one JSON file.** Writing everything to a file works for 20 notes. Then every small change rewrites everything, two writers overwrite each other, and a crash in the middle leaves half a file. A database solves all three.
- **Unfinished sessions are rows with `endedAt = null`.** Nothing is kept only in memory. When the process dies in the middle of a focus session, the next process asks `openSession()` and knows everything.
- **No foreign keys.** A foreign key is a rule inside the database such as "a step must belong to a job that exists". This app does not use them. The code deletes the steps itself before it deletes the job. That is simple, but the safety depends on nobody forgetting it.

## When things go wrong

- **The app is killed between two deletes.** `delete(job: Job)` in [`MainViewModel.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/ui/MainViewModel.kt) removes the steps one by one and then the job, without a transaction. If the process dies in the middle, you can be left with a job that lost some of its steps. It is unlikely, and the fix is known: put it in one DAO function marked `@Transaction`. A **transaction** is "all of it or none of it". You will see one in [chapter 6](06-backup-and-google.md).
- **A migration is wrong.** There is no automatic test for the migrations in this project, only for the backup. The JSON file for version 1 was not kept either, so the first step cannot be tested in the usual way any more. If you build something with a database, switch the schema files on from the first day.

## Try it yourself

1. **Easy.** Write a query in [`AppDatabase.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/data/AppDatabase.kt) that counts the to-dos finished since a given time: `SELECT COUNT(*) FROM Todo WHERE doneAt >= :since`. Misspell `doneAt` on purpose and build. Read the error. That is Room checking your SQL.
2. **Medium.** Add a column `notes: String = ""` to `Todo`. You need three changes: the property with `@ColumnInfo(defaultValue = "")`, `version = 4`, and a `FROM_3_TO_4` migration. Install the old app, add a to-do, install the new one over it. Is the to-do still there?
3. **Hard.** Move the deletion of a job with all its steps into one `@Transaction` function in the DAO. Careful: the reminders of the steps also have to be cancelled in Android, and that cannot be part of a database transaction. In which order do you do the two things, and why?

## Check yourself

<details><summary>Why is <code>doneAt: Long?</code> better than <code>done: Boolean</code>?</summary>

It answers "is it done?" and "when?" with one column, and the two can never disagree. With two columns you could have `done = false` and a finishing time.

</details>

<details><summary>You store "7 AM alarm" as milliseconds. The user flies from Delhi to London. When does it ring?</summary>

At the same moment as before, which is 1:30 AM in London in winter. This is how FocusApp behaves today. To ring at 7 on the local clock you would have to store the clock time and work out the moment again when the time zone changes.

</details>

<details><summary>What is the difference between a <code>Flow</code> query and a <code>suspend</code> query?</summary>

A Flow delivers a new result each time the table changes, for as long as somebody is listening. A suspend query answers once. Screens listen, background jobs ask.

</details>

<details><summary>Why does double-checked locking check twice?</summary>

The first check avoids the slow lock in the normal case. The second one is needed because another thread may have created the object while this one was waiting for the lock.

</details>

<details><summary>Interview: "How would you add a column to a table used by a million people?"</summary>

Give it a safe default, so that old rows stay valid and mean the same as before. Write a migration, test it from every older version, and make sure that old and new code can both live with the new structure while the update spreads. Never delete or rename in the same step in which you add.

</details>

[← Previous](01-big-picture.md) · [All chapters](../README.md) · [Next →](03-screens.md)
