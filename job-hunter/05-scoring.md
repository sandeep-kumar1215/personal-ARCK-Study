[← Previous](04-collecting-jobs.md) · [All chapters](../README.md) · [Next →](06-login-and-security.md)

# 5. How a job gets its score

The same job can be worth 88 points for you and 30 for your friend, and by the end of this chapter you can work out both numbers on paper.

> [!NOTE]
> **You will learn**
> - how plain text turns into points: title, skills, years, place, date
> - what a pure function and a value object are, and why both make code easy to test
> - how thousands of scores are updated in the background when you change one skill
> - why this app uses rules and not machine learning
>
> **Read it with the code open.** About 25 minutes.

## The problem

Asha knows Java. Bilal knows Python. Both open the Jobs page on the same morning. A new posting has arrived: "Java Developer, Pune, 2-4 years of experience".

For Asha this job belongs at the top. For Bilal it belongs far below. The job is stored only once ([chapter 3](03-database.md) shows how), so the app needs one more thing: a number that says **how well this job fits this person**.

Think of a chai stall owner who knows every regular customer. The menu is the same for all, but the owner knows who wants less sugar. The job is the menu. The score is what the owner knows about you.

```mermaid
flowchart TD
  A["New job"] --> P["Clean the text"]
  B["Your skills and wishes"] --> R["Your rules, kept in memory"]
  P --> E["evaluate(rules, job)"]
  R --> E
  E --> S["Score 0 to 100"]
  E --> K["Is it relevant for you?"]
  S --> D[("job_match: one row per user and job")]
  K --> D
  D --> J["Jobs page, best first"]
```

## The box that goes in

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

A `record` is a small Java class that only holds values. Java writes the constructor and the `equals` method for you, and nobody can change the fields later. Objects like this are called **value objects**: two of them with the same values mean the same thing, like two ten-rupee notes.

`RawJob` goes in, and another record, `Match`, comes out. Since neither can be changed, no other part of the program can quietly edit the job while it is being scored. That matters here, because many jobs are scored at the same time on several processor cores.

## The price list and the box that comes out

**[`MatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MatchService.java#L81-L122)** · lines 81–105, 120–122

```java
// Points of the score (see the class comment)
private static final int TITLE_FIT_POINTS = 30;
private static final int TITLE_WORD_POINTS = 12;
private static final int TITLE_MISS_PENALTY = 15;
private static final int SENIOR_TITLE_PENALTY = 10;
private static final int OTHER_STACK_PENALTY = 15;
private static final int MAX_SKILL_POINTS = 40;
/** Without a core skill, generic skills (SQL, Docker, REST) are weak evidence and count at most this. */
private static final int WEAK_SKILL_POINTS = 8;
private static final int MIN_SKILL_WEIGHT = 1;
private static final int MAX_SKILL_WEIGHT = 25;
/** A job found by a search for a title that fits, when its text names none of your skills. */
private static final int SEARCH_HIT_POINTS = 5;
private static final int EXPERIENCE_FIT_POINTS = 15;
private static final int ONE_YEAR_OVER_PENALTY = 5;
private static final int FAR_OVER_PENALTY = 35;
private static final int TOO_JUNIOR_PENALTY = 10;
private static final int INDIA_POINTS = 10;
private static final int REMOTE_POINTS = 5;
private static final int FRESH_POINTS = 5;
private static final int FRESH_DAYS = 3;
private static final int INTERNSHIP_POINTS = 10;
private static final int JOB_TYPE_POINTS = 5;
private static final int DEGREE_POINTS = 5;
private static final int MAX_SCORE = 100;
// ...
public record Match(int score, List<String> skills, Integer expMin, Integer expMax,
                    boolean india, boolean remote, Boolean overseas, boolean keep, boolean allowed, String reason,
                    String region) {}
```

Every number of the scoring has a name and a place. You could write `score += 30` deep inside the code, and it would work. But in three months you would ask: thirty for what? A bare number like that is called a **magic number**. With `TITLE_FIT_POINTS` the code explains itself, and you change the value in one line.

Look at the shape of the list too. A job that asks for far too many years loses 35 points, more than a perfect title gives. So a job for a ten-year veteran sinks in a fresher's list, even with the right title.

## Finding a skill without fooling yourself

First, the method `norm` in [`Text.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/util/Text.java) brings all text to one form. "Spring-Boot", "SPRING BOOT" and "spring   boot" all become `spring boot`. The characters `+` and `#` stay, because C++ and C# are real skills. Then every skill becomes a search pattern:

**[`MatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MatchService.java#L353-L362)** · lines 353–362

```java
private static Pattern word(String inner) {
    return Pattern.compile("(?<![a-z0-9])(?:" + inner + ")(?![a-z0-9])");
}

/** "spring boot" also matches "springboot" / "spring-boot"; "java" never matches "javascript". */
private static Pattern skillPattern(String key) {
    if (key.equals("java")) return Pattern.compile("(?<![a-z0-9])java(?![a-z0-9])(?!\\s{0,3}script)");
    String inner = String.join("\\s?", Arrays.stream(key.split(" ")).map(Pattern::quote).toList());
    return Pattern.compile("(?<![a-z0-9])" + inner + "(?![a-z0-9])");
}
```

A pattern like this is a **regular expression**: a small language for describing text. The part `(?<![a-z0-9])` means "no letter or digit directly before", and `(?![a-z0-9])` means "none directly after". Together they say: match whole words only.

Without them, "java" would be found inside "javascript", and every frontend job would look like a Java job. The code even has one extra rule for `java` followed by a space and "script". `Pattern.quote` makes sure that a skill with special characters is treated as plain text.

> [!TIP]
> Searching text with `contains()` is the classic beginner bug. `"javascript".contains("java")` is true. So is `"excellent".contains("excel")`. When you look for a word, always think about its edges.

## Adding up the skills

**[`MatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MatchService.java#L856-L872)** · lines 856–872

```java
/** His skills found in the posting: each skill's points, one and a half times when it is in the title. */
private static SkillHits skillHits(SkillRules s, Posting p) {
    List<String> found = new ArrayList<>();
    int points = 0;
    for (Map.Entry<String, Pattern> e : s.patterns().entrySet()) {
        boolean inTitle = e.getValue().matcher(p.title()).find();
        if (inTitle || e.getValue().matcher(p.body()).find()) {
            int w = s.weights().getOrDefault(e.getKey(), 0);
            found.add(e.getKey());
            points += inTitle ? w + w / 2 : w;
        }
    }
    if (found.contains("spring boot")) found.remove("spring");   // one skill to show, not two
    boolean coreAnywhere = any(s.core(), p.title()) || any(s.core(), p.body());
    if (!coreAnywhere) points = Math.min(points, WEAK_SKILL_POINTS);
    return new SkillHits(found, Math.min(points, MAX_SKILL_POINTS));
}
```

Go through it slowly:

- Each skill has a weight from 1 to 25 points. Found in the text, it gives its weight. Found in the title, it gives one and a half times that. `w / 2` is integer division, so for a weight of 15 the extra is 7, not 7.5.
- The user marks some skills as **core**, the ones that define their work. When no core skill appears anywhere, all other skills together give at most 8 points. Docker and SQL appear in half of all postings, so alone they prove little.
- The total for skills stops at 40. A long posting that lists twenty tools cannot win by listing.

One small detail: when "spring boot" is found, "spring" is removed from the list that you see, but its points stay. The pattern for "spring" also matches "spring boot", so a Spring Boot job collects both.

## Reading the years

Humans write experience in many ways: "2-5 years", "minimum 3 years", "Exp: 6 yrs", "freshers can apply". The method `experience` in the same class collects every candidate and then picks the best one. A number close to the word "experience" wins. If there is none, the first one in the text wins. Numbers that describe the company's age are skipped, so "for over 20 years we have delivered services" does not make you a 20-year veteran. When nothing is found, the answer is "unknown" (`null`), and unknown costs no points. It is a fair choice: a missing fact is not a bad fact.

Then the years are compared with your range. `w` holds your wishes:

**[`MatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MatchService.java#L874-L889)** · lines 874–889

```java
/** Do the years the posting asks for fit his range? Above it costs points; far below the level he chose too. */
private static int experiencePoints(WishRules w, Integer expMin, Integer expMax, List<String> why) {
    if (expMin == null) return 0;
    if (expMin <= w.maxExp() && (expMax == null || expMax >= w.minExp())) {
        why.add("experience " + expLabel(expMin, expMax) + " fits");
        return EXPERIENCE_FIT_POINTS;
    }
    if (expMin > w.maxExp()) {
        why.add("asks " + expLabel(expMin, expMax));
        return expMin == w.maxExp() + 1 ? -ONE_YEAR_OVER_PENALTY : -FAR_OVER_PENALTY;
    }
    // What is left asks fewer years than his minimum: that costs points only once he chose a level
    if (w.level() == null) return 0;
    why.add("asks only " + expLabel(expMin, expMax));
    return -TOO_JUNIOR_PENALTY;
}
```

One year too many costs only 5 points. Companies often accept that. Two years or more costs 35.

## Putting it together

**[`MatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MatchService.java#L748-L779)** · lines 748–779

```java
private Match evaluate(Rules r, RawJob j) {
    Posting p = posting(j);
    List<String> why = new ArrayList<>();
    Place place = place(p, j.remote());
    boolean titleStrong = any(r.titles().strong(), p.title());
    boolean titleWord = !titleStrong && any(r.titles().weaker(), p.title());
    boolean internship = INTERNSHIP.matcher(p.title()).find();
    boolean titleBad = excluded(r.titles(), p.title()) || (internship && !r.wishes().wantsInternships());
    SkillHits hits = skillHits(r.skills(), p);
    Integer[] exp = experience(p.title() + " " + p.bodyRaw());

    int score = titlePoints(r, p.title(), titleStrong, titleWord, why);
    score += hits.points();
    if (!hits.found().isEmpty()) why.add("skills: " + String.join(", ", hits.found()));
    if (hits.found().isEmpty() && (titleStrong || titleWord) && j.searchTerm() != null) score += SEARCH_HIT_POINTS;
    score += experiencePoints(r.wishes(), exp[0], exp[1], why);
    score += placePoints(place, why);
    if (j.postedAt() != null && Duration.between(j.postedAt(), Instant.now()).toDays() <= FRESH_DAYS) score += FRESH_POINTS;
    score += wishPoints(r.wishes(), p, internship, why);
    score = Math.max(0, Math.min(MAX_SCORE, score));

    // Evidence: one of his skills, or a title that fits him in a posting that names no stack he lacks
    boolean evidence = !hits.found().isEmpty() || (titleStrong && !namesOtherStack(r.titles(), p));
    // A job abroad can be one of his matches when he wants to work in its region ("Where I want to work")
    String region = Regions.regionOf(j.location(), place.overseas());
    boolean wantedRegion = region != null && r.wishes().regions().contains(region);
    if (wantedRegion) why.add("in a region you want");
    boolean keep = relevant(j, score, titleBad, place.rejected() && !wantedRegion, evidence, why);
    boolean allowed = j.manual() || !place.rejected();
    return new Match(score, hits.found(), exp[0], exp[1], place.india(), place.remote(), place.overseas(), keep, allowed,
            String.join("; ", why), region);
}
```

Read this method like a recipe. It cleans the text, asks each rule for its points, adds them, and presses the total between 0 and 100. The rules arrive as the parameter `r`. The method does not ask the database anything and does not save anything.

A function whose answer depends only on its inputs, and which changes nothing outside, is a **pure function**. `evaluate` is almost one. The exception is `Instant.now()` in the line about freshness: the same job scored next week can give 5 points less. You will repair that in the exercises.

### One job, worked out by hand

The job: title "Java Developer", place "Pune, India", text "Java, SQL and Docker. 2-4 years of experience.", posted today. The user has the default developer profile from [`application.yml`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/application.yml): Java 15 points and core, SQL 3, Docker 3, experience 0 to 4 years.

| Part | What the code sees | Points |
|---|---|---|
| Title | "java" is a core skill in the title | +30 |
| Java | in the title: 15 + 7 | +22 |
| SQL and Docker | in the text: 3 + 3 | +6 |
| Experience | 2 to 4 fits inside 0 to 4 | +15 |
| Place | Pune is in India | +10 |
| Freshness | posted in the last 3 days | +5 |
| **Total** | | **88** |

Now change one thing at a time. These numbers come from running the real code:

- Posted three weeks ago: **83**.
- The text asks for "8+ years": **38**. The 15 points turn into minus 35.
- Bilal's skills, Python (core) and SQL: **30**. The title gives only 12 for the general word "developer", minus 15 because it names another technology, SQL gives 3, and the years, place and date give 15, 10 and 5.

The second answer of `evaluate` is `keep`: is this job relevant for you at all? The title must not be on the avoid list, the place must be allowed, the score must reach 20, and there must be some evidence, such as one of your skills. Take SQL away from Bilal and the job is not relevant any more.

## When you change your profile

You add a skill. Now every stored score of yours is old. Scoring thousands of jobs while your browser waits would be rude, so the work moves to the background:

**[`RescoreService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/RescoreService.java#L56-L76)** · lines 56–76

```java
/** Runs only after the change was committed, so the new rules are read from the database. */
@TransactionalEventListener(fallbackExecution = true)
public void onProfileChanged(ProfileChangedEvent event) {
    matcher.forgetUser(event.userId());
    rescoreInBackground(event.userId());
}

/** Queues a re-score of every job for the user and returns at once. False when one is already queued. */
public boolean rescoreInBackground(Long userId) {
    if (userId == null || !queued.add(userId)) return false;
    worker.submit(() -> {
        queued.remove(userId);   // a change made while this runs queues another pass
        try {
            int changed = rescoreUser(userId);
            log.info("Re-scored the jobs of user {}: {} score(s) changed", userId, changed);
        } catch (RuntimeException e) {
            log.error("Re-scoring the jobs of user {} failed", userId, e);
        }
    });
    return true;
}
```

Three ideas are packed in here:

1. **An event after the commit.** `@TransactionalEventListener` waits until your change is safely in the database. Without that, the background thread could read your old skills and save old scores again. `forgetUser` throws away the rules kept in memory for the same reason.
2. **One worker, one place in the queue.** `queued.add` answers false when your id is already waiting. Five quick edits lead to one re-score, not five.
3. **Order matters.** The id leaves the queue before the work starts. If you make a change during the work, a new pass is queued. If the line stood at the end, that change would be lost.

The jobs are walked in groups of 500, newest first, each group in its own short transaction. [`JobMatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobMatchService.java) writes a row only when the score, the relevance or the found skills really changed.

## What you see, and testing it

The job page says "Score 88 of 100. A strong match for you." and lists your skills found in the posting. From 70 points it is a strong match, from 50 a fair one. The method also builds a sentence with every reason, such as "title fits; experience 2–4 yrs fits; India". Today only the tests read that sentence. It is not saved and not shown, which is a pity.

Because scoring needs no database and no internet, its tests are short:

**[`MatchServiceTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/service/MatchServiceTest.java#L69-L86)** · lines 69–86

```java
@Test
void otherStackBackendRanksBelowJava() {
    MatchService.Match node = eval("Node.js Backend Developer", "Bengaluru", "Node, Express, MongoDB, microservices, docker");
    MatchService.Match java = eval("Java Backend Developer", "Bengaluru", "Java, Spring Boot, microservices, 2-4 years");
    assertThat(java.score()).isGreaterThan(node.score());
}

@Test
void javascriptIsNotJava() {
    assertThat(eval("Frontend Developer", "Pune", "JavaScript and React").skills()).doesNotContain("java");
}

@Test
void seniorRolesAskingTooMuchAreScoredDown() {
    MatchService.Match junior = eval("Java Developer", "Pune", "Experience: 2-4 years. Java, Spring Boot");
    MatchService.Match senior = eval("Java Developer", "Pune", "Experience: 8 Years. Java, Spring Boot");
    assertThat(junior.score()).isGreaterThan(senior.score() + 30);
}
```

This style is called **testing by example**: one realistic posting, one clear expectation. Look at the last test. It does not say "the score must be 83". It says "the junior job must beat the senior job by more than 30". So you can adjust the price list a little without breaking ten tests, while the promise to the user stays protected.

## Why it is built this way

**Rules, not machine learning.** The class says it in its first line: "Rule-based relevance scoring (no AI)". A learning model needs thousands of examples of "this person liked this job", and a new app has none. Rules work for the first user on the first day, cost nothing to run, and can be explained. The price: rules only know what somebody wrote down. A posting that says "JVM backend" without the word Java gets no Java points.

**Scores are stored, not computed on every page view.** The simple way is to score all jobs whenever you open the page. With thousands of jobs that is slow, and the database could not sort by score. The price is stale numbers. The 5 points for freshness are given when the job is scored and stay until the next re-score, even when the job is a month old.

**Rules are built once per user and kept in memory.** Compiling patterns for every job again would waste time. The price is that somebody must remember to forget them, and that is the job of `forgetUser`.

**Many cores at once.** `evaluateAllFor` spreads jobs over all processor cores with a parallel stream. That is safe only because scoring shares nothing that changes. This is the reward for almost-pure functions.

## When things go wrong

- **A re-score fails.** The error is written to the log with the user's id, and the worker goes on with the next user. Old scores stay visible.
- **The app stops in the middle of a re-score.** The queue lives in memory, so the rest is not finished after a restart. The user has old scores for the older jobs until the next profile change. This is a real gap.
- **A huge posting.** Only the first 12,000 characters are read. The important facts are at the top, and one strange posting cannot slow down everybody.
- **A new job is being scored while your re-score is running.** Both want to write a score. The unique index on user and job in the `job_match` table makes two rows impossible, and `rescoreChangedJobs` leaves missing rows to your own re-score.

## Try it yourself

1. **Easy.** Open [`MatchServiceTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/service/MatchServiceTest.java) and add a test that the job from our table, without a posting date, scores exactly 83. Run `./mvnw -Dtest=MatchServiceTest test`. Then change the 2-4 years to 5-6 in your test, guess the new score first, and check.
2. **Medium.** Make `evaluate` a truly pure function. Give [`MatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/MatchService.java) a `java.time.Clock` in its constructor and use `Instant.now(clock)`. Write a test with `Clock.fixed(...)` that scores the same job on day 3 and on day 4. The difference must be 5.
3. **Hard.** Show the full reason on the job page. Add a column to [`JobMatch.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobMatch.java), fill it in [`JobMatchService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobMatchService.java) (also in the check for "unchanged"), send it with the job details in [`ApiController.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/ApiController.java), and show it in `whyItMatches` in [`job.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/pages/job.js).

## Check yourself

<details><summary>Why does the pattern for "java" look at the characters before and after the word?</summary>

Because "java" is also a part of "javascript". The checks before and after make it a whole-word match. Without them, frontend jobs would get Java points and the list would be wrong for every Java developer.

</details>

<details><summary>Interview: what is a pure function, and what do you gain from it?</summary>

Its result depends only on its inputs, and it changes nothing outside. So you can test it without a database, run it on many threads without locks, and repeat it safely. In this app that means short tests and parallel scoring.

</details>

<details><summary>Why does the re-score start only after the transaction is committed?</summary>

Another thread does the work, and it reads your skills from the database. Before the commit it would still see the old skills and save old scores. After the commit it sees the new ones.

</details>

<details><summary>A user has only generic skills in a posting: SQL, Docker and AWS. How many points can they give?</summary>

At most 8, however many there are, because no core skill was found. In the default profile the three would be 9 points, and the limit cuts them to 8.

</details>

<details><summary>Interview: when would you replace these rules with machine learning?</summary>

When there is enough data about what users opened, saved and applied to, and when the rules clearly miss good jobs. Even then you would keep the rules as the starting point for new users, and compare both on real examples before switching. You would also need a new way to explain a score.

</details>

[← Previous](04-collecting-jobs.md) · [All chapters](../README.md) · [Next →](06-login-and-security.md)
