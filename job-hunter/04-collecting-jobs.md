[← Previous](03-database.md) · [All chapters](../README.md) · [Next →](05-scoring.md)

# 4. Collecting jobs from the internet

Your own code does what you tell it, but the internet does not, and this chapter is about programs that survive that.

> [!NOTE]
> **You will learn**
> - how work runs on a schedule, and why two runs never overlap
> - how to read many different sites through one shape
> - how to be a polite and safe visitor on other people's servers
> - how the app sees that two postings are the same job, and that a job is gone
>
> **Read it with the code open.** About 30 minutes.

## The problem

It is 12:15 and nobody touches the keyboard. The app must now visit well over a hundred company careers systems and a dozen other places. One site answers in 50 milliseconds. One needs 40 seconds. One says "too many requests". One has changed its format since yesterday. One lists a job that another site listed last week.

At 12:40 the Jobs page should show the new jobs, each of them once. And if five sites failed, the rest must still be there.

## The flow

```mermaid
flowchart TD
  A["Clock: 00:15, 04:15, 08:15 ..."] --> B["One background thread"]
  B --> C["Next source"]
  C --> D["Guarded HTTP call"]
  D --> E["List of RawJob"]
  E --> F{"Seen before?"}
  F -->|"no"| G["Store and score"]
  F -->|"yes"| H["Note: seen again"]
  G --> I["Close what is gone"]
  H --> I
```

## The code

### 1. The schedule and one single worker

The setting `refresh-cron: "0 15 */4 * * *"` is a **cron** text. It has six fields: second, minute, hour, day, month, weekday. This one means minute 15 of every fourth hour. The admin can change it in the browser without a restart.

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

A **thread** is one line of work inside a program. The clock's thread must stay free, so it only hands the work over to a second thread called "refresh".

`running` is an `AtomicBoolean`, a yes/no value that is safe when many threads touch it. `compareAndSet(false, true)` means: "if it is false, make it true, and tell me if I did it", in one step that cannot be split. It is like the only key of the hostel washing machine. Whoever takes the key washes. The next person sees the empty hook and goes away.

With a normal `if (!running) running = true;` two threads could both read "false" and both start.

The key must always come back. That is why `running.set(false)` is in `finally`. Without that, one unexpected error would block all refreshes until the next restart.

### 2. One bad source does not stop the others

**[`RefreshService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/RefreshService.java#L423-L459)** · lines 423–428, 436–459

```java
private void runAll(Set<String> only) {
    for (JobSource s : switchedOnSources()) {
        if (only != null && !only.isEmpty() && !only.contains(s.name())) continue;
        SourceRun run = new SourceRun();
        run.setSource(s.name());
        run.setStartedAt(Instant.now());
// ...
        // A source that failed 3 times in a row rests for 6 hours (unless you run it by hand)
        boolean byHand = only != null && only.contains(s.name());
        if (!byHand && resting(s)) {
            log.info("{} is paused after 3 failures in a row", s.name());
            continue;
        }
        current = s.name();
        try {
            List<RawJob> raws = s.fetch();
            IngestService.Result res = ingest.ingest(raws);
            run.setFetched(res.fetched());
            run.setMatched(res.matched());
            run.setAdded(res.added());
            run.setOutcome("ok");
            log.info("{}: fetched {}, matched {}, new {}", s.name(), res.fetched(), res.matched(), res.added());
            if (s instanceof CompanyFeedSource feeds) closeJobsOffTheirBoards(feeds, res.listedJobIds());
        } catch (Exception e) {
            run.setOutcome("error");
            run.setMessage(Text.cut(e.getClass().getSimpleName() + ": " + e.getMessage(), 1000));
            log.warn("{} failed: {}", s.name(), e.toString());
        }
        run.setFinishedAt(Instant.now());
        runs.save(run);
    }
```

The loop takes the sources one after another. The `try` is *inside* the loop. That is the whole trick. If the third source throws an error, the error is written down, and the fourth source starts. With the `try` around the loop, one failure would end the whole run.

Each run is saved as a `SourceRun` row with the counts or the error text. So the admin can read what happened last night without searching in log files.

`resting` is the patience rule. A source that failed three times in a row is left alone for 6 hours. A site that refuses us should not be asked again and again. If the admin presses **Run**, it is asked anyway.

### 3. Four companies at the same time

**[`CompanyFeedSource.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/source/ats/CompanyFeedSource.java#L144-L216)** · lines 144–160, 167, 172–183, 216

```java
private Pass run(List<Company> list, List<String> terms) throws IOException, InterruptedException {
    Pass pass = new Pass();
    AtomicInteger done = new AtomicInteger();
    ExecutorService pool = Executors.newFixedThreadPool(PARALLEL);
    try {
        for (Company c : list) {
            pool.submit(() -> {
                readOne(c, pass, terms);
                progress = done.incrementAndGet() + "/" + list.size() + " " + c.getName();
            });
        }
    } finally {
        pool.shutdown();
    }
    // Every request has its own time limit, so the pass always ends; this is only a safety net
    if (!pool.awaitTermination(60, TimeUnit.MINUTES)) pool.shutdownNow();
    progress = "";
// ...
private void readOne(Company c, Pass pass, List<String> terms) {
// ...
    try {
        // Endpoints that are not a documented public API are read only where the host's robots.txt allows them;
        // a disallowed company stays as it is (a careers link) and says why
        RobotsTxt.Verdict robots = AtsFeeds.robotsCheck(c);
        if (!robots.allowed()) {
            error = robots.message();
            log.info("{}: {}", c.getName(), error);
        } else {
            note = robots.note();           // robots.txt answered 401 / 403: read, and the company says so
            List<RawJob> found = feeds.fetch(c, url -> jobs.findFirstByUrl(Text.cut(url, 2000)).isPresent(), terms);
            pass.jobs.addAll(found);
            pass.answered.incrementAndGet();
// ...
    Http.pause(props.getPoliteDelayMs());
```

Most of the time in this work is waiting for an answer. So waiting can be shared. A **thread pool** with 4 threads reads four companies at the same time. Four, and not fifty: the program stays gentle, and so does the network.

Many threads now add to the same list. A plain `ArrayList` can lose entries when two threads add at once. That is why the lists in `Pass` are made with `Collections.synchronizedList`, and the counters are `AtomicInteger`.

Two lines are about manners. `robotsCheck` reads the site's `robots.txt`, a small file where a site says which addresses programs may read. It is checked for the 13 job systems that have no documented public API. If the answer is no, the company is not read, and the company list says why. `Http.pause` waits 800 milliseconds before the thread takes the next company.

Workday, one big job system, shares one limit between all its customers. So [`AtsFeeds.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/source/ats/AtsFeeds.java) sends its calls one at a time, at least 2 seconds apart. After an answer "too many requests" (HTTP 429) it stops asking Workday for 20 minutes.

### 4. One reader per job system

**[`AtsFeeds.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/source/ats/AtsFeeds.java#L126-L141)** · lines 126–141

```java
// ---------------------------------------------------------------- Greenhouse
private List<RawJob> greenhouse(Company c, String token) throws Exception {
    require(token);
    JsonNode r = Http.getJson("https://boards-api.greenhouse.io/v1/boards/" + Http.enc(token) + "/jobs?content=true");
    List<RawJob> out = new ArrayList<>();
    for (JsonNode j : Json.list(r, "jobs")) {
        out.add(base("greenhouse", c)
                .title(Json.str(j, "title"))
                .location(Json.str(j, "location", "name"))
                .url(Json.str(j, "absolute_url"))
                .description(Json.str(j, "content"))
                .posted(Text.parseDate(Json.firstStr(j, "first_published", "updated_at")))
                .build());
    }
    return out;
}
```

This is the smallest reader. Greenhouse is a system that many companies use. `token` is the company's short name there. The method gets a JSON list and copies six values into the builder of `RawJob`.

25 systems are supported, and each has its own method or small class. All of them end with the same `.build()`. This pattern is called an **adapter**, like a travel plug: each country has its own socket, but your charger stays the same.

If a value is missing, `Json.str` gives an empty text and not an error. One incomplete posting should not cost you the other two hundred.

### 5. The guard at the exit

**[`Http.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/util/Http.java#L349-L375)** · lines 349–375

```java
private static void requirePublic(URI uri, long deadline, String timeoutMessage) throws IOException, InterruptedException {
    String scheme = uri.getScheme() == null ? "" : uri.getScheme().toLowerCase(Locale.ROOT);
    if (!scheme.equals("http") && !scheme.equals("https")) {
        throw new RefusedAddressException("Refused: only http(s) addresses are read: " + shorten(uri.toString()));
    }
    String host = uri.getHost();
    if (host == null || host.isBlank()) throw new RefusedAddressException("Refused: no host name in " + shorten(uri.toString()));
    Resolver r = resolver;
    Future<InetAddress[]> f = DNS.submit(() -> r.resolve(host));
    InetAddress[] all;
    try {
        all = f.get(left(deadline, timeoutMessage), TimeUnit.NANOSECONDS);
    } catch (TimeoutException e) {
        f.cancel(true);
        throw new IOException(timeoutMessage);
    } catch (InterruptedException e) {
        f.cancel(true);
        throw e;
    } catch (ExecutionException e) {
        throw asIo(e);
    }
    if (all == null || all.length == 0) throw new UnknownHostException(host);
    for (InetAddress a : all) {
        String why = refusedAddress(a);
        if (why != null) throw new RefusedAddressException("Refused: " + host + " is " + why + "; only public internet addresses are read");
    }
}
```

Every request leaves through this one class. Why check your own requests? The addresses are not all yours. An admin can type a feed address, and a foreign site can answer "go to this other address". What if that address is `http://127.0.0.1` or `192.168.1.1`? Then your server would open a door inside your own network for a stranger. This attack is called **SSRF**, server-side request forgery.

So the method allows only `http` and `https`, looks up the name, and refuses if *any* of the addresses is private. Redirects are not followed by the library. The class follows them itself, at most 5, and checks each one in the same way.

There are more limits: an answer may have at most 20 MB, and a normal call may take 45 seconds in total, not per step.

> [!IMPORTANT]
> Read the comment above this method in the file. It says honestly that a small gap remains: the name is looked up once for the check and again for the connection. Writing a known limit next to the code is a good habit.

### 6. Clean, compare, store

**[`IngestService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/IngestService.java#L117-L138)** · lines 117–138

```java
for (RawJob r : raws) {
    if (r == null || Text.blank(r.title()) || Text.blank(r.url())) continue;
    if (!safeUrl(r.url())) continue;
    MatchService.Match m = matcher.evaluateFor(adminId, r);
    if (!worthStoring(r, m, searchWords)) {
        leftOut.add(r);
        continue;
    }
    if (m.keep()) matched++;
    String url = cleanUrl(r.url());
    Sighting seen = lookUp(r, url);
    if (seen.stored() != null) {
        if (updateSeenAgain(seen.stored(), r, url, now)) changed.add(seen.stored());
        listed.add(seen.stored().getId());
        captureContacts(seen.stored(), r);
        continue;
    }
    Job saved = jobs.save(newJob(r, m, seen.key(), url, now));
    added.add(saved);
    listed.add(saved.getId());
    captureContacts(saved, r);
}
```

`IngestService` receives the whole list from one source. For each job it asks four questions. Does it have a title and a link? Is the link a web or mail address? Is the place one that we keep? Do we know it already?

`cleanUrl` removes parts like `utm_source` and `fbclid` that only track where a click came from. Without this step the same job from two e-mails would have two different links.

A known job is updated, not added. The app notes the time, keeps the longer description, and prefers the more trusted link: the company's own system wins over a copy on a job board.

### 7. Is it the same job?

**[`IngestService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/IngestService.java#L215-L372)** · lines 215–231, 361–364, 367–372

```java
private Sighting lookUp(RawJob r, String url) {
    String key = dedupeKey(r.company(), r.title(), r.location(), url);
    // 1) the very same posting link (only for links that point at one job)
    if (jobSpecificLink(url)) {
        Optional<Job> byLink = jobs.findFirstByUrl(Text.cut(url, 2000));
        if (byLink.isPresent()) return new Sighting(byLink.get(), key);
    }
    // 2) same company + title + place, unless both come from the same official source with different links:
    //    then they are two openings with the same title (e.g. two Amazon "SDE" postings) and stay apart
    Optional<Job> byKey = jobs.findByDedupeKey(key);
    if (byKey.isPresent() && trust(r.source()) >= 2 && r.source().equals(byKey.get().getSource())
            && !byKey.get().getUrl().equals(Text.cut(url, 2000))) {
        key = Text.cut(key + "|" + Integer.toHexString(url.hashCode()), 400);
        byKey = jobs.findByDedupeKey(key);
    }
    return new Sighting(byKey.orElse(null), key);
}
// ...
static String dedupeKey(String company, String title, String location, String url) {
    String c = companyKey(company);
    // No company (community posts): the link plus the title, so two posts sharing one generic link stay apart
    if (c.isBlank()) return Text.cut("url|" + url + "|" + Text.norm(title), 400);
// ...
    String rest = Text.norm(location).replaceAll("\\b(india|in|ind|remote|hybrid|onsite|on site|office|wfh|work from home|"
            + "\\d+ locations?|multiple locations?)\\b", " ").trim().replaceAll("\\s+", " ");
    String[] words = rest.isEmpty() ? new String[0] : rest.split(" ");
    String place = words.length == 0 ? "" : words.length == 1 ? words[0] : words[0] + " " + words[1];
    return Text.cut(c + "|" + Text.norm(title) + "|" + place, 400);
}
```

The first test is the link. The second is a **key** made of company, title and place. For "Acme Technologies Pvt Ltd", "Software Engineer - Java", "Bengaluru, Karnataka, India" the key is:

```text
acme|software engineer java|bengaluru karnataka
```

Words like "Pvt" and "Ltd" are dropped, letters become small, and "India" is removed. So "Visa Inc." and "Visa" give the same company part.

There is one exception. If a company's own system lists two postings with the same title and different links, these are two real openings. Then a short code made from the link is added to the key, and both stay.

This is a rule of thumb, and it has gaps. "Bengaluru" and "Bangalore" are the same city but give different keys. So do "Bengaluru" and "Bengaluru, Karnataka". You then see the job twice, unless the link is the same. Showing a job twice is a small problem. Hiding a real job would be a big one. A good rule fails on the harmless side.

### 8. When is a job closed?

**[`ClosedJobService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/ClosedJobService.java#L90-L115)** · lines 90–115

```java
@Transactional
public BoardResult afterCompleteRead(BoardRead read, Set<Long> listedJobIds) {
    List<Job> open = jobs.findBySourceAndSourceDetailAndClosedAtIsNull(read.system(), read.company());
    List<Job> missing = new ArrayList<>();
    for (Job job : open) {
        if (!listedJobIds.contains(job.getId())) missing.add(job);
    }
    if (missing.isEmpty()) return new BoardResult(0, 0, false);
    if (!isBelievable(read, open.size(), missing.size())) {
        log.info("{} ({}): the read left out {} of its {} open jobs, which looks like a broken read: nothing closed",
                read.company(), read.system(), missing.size(), open.size());
        return new BoardResult(missing.size(), 0, true);
    }
    Instant now = clock.instant();
    int readsToClose = settings.closeAfterMissingReads();
    int closed = 0;
    for (Job job : missing) {
        int readsWithoutIt = job.markMissing(now);       // the first read without it: "May be closed"
        if (readsWithoutIt >= readsToClose) {
            job.close(now, OFF_THE_BOARD);
            closed++;
        }
    }
    jobs.saveAll(missing);
    return new BoardResult(missing.size(), closed, false);
}
```

No site sends you a message "this job is gone". You must conclude it from silence, and silence has two meanings.

- Some systems give the **complete** list of a company in one answer. If a job is missing there, that means something. After the first missing read the card says "May be closed". After the second in a row the job is closed.
- Other sources give only search results or the newest jobs. Missing there proves nothing. Such a job is closed only when no source has listed it for 30 days.

`isBelievable` is the common sense in this code. If a read is empty, or more than 80 percent of a board with at least 10 jobs is missing, a broken page is more likely than a company that closed everything. Then nothing changes. If the job appears again in a source that is trusted enough, it is opened again.

## Why it is built this way

**One run at a time.** Several refreshes in parallel would be faster. They would also ask the same sites twice and fight about the same rows. One key is easy to understand. The cost: "Find jobs" has to wait while a refresh is running.

**Own rules for the same job, not a smart model.** Text similarity could find more repeats. It could also join two different jobs, and nobody could explain why. The key is predictable and has tests.

**One HTTP class for all.** Each reader could use its own client. Then somebody would forget the time limit or the address check in one of them. One door is easier to guard than twenty.

## When things go wrong

| What happens | What the app does |
|---|---|
| A site does not answer | the total time limit ends the call, the company gets an error note, the others go on |
| No company answered at all | the source counts as failed, not as "0 jobs", because usually your own internet is down |
| HTTP 429 | the company's note says it will be tried at the next refresh |
| `robots.txt` cannot be read because of a server error | the company is skipped this time |
| The app was off for a month | the refresh runs first and the "30 days" rule after it, so jobs that are still listed stay open |

And two honest weak points. All jobs of one source are stored in **one transaction**. If a single row makes the database fail, all rows of that source are lost until the next refresh. For the company feeds that is a big batch. Smaller batches would be safer. Also, the duplicate check asks the database one to three times for *each* incoming job. That is the N+1 pattern from [chapter 3](03-database.md), on the writing side.

## Try it yourself

1. **Easy.** In [`IngestAndTrackerTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/service/IngestAndTrackerTest.java) add a check that `dedupeKey` gives the same key for "Acme Technologies Pvt Ltd" and "Acme" with the same title and city. Run `./mvnw test -Dtest=IngestAndTrackerTest`. Then try "Bengaluru" and "Bangalore" and watch it fail.
2. **Medium.** Links from social media often carry `igshid=...`. First add a failing line to the test `trackingParametersAreRemovedButNeededOnesKept` in the same file. Then make it pass with one change in [`IngestService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/IngestService.java).
3. **Hard.** Write your own source. In the package `source/community` create `SampleSource`, a `@Component` that implements `JobSource`. Let `fetch()` return one job, built with `RawJob.of("sample")`, with a title, a company, the place "Pune" and the link `https://example.com/jobs/1`. Restart, sign in as the admin, open the page with all sources, press **Run** next to your source, and search for the title on the Jobs page. Press **Run** again: is there a second copy?

## Check yourself

<details><summary>Why is the try block inside the loop over the sources?</summary>

So that an error belongs to one source only. The loop writes the error down and goes on with the next source.

</details>

<details><summary>What could go wrong with a normal boolean instead of AtomicBoolean?</summary>

Reading the value and changing it are two steps. Two threads can both read "false" before one of them writes "true", and two refreshes would run at once.

</details>

<details><summary>Interview question: what is SSRF, and how does this app reduce the risk?</summary>

An attacker makes your server send a request to an address that only your server can reach. The app allows only http and https, refuses private addresses, and checks each redirect again.

</details>

<details><summary>A complete read returns 0 jobs for a company that had 40. What does the app do?</summary>

Nothing is closed. An empty answer is more likely a broken read. If the jobs never come back, the 30-day rule closes them later.

</details>

<details><summary>Interview question: how would you scale this to ten times as many companies?</summary>

First measure: most time is waiting, so a larger pool helps, with a limit per host. Then store in smaller batches and look up known jobs in groups. After that, move the collecting into its own process, with a lock in the database, because the AtomicBoolean works only inside one program.

</details>

[← Previous](03-database.md) · [All chapters](../README.md) · [Next →](05-scoring.md)
