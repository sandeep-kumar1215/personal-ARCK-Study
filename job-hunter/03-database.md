[← Previous](02-one-request.md) · [All chapters](../README.md) · [Next →](04-collecting-jobs.md)

# 3. The database

Code can be rewritten in a week, but data stays for years, so this is the part to design slowly.

> [!NOTE]
> **You will learn**
> - how Java classes become tables, and how one job can belong to many users
> - how the app changes its tables without losing old data
> - what an index, a transaction and a page are, with real examples
> - what the N+1 problem is and how to see it in a test
>
> **Read it with the code open.** About 25 minutes.

## The problem

The first version of Job Hunter had one user. The status, the notes and the score were columns of the table `job`. That is the natural first idea.

Then a second person wanted to use it. Now what is *the* status of a job? Asha applied. Ravi hid it. Their scores are different too, because their skills are different. One row cannot hold two answers.

There are two ways out. Copy every job for every user, or split the table. The app has the second one: the job is stored once, and each user has small rows of their own next to it.

## The tables

```mermaid
erDiagram
  app_user ||--o{ user_job : "own state"
  app_user ||--o{ job_match : "own scores"
  job ||--o{ user_job : "tracked by"
  job ||--o{ job_match : "scored for"
  app_user ||--o{ skill : "has"
  app_user ||--o{ application_event : "timeline"
  job |o--o{ application_event : "about"
  app_user ||--o{ contact : "owns"
```

Read the first line like this: one user has zero or many `user_job` rows, and each of those rows belongs to one user.

It works like a hostel. The notice board is shared, and everybody sees the same notices. Each student also has a private notebook: "notice 12: applied on Monday". `job` is the board. `user_job` is the notebook. `job_match` is a second notebook that the app writes for the student.

These are 7 of the 30 tables. The others hold settings, companies, mailboxes, saved searches, logs and more.

## The code

### 1. A class becomes a table

**[`Job.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/model/Job.java#L25-L48)** · lines 25–48

```java
@Entity
@Table(name = "job", indexes = {
        @Index(name = "ix_job_dedupe", columnList = "dedupeKey", unique = true),
        @Index(name = "ix_job_first_seen", columnList = "firstSeen"),
        @Index(name = "ix_job_url", columnList = "url"),          // findFirstByUrl runs for every ingested job and status mail
        @Index(name = "ix_job_company", columnList = "company"),  // tracker and Company lists look jobs up by company
        @Index(name = "ix_job_source", columnList = "source"),    // the Jobs page's source filter, a board's jobs per source
        @Index(name = "ix_job_region", columnList = "region")     // the Jobs page's region lists (?where=europe)
})
public class Job {

    /** The longest closedReason kept. */
    public static final int MAX_CLOSED_REASON = 100;

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 400)
    private String dedupeKey;

    /** Source name, e.g. "greenhouse", "telegram-bot", "email:linkedin", "paste". */
    @Column(nullable = false, length = 60)
    private String source;
```

`@Entity` says: one object of this class is one row. The library that does this work is **Hibernate**. The standard it follows is called **JPA**. A few details to notice:

- `@Id` with `GenerationType.IDENTITY`: the database gives each new row the next number.
- `nullable = false` and `length = 400` become rules in the database. Even buggy code cannot store a job without a title.
- `@Index` is like the index at the end of a school book. Without it, the database reads each row to find one link. With it, it jumps to the place. The comment next to `ix_job_url` says why it exists: that search runs for every job that comes in.
- `unique = true` on `ix_job_dedupe` is more than speed. The database itself refuses a second job with the same key.

An index is not free. Each insert must update all of them. So you add one when a real query needs it.

### 2. The user's own row

**[`UserJob.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/UserJob.java#L22-L56)** · lines 22–27, 43–56

```java
@Entity
@Table(name = "user_job", indexes = {
        @Index(name = "ux_user_job", columnList = "userId, jobId", unique = true),
        @Index(name = "ix_user_job_status", columnList = "userId, status"),
        @Index(name = "ix_user_job_job", columnList = "jobId")       // housekeeping looks rows up by job
})
// ...
    /** The application stage: NEW (not applied yet), APPLIED ... REJECTED. Never SAVED or HIDDEN (the flags below). */
    // Plain varchar (no generated CHECK list), so adding a status later never breaks an existing database
    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20, columnDefinition = "varchar(20)")
    private JobStatus status = JobStatus.NEW;

    /** Bookmarked by the user (his Saved list). */
    // "default false" fills the rows of an existing table when the column is added (H2 and PostgreSQL alike)
    @Column(nullable = false, columnDefinition = "boolean default false")
    private boolean saved;

    /** Hidden from the user's job list (his Hidden list). */
    @Column(nullable = false, columnDefinition = "boolean default false")
    private boolean hidden;
```

The first index holds two columns, `userId, jobId`, and is unique. So one user can have only one row per job. The order matters: the index helps for "user 7" and for "user 7 and job 12", but not for "job 12" alone. That is why there is a third index on `jobId`.

Here is the surprise: there is no `@ManyToOne` in the whole project. The class holds plain numbers, not a `Job` object. The project's guide gives the reasons: every query stays visible, there are no hidden queries, and old rows can be deleted in bulk. The cost is real too. The database has no **foreign key**, which is the rule that says "this number must exist in the other table". The code must keep the links correct itself.

### 3. Repositories without code

**[`JobMatchRepository.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobMatchRepository.java#L14-L37)** · lines 14–18, 34–37

```java
public interface JobMatchRepository extends JpaRepository<JobMatch, Long> {

    Optional<JobMatch> findByUserIdAndJobId(Long userId, Long jobId);

    List<JobMatch> findByUserIdAndJobIdIn(Long userId, Collection<Long> jobIds);
// ...
    /** Housekeeping removed these jobs: their rows go too (one statement). */
    @Modifying
    @Query("delete from JobMatch m where m.jobId in :jobIds")
    int deleteForJobs(@Param("jobIds") Collection<Long> jobIds);
```

This is an interface, and nobody writes the class for it. Spring Data reads the method name and builds the query: `findByUserIdAndJobId` becomes "where user id is ... and job id is ...". You also get `save`, `findById`, `count` and more from `JpaRepository`.

When a name would become too long, you write the query in `@Query`. `@Modifying` is needed when it changes data. This delete removes hundreds of rows with one command. Loading each row and deleting it would send hundreds of commands.

### 4. A transaction: all or nothing

**[`UserJobService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/UserJobService.java#L79-L90)** · lines 79–90

```java
@Transactional
public Optional<JobRow> update(Long userId, Long jobId, JobChange change) {
    Optional<Job> job = jobs.findById(jobId);
    if (job.isEmpty() || tracker.isOtherUsersApplicationJob(userId, job.get())) return Optional.empty();
    UserJob state = userJobs.findByUserIdAndJobId(userId, jobId).orElseGet(() -> new UserJob(userId, jobId));
    changeStage(userId, job.get(), state, change.stage());
    if (change.saved() != null) state.setSaved(change.saved());
    if (change.hidden() != null) state.setHidden(change.hidden());
    if (change.notes() != null) state.setNotes(Text.cut(change.notes(), UserJob.MAX_NOTES));
    UserJob stored = userJobs.save(state);
    return Optional.of(new JobRow(job.get(), matches.findByUserIdAndJobId(userId, jobId).orElse(null), stored));
}
```

A **transaction** is a group of changes that succeeds together or fails together. When the user marks a job as applied, two things are written: the new stage, and a line in the user's timeline. If the second one fails, `@Transactional` takes the first one back. Without it, the list could say "Applied" while the timeline knows nothing about it.

The second line of the method is about ownership. Some jobs are made from a person's own application e-mail, and those are private. For another user the method answers as if the job did not exist. And each lookup contains `userId`, so a user can only reach their own row.

> [!IMPORTANT]
> In a system with many users, the question "whose row is this?" must be part of every query. If you load by id first and check the owner later, one day somebody forgets the check.

### 5. Changing the tables of a living app

The setting `ddl-auto: update` in `application.yml` makes Hibernate compare the classes with the tables at each start. A new field becomes a new column. This is comfortable, but it does only half of the work. It adds. It never renames, never deletes, and never moves data.

Look again at the field `saved` above: `boolean default false`. The table already has rows. A new column that must not be empty needs a value for them, and this gives them one.

Moving data is a job for your own code:

**[`SavedHiddenMigration.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/SavedHiddenMigration.java#L36-L44)** · lines 36–44

```java
@EventListener(ApplicationReadyEvent.class)
@Order(1)
@Transactional
public void moveOldStatusesToFlags() {
    long wereApplications = userJobs.countOldStatusesWithAppliedDate();
    int saved = userJobs.moveOldSavedStatusToFlag();
    int hidden = userJobs.moveOldHiddenStatusToFlag();
    if (saved + hidden == 0) return;
    log.info("Saved and hidden are flags now: {} saved and {} hidden job(s) moved, their stage is NEW", saved, hidden);
```

Before, "saved" was a value of the status, so saving a job you had applied to destroyed the information "applied". Now saved and hidden are separate fields. At start-up this method moves the old rows. It is safe to run at every start: when no old row is left, it changes nothing. A step with this quality is called **idempotent**.

### 6. Deleting without foreign keys

**[`MaintenanceService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MaintenanceService.java#L109-L160)** · lines 109–118, 151–160

```java
@EventListener(ApplicationReadyEvent.class)
@Order(20)
@Transactional // needed here too: run() is called from inside this class, which bypasses its own proxy
public void onStartup() {
    run();
}

@Scheduled(cron = "0 30 3 * * *")
@Transactional
public void run() {
// ...
/** Removes the jobs and every user's score and status rows for them, a batch at a time. */
private int delete(List<Long> jobIds) {
    for (int from = 0; from < jobIds.size(); from += DELETE_BATCH) {
        List<Long> batch = jobIds.subList(from, Math.min(jobIds.size(), from + DELETE_BATCH));
        matches.deleteForJobs(batch);
        userJobs.deleteForJobs(batch);
        jobs.deleteAllByIdInBatch(batch);
    }
    return jobIds.size();
}
```

The scores and the user rows go together with the job. No foreign key would complain if somebody forgot one of these three deletes. Rows that point to nothing would then stay in the table for years. It works in batches, so one command never carries too many ids.

There is a hidden lesson on line 111. Spring implements `@Transactional` with a **proxy**: a wrapper around your object that opens and closes the transaction. A call from inside the same class does not pass through the wrapper. So `onStartup` calling `run()` would have no transaction, and the annotation is needed on both. Many developers with years of experience still fall into this.

### 7. One page at a time

**[`JobPageQueryImpl.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/repo/JobPageQueryImpl.java#L100-L119)** · lines 100–119

```java
public Page<JobRow> pageForUser(Long userId, JobFilter filter, Pageable pageable) {
    Conditions where = conditionsFor(userId, filter);
    TypedQuery<JobRow> rows = em.createQuery(SELECT_ROWS + FROM + where.text() + orderBy(filter, where), JobRow.class);
    where.bindTo(rows);
    // Only the order uses the company named by the search (the count query has no order, so no such parameter)
    if (companyFirst(filter)) rows.setParameter(COMPANY_PHRASE, filter.companyPhrase());
    if (pageable.isPaged()) {
        rows.setFirstResult((int) pageable.getOffset());
        rows.setMaxResults(pageable.getPageSize());
    }
    List<JobRow> content = rows.getResultList();
    // Spring's helper runs the count only when the rows cannot tell the total (e.g. a full first page)
    return PageableExecutionUtils.getPage(content, pageable, () -> count(where));
}

private long count(Conditions where) {
    TypedQuery<Long> total = em.createQuery(SELECT_COUNT + FROM + where.text(), Long.class);
    where.bindTo(total);
    return total.getSingleResult();
}
```

`setFirstResult` and `setMaxResults` become OFFSET and LIMIT in SQL: skip 60 rows, give me 30. Without them, the database would send every job to Java, and Java would throw most of them away.

The last line of the first method receives the count as `() -> count(where)`. This is a small function, not a number. It runs only if it is needed. When the first page is not full, the total is already known.

The order of the rows ends with `j.id desc`. Many jobs have the same score. Without a last, unique value to sort by, the database may return equal rows in any order. Then a job could appear on page 1 and again on page 2.

### 8. The N+1 problem

**[`UserJobService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/UserJobService.java#L162-L174)** · lines 162–174

```java
@Transactional(readOnly = true)
public List<JobRow> rows(Long userId, List<Job> list) {
    if (list.isEmpty()) return List.of();
    List<Long> ids = new ArrayList<>();
    for (Job j : list) ids.add(j.getId());
    Map<Long, JobMatch> matchById = new HashMap<>();
    for (JobMatch m : matches.findByUserIdAndJobIdIn(userId, ids)) matchById.put(m.getJobId(), m);
    Map<Long, UserJob> stateById = new HashMap<>();
    for (UserJob u : userJobs.findByUserIdAndJobIdIn(userId, ids)) stateById.put(u.getJobId(), u);
    List<JobRow> rows = new ArrayList<>();
    for (Job j : list) rows.add(new JobRow(j, matchById.get(j.getId()), stateById.get(j.getId())));
    return rows;
}
```

Imagine you need the scores for 50 jobs. The easy loop asks the database once per job. Together with the first query that makes 51 questions: 1 + N. Each one is fast, but the trips add up. It is like walking to the shop 50 times to buy 50 eggs.

This method makes one trip per table. It collects all ids, asks with `In` ("where the job id is one of these"), and puts the answers in a `HashMap`. Then the loop only looks into memory. Two queries, whether there are 5 jobs or 200.

[`JobsPageQueryTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/userdata/JobsPageQueryTest.java) guards this. It counts the SQL commands of a request and allows at most 5.

## Why it is built this way

**Shared jobs plus rows per user.** The simple way is a copy of each job for each user. With 100 users that is 100 times the text, and a changed title must be changed 100 times. The cost of the split: each list needs a join.

**Plain ids instead of JPA relations.** With relations, `job.getMatches()` is nice to write, and it is also the usual way to get N+1 by accident. The cost here is that nothing in the database stops a wrong id.

**Hibernate updates the tables.** For one developer who changes the tables often, it is the fastest way. Bigger teams use a tool such as Flyway: each change is a numbered SQL file, and the database remembers which files have run. Then you can review a change before it reaches real data.

**A plain text column for the status.** The comment in the code explains it: with a generated list of allowed values, adding one status later could break an existing database.

## When things go wrong

- **Two threads store the same job at the same moment.** Both look, both find nothing, both insert. The unique index lets one win. The other one gets an error, and its transaction is taken back.
- **The database is away.** At start-up the app waits up to 60 seconds. While running, a request waits up to 10 seconds for a connection.
- **PostgreSQL has no trigram index.** [`JobTextIndexes.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/repo/JobTextIndexes.java) tries to create a special index for searching inside long texts. If it is not allowed to, it writes one warning. The search still works, only slower.
- **What is weak here.** There are no foreign keys and no history of table changes. Old columns from the one-user version still exist in `job`, because `update` never removes anything. A database that is years old and a new one may not look the same.

## Try it yourself

1. **Easy.** In `application.yml` change `org.hibernate.SQL: WARN` to `DEBUG`. Restart, open the Jobs page once, and count the `select` commands in the log. Which one reads the jobs?
2. **Medium.** Keep that log setting. Add `private Integer rating;` with a getter and a setter to [`UserJob.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/UserJob.java) and restart. Find the `alter table` command that Hibernate sent. Then remove the field and restart again. Is there a command that drops the column?
3. **Hard.** Show the N+1 problem with a test. In [`JobsPageQueryTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/userdata/JobsPageQueryTest.java) add a test that creates the users, takes 50 job ids, and calls `findByUserIdAndJobId` of [`JobMatchRepository.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobMatchRepository.java) in a loop between `SqlRecorder.start()` and `SqlRecorder.stop()`. Do the same with `findByUserIdAndJobIdIn`. Compare the two numbers. Run it with `./mvnw test -Dtest=JobsPageQueryTest`.

## Check yourself

<details><summary>A user has no user_job row for a job. What does that mean?</summary>

The user never did anything with it. The code treats "no row" as: new, not saved, not hidden. So a new job needs no extra row per user in this table.

</details>

<details><summary>Why is a unique index needed when the code already checks for duplicates?</summary>

Between the check and the insert, another thread can insert the same thing. Only the database sees all changes, so only the database can promise uniqueness.

</details>

<details><summary>Interview question: what is the N+1 problem and how do you fix it?</summary>

You load N rows with one query, and then run one more query for each row. Fix it with a join, or by collecting the ids and asking once with IN. Find it by counting the SQL commands of a request.

</details>

<details><summary>Interview question: why can @Transactional have no effect on a method you call yourself?</summary>

Spring adds the transaction in a proxy around the bean. A call from another method of the same class goes directly to the object and skips the proxy, so no new transaction is opened.

</details>

<details><summary>What can ddl-auto "update" not do for you?</summary>

It cannot rename or drop a column, move data, or go back to the old state. For those you need your own migration code or a tool such as Flyway.

</details>

[← Previous](02-one-request.md) · [All chapters](../README.md) · [Next →](04-collecting-jobs.md)
