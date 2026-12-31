[← Previous](../README.md) · [All chapters](../README.md) · [Next →](02-one-request.md)

# 1. The big picture

Before you read 41,334 lines of Java, spend twenty minutes on the map, and the rest will feel much smaller.

> [!NOTE]
> **You will learn**
> - what Job Hunter does, and for whom
> - which parts it is made of, and how they talk to each other
> - what every package is for, so you know where to look
> - what happens between "start the app" and "the first job is on the screen"
>
> **Read it with the code open.** About 20 minutes.

## The problem

Think of Asha, a student who wants a first Java job. Every evening she opens a few job portals and ten company careers pages. She sees the same job on three sites. She sees jobs that ask for eight years. She forgets where she applied last week.

Job Hunter does this evening work for her. It does four things:

1. It **collects** jobs from many places, by itself, every four hours.
2. It **removes repeats**, so one job is one row.
3. It gives each job a **score from 0 to 100** for Asha's skills. Another user gets another score for the same job.
4. It **remembers** what she saved, hid and applied to.

There are two kinds of people. A **visitor** looks for a job. The **admin** runs the site: chooses the sources, approves accounts, and does not apply for jobs. One rule helps you read all the code: *jobs are shared, everything personal belongs to one user*.

## The parts

Job Hunter is **one program**. There is no separate frontend project and no second server. The program is built with Spring Boot. Spring Boot is a Java toolbox that gives you a web server, database access and login, already wired together.

```mermaid
flowchart LR
  B["Browser: page and script"] -->|"asks for JSON"| G["Security checks"]
  G --> W["web: controllers"]
  W --> S["service and userdata: rules"]
  S --> R["repo: queries"]
  R --> D[("H2 or PostgreSQL")]
  T["Clock: every 4 hours"] --> F["RefreshService"]
  F --> J["Sources"]
  J --> I["Job sites"]
  J -->|"found jobs"| S
```

The picture has two entrances. A person comes in from the left, through the browser. The clock comes in from the bottom, with nobody watching. Both use the same rules and the same database.

Think of a tiffin kitchen. One team goes to the market early in the morning and fills the store room. Another team serves customers from the store room. A customer never waits for the market trip. In the same way, opening the Jobs page never calls a job site. It reads what is already stored.

## The code

### The start

**[`JobHunterApplication.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/JobHunterApplication.java#L10-L21)** · lines 10–21

```java
@SpringBootApplication
@ConfigurationPropertiesScan
@EnableScheduling
public class JobHunterApplication {

    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(JobHunterApplication.class);
        // Your private folder and the secret key in it: only this real start prepares them, never a test
        app.addListeners(new PrivateFolderCheck());
        app.run(args);
    }
}
```

Three labels do most of the work here. In Java a label that starts with `@` is called an **annotation**: it is a note on the code that a tool reads.

- `@SpringBootApplication` tells Spring to look through this package and everything below it. Spring creates one object of every class marked as a component, service, repository or controller. Such an object, made and kept by Spring, is called a **bean**.
- `@ConfigurationPropertiesScan` turns the settings file into a typed Java object, so the code asks for `props.getPoliteDelayMs()` and not for a text key.
- `@EnableScheduling` switches the clock on. Without this line the class [`MaintenanceService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MaintenanceService.java) would exist, but its nightly clean-up would never run.

The listener on line 18 runs before any bean exists. It prepares a private folder for secrets. It is added in `main`, so that a test, which does not go through `main`, never touches your real files.

### The settings

**[`application.yml`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/application.yml#L9-L94)** · lines 9–16, 54–56, 87–94

```yaml
  config:
    import:
      - optional:file:./config/local.yml
      - optional:file:${jobhunter.home:${user.home}/.jobhunter}/local.yml
  datasource:
    url: jdbc:h2:file:./data/jobhunter
    username: sa
    password: ""
# ...
server:
  port: 8080
  address: 127.0.0.1   # only reachable from this PC
# ...
  # Automatic refresh: every 4 hours (second minute hour day month weekday)
  refresh-cron: "0 15 */4 * * *"
  refresh-on-startup: false
  # At start-up, fetch at once when the last complete refresh is older than 4 hours or never finished
  # (e.g. the very first start, or the app was closed in the middle of one); false = wait for the schedule
  first-run-refresh: true
  # Pause between requests to the same kind of site, to stay polite
  polite-delay-ms: 800
```

This file holds everything that may change without changing code. Two things are worth copying into your own projects.

First, `import` can read more settings from a private folder outside the project. (The path above it is the older place.) Passwords go there, so a copy of the project folder never contains them. The word `optional:` means "do not fail when the file is missing", which is why the app starts on a fresh computer.

Second, the database address starts with `jdbc:h2:file:`. **H2** is a small database that lives inside the program and writes to one file. A beginner can start the app with nothing else installed. On a real server you replace this address with a PostgreSQL one in the private settings. The Java code stays the same.

`address: 127.0.0.1` means that only this computer can open the app. If you delete that line, the web server answers on every network your laptop is connected to.

### The market trip at start-up

**[`RefreshService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/RefreshService.java#L304-L311)** · lines 304–311

```java
@EventListener(ApplicationReadyEvent.class)
@Order(10)
public void onStartup() {
    reschedule();
    // Refresh at once when the data is stale: the very first start, or the last complete refresh is older than
    // the 4-hour schedule (for example the app was closed in the middle of one). The schedule takes over after.
    if (props.isRefreshOnStartup() || (props.isFirstRunRefresh() && stale())) start(null);
}
```

`@EventListener(ApplicationReadyEvent.class)` means: call me when the whole app is ready. The method plans the next scheduled run. Then it checks whether the stored data is **stale**, which here means that the last complete refresh is older than four hours or never finished. In that case it starts a refresh at once.

Without this check, a laptop that was closed all night would show old jobs until the next time on the schedule.

### One shape for every source

**[`JobSource.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/source/JobSource.java#L5-L33)** · lines 5–9, 32–33

```java
/** A place jobs come from. Every implementation is a Spring bean and is picked up automatically. */
public interface JobSource {

    /** Short unique name shown in the dashboard, e.g. "remotive". */
    String name();
// ...
    /** Fetches the current jobs. May throw; the refresh records the error and moves on. */
    List<RawJob> fetch() throws Exception;
```

An **interface** is a promise: "whoever I am, I have these methods". 17 classes keep this promise: company careers systems, public job APIs, RSS feeds, alert e-mails and more. [`RefreshService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/RefreshService.java) asks Spring for a `List<JobSource>` and gets all of them. A new source is one new class. No list has to be edited.

Every source answers with the same record:

**[`RawJob.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/source/RawJob.java#L13-L25)** · lines 13–25

```java
public record RawJob(
        String source,
        String sourceDetail,
        String title,
        String company,
        String location,
        String url,
        String description,
        Instant postedAt,
        boolean remote,
        String salaryText,
        String searchTerm,
        boolean manual) {
```

This is the border of the system. One site calls the place `location.name`, another calls it `locationsText`. After this record, nobody cares. If every site kept its own shape, the scoring code would need one version per site.

### The store room is read here

**[`UserJobService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/UserJobService.java#L57-L62)** · lines 57–62

```java
/** One page of the user's Jobs list: one query for the rows (with his score and status) and one for the total. */
@Transactional(readOnly = true)
public Page<JobRow> page(Long userId, JobFilter filter, int page, int size) {
    PageRequest request = PageRequest.of(Math.max(0, page), Math.min(MAX_PAGE_SIZE, Math.max(1, size)));
    return jobs.pageForUser(userId, filter, request);
}
```

This is the other half of the kitchen. A user asks for one page of jobs, and the method answers from the database only. Look at the parameters: the first one is always the user id. You will see that everywhere in this project, and it is the reason two people never see each other's notes. [Chapter 2](02-one-request.md) follows this call from the button to the database.

## The package map

A **package** is a folder of classes that belong together. All of them are under `src/main/java/com/jobhunter`.

| Package | What lives there |
|---|---|
| (top) | the start class |
| `config` | settings as Java objects, waiting for the database, the private folder |
| `web` | the JSON API and the first guard on each request |
| `web/pages` | methods that return an HTML page |
| `service` | the main rules: refresh, store, score, close, clean up |
| `userdata` | everything per user: score, saved, hidden, notes, the job filter |
| `repo` | database access |
| `model` | the shared tables as Java classes |
| `source` | the promise (`JobSource`) and the common record (`RawJob`) |
| `source/ats` | readers for company careers systems |
| `source/api` | readers for public job boards |
| `source/community` | RSS, a Telegram bot, one monthly hiring thread |
| `source/email` | job alert mails and application mails |
| `search` | the search log, searches that found too little, the shape of a page of results |
| `savedsearch` | searches a user keeps |
| `contacts` | HR and recruiter contacts |
| `companies` | the company list, its import, finding a company's job system |
| `research` | lists of companies with research notes |
| `admin` | what the admin can set and see |
| `health` | the app's self-test |
| `security` | accounts, login, who may open what |
| `security/protection` | sign-up rules, blocked guesses, invites |
| `security/sessions` | who is signed in where |
| `security/twostep` | the second step of the login |
| `util` | tools without Spring: HTTP, text, encryption |

ATS is short for *applicant tracking system*: the software a company uses to publish its jobs and collect applications.

> [!TIP]
> New in a big project? Read it in this order: the settings file, the classes in `model`, one controller, then the service that this controller calls. You now know the nouns, the doors and one full path.

## The start-up order

Several classes do work at start-up. `@Order` puts them in a line, the smallest number first. These are the important ones:

| Order | Class | Work |
|---|---|---|
| before all | [`PrivateFolderCheck.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/config/PrivateFolderCheck.java) | prepares the private folder |
| while beans are made | [`DatabaseStartupWait.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/config/DatabaseStartupWait.java) | says in the log that the database is not there yet; the app waits up to 60 seconds |
| 0 | [`CompanyService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/CompanyService.java) | loads the company files |
| 1 | [`SavedHiddenMigration.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/SavedHiddenMigration.java) | moves old data into its new shape |
| 10 | [`RefreshService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/RefreshService.java) | plans the schedule, refreshes if stale |
| 20 | [`MaintenanceService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MaintenanceService.java) | cleans up |
| last | [`JobKindBackfill.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/JobKindBackfill.java) | fills columns that old rows do not have |

The order matters. Companies must be loaded before anybody tries to read their careers pages. Old rows must be in the new shape before the clean-up looks at them.

## Run it

You need JDK 21, the Java kit for developers. In the `job-hunter` folder:

```bash
./mvnw spring-boot:run
```

On Windows it is `mvnw.cmd spring-boot:run`. Open `http://localhost:8080` and create the admin account. The first round of company feeds takes about 20 minutes in the background. The first jobs appear within a minute or two.

> [!WARNING]
> The first start asks real job sites for real data. If you only want to look around, set `first-run-refresh` to `false` in `application.yml` before you start. The scheduled refresh still runs at its own times.

## The life of one job

1. The clock starts a refresh. A reader asks a company's job system and gets a list.
2. The posting becomes a `RawJob`.
3. [`IngestService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/IngestService.java) cleans the link and asks: do we have this job already? If yes, it notes "seen again". If no, it stores a new row. [Chapter 4](04-collecting-jobs.md) shows this.
4. The job is scored once for every enabled user. See [chapter 5](05-scoring.md).
5. Asha opens the page and the job is there with her score.
6. One day the company's list no longer has it. First the card says "May be closed". When it is missing twice in a row, it is closed.
7. 30 days after that it is deleted, but only if nobody saved it, applied to it or wrote a note. (30 is the default; the admin can change it.)

## Why it is built this way

**One program, not many small services.** The simpler picture for one developer is also the cheaper one: one start command, one log, one database transaction. The cost: you cannot run the collecting part on a second computer without more work.

**Pages from the server, data as JSON.** The server sends an almost empty HTML page. A small script then loads the data. There is no React and no build step for JavaScript. The cost: the code that updates the screen is written by hand.

**Collect first, serve later.** The easy way is to call the job sites when the user presses Search. Then each search would be slow, and one dead site would break the page. The cost of the chosen way: a job can be up to four hours old before you see it.

## When things go wrong

- **The database starts slower than the app.** The connection pool tries for 60 seconds, and the log says why it waits. After that the app stops with the reason.
- **A company file is broken.** The method that loads it catches the error, writes a warning, and the app still starts.
- **The app is closed in the middle of a refresh.** The company feeds run last. Their last finished run marks a complete refresh. If it is old or missing, the next start refreshes again.
- **What is weak here.** There is one copy of the program and one background worker. If the program stops, both the website and the collecting stop.

## Try it yourself

1. **Easy.** In `application.yml`, change `port: 8080` to `8081` and restart. Open the new address. Then find the line in [`LocalGuardFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/LocalGuardFilter.java) that explains why the app still accepts you.
2. **Medium.** Create a class `JobCountAtStart` in the package `service` with `@Component`. Give it a `JobRepository` in its constructor and a method with `@EventListener(ApplicationReadyEvent.class)` and `@Order(15)` that writes `jobs.count()` to the log. Restart and find your line, after the refresh line.
3. **Hard.** Add `Optional<Job> findFirstByOrderByFirstSeenDesc();` to [`JobRepository.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/repo/JobRepository.java). You write no SQL: Spring builds the query from the name. Use it in your class to log the title and age of the newest job.

## Check yourself

<details><summary>Why does opening the Jobs page not call any job site?</summary>

Collecting and showing are two separate paths. The clock collects into the database. The page reads from the database. So the page is fast, and a dead job site cannot break it.

</details>

<details><summary>What is a bean?</summary>

An object that Spring creates, keeps and hands to other classes. You mark the class (`@Component`, `@Service` and others) and ask for it in a constructor.

</details>

<details><summary>You must add a new job site. Which existing class do you have to change?</summary>

None. You write one new class that implements `JobSource` and mark it with `@Component`. `RefreshService` receives every `JobSource` bean as a list.

</details>

<details><summary>Interview question: what is the difference between H2 and PostgreSQL here, and why use both?</summary>

H2 runs inside the program and needs no installation, so it is good for a first start and for tests. PostgreSQL is a separate server program that is made for real load. The code uses JPA, so the same classes work on both. The risk is that something works on H2 and not on PostgreSQL, so important queries need a test on both.

</details>

<details><summary>Interview question: why does the order of start-up steps matter?</summary>

A later step uses what an earlier step prepared. The clean-up looks at the fields "saved" and "hidden". If it ran before the old rows were moved into these fields, it would judge them by values that are not filled yet.

</details>

[← Previous](../README.md) · [All chapters](../README.md) · [Next →](02-one-request.md)
