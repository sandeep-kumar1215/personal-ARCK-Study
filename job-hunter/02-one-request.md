[← Previous](01-big-picture.md) · [All chapters](../README.md) · [Next →](03-database.md)

# 2. One request, from the button to the database and back

If you can follow one request through all the layers, you can find your way in almost any web application.

> [!NOTE]
> **You will learn**
> - what each layer does: page script, controller, service, repository
> - what dependency injection is, seen in real code
> - where wrong input is stopped, and how the user hears about it
> - why the whole page of jobs comes from one query
>
> **Read it with the code open.** About 25 minutes.

## The problem

Ravi opens the Jobs page and types "java" in the search box. He types fast: j, a, v, a. Then he presses the button "Remote".

This small moment is full of traps. Should the app send four requests for four letters? What if the answer for "ja" arrives after the answer for "java"? What if somebody changes the address by hand and asks for a million jobs? What if a job title contains HTML code? The code answers each of these questions in a different layer.

## The path

```mermaid
sequenceDiagram
  participant P as Page script
  participant G as Security filters
  participant C as ApiController
  participant S as UserJobService
  participant Q as JobPageQueryImpl
  participant D as Database
  P->>G: GET /api/jobs?q=java&where=remote
  G->>C: signed in, allowed
  C->>S: page(user, filter, 0, 30)
  S->>Q: pageForUser
  Q->>D: one query for the rows
  D-->>Q: 30 rows
  Q-->>C: Page of JobRow
  C-->>P: JSON with items and total
```

Think of a railway ticket counter. The guard at the door checks your ID. The clerk reads your form and refuses a bad one. The office applies the rules. The record room finds the papers. Each person has one job, and you know whom to ask when something is wrong. These are the **layers**.

## The code

### 1. The search box waits

**[`jobs.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/pages/jobs.js#L443-L456)** · lines 443–456

```js
// ================================================================ the search box
// The list follows the box once typing pauses (SEARCH_PAUSE_MS). Only a finished search is sent with record=1, and
// only that one counts for the search backlog (the server logs it): Enter, the Search button, or no typing for
// FINISHED_PAUSE_MS. Never one per key: "p", "py", "pyt" ... on the way to "python developer" are not searches.
const searchTimers = { pause: null, finished: null };
let lastRecorded = '';

function searchTyped() {
  jobs.descriptions = false;             // a new search starts precise (descriptionNote)
  clearTimeout(searchTimers.pause);
  clearTimeout(searchTimers.finished);
  searchTimers.pause = setTimeout(() => reloadJobs(false), SEARCH_PAUSE_MS);
  searchTimers.finished = setTimeout(finishSearch, FINISHED_PAUSE_MS);
}
```

`searchTyped` runs on every key. It cancels the old timers and starts new ones. So the list is loaded only when the typing stops for 400 milliseconds. This trick is called **debounce**. Without it, typing "java" would send four requests, and three of them would be useless work for the server.

The second timer waits 2.5 seconds. It decides that the search is *finished*. Only a finished search is counted by the server as something people look for. Without this, the statistics would be full of "p", "py" and "pyt".

### 2. The page asks

**[`jobs.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/pages/jobs.js#L152-L172)** · lines 152–172

```js
/** Loads the pager's current page of jobs; record: see jobQuery. */
async function loadJobs({ record = false } = {}) {
  const myReq = ++jobs.req;              // a newer request always wins (no stale results)
  showFiltersForList();
  const q = $('#q').value.trim();
  setLoading(true);
  try {
    const data = await api(viewAsUrl('/api/jobs?' + jobQuery(record)));
    if (myReq !== jobs.req) return;
    const sameJobs = jobs.shownQ === q && sameIds(data.items);
    jobs.shownQ = q;
    $('#jobsSubtitle').textContent = jobsSubtitle(data);
    showActiveFilters(data);
    showSearchNote(data, q);
    jobsPager.show(data);
    if (sameJobs) return;                // the finished search found what the list shows: keep the cards as they are
    $('#jobs').replaceChildren(...data.items.map(jobCard));
    if (data.total === 0) $('#jobs').append(empty(emptyJobsTitle(data), emptyJobsHint(data)));
  } catch (err) { if (myReq === jobs.req) toast('Could not load jobs: ' + err.message); }
  finally { if (myReq === jobs.req) setLoading(false); }
}
```

`myReq` is a ticket number. Each call takes the next number. When the answer arrives, the function checks: is my number still the newest? If not, it stops. Why? The internet does not promise that answers come in the order of the questions. Without this line, a slow answer for "ja" could replace the correct list for "java".

`finally` runs in both cases, success or error, so the page never stays in the "Loading" state.

The filters are also written into the address of the page, such as `/jobs?q=java&where=remote`. So the Back button, a refresh and a bookmark all work.

### 3. The controller reads the form

**[`ApiController.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/ApiController.java#L188-L217)** · lines 188–192, 198–200, 206–217

```java
@GetMapping("/jobs")
public Map<String, Object> jobs(@RequestParam(defaultValue = "ACTIVE") String status,
                                @RequestParam(defaultValue = "0") int minScore,
                                @RequestParam(required = false) String mode,
                                @RequestParam(required = false) String source,
// ...
                                @RequestParam(defaultValue = "0") int page,
                                @RequestParam(defaultValue = "50") int size,
                                @RequestParam(required = false) Long userId,
// ...
                                @RequestParam(name = "desc", defaultValue = "false") boolean descriptions) {
    Long viewer = currentUser.viewUserId(userId);
    // No control characters (PostgreSQL refuses a NUL); SearchWords makes each word's LIKE pattern safe itself
    String typed = SearchText.withoutControlCharacters(q);
    boolean relevantOnly = matchSkills(viewer, mode, JobFilter.isSearch(typed));
    JobFilter filter = JobFilter.of(status, minScore, relevantOnly, source, foundBy, days, typed, company, sort, where)
            .withLocation(location).withExperience(exp).withJobType(type).withCompanyPhrase(typed);
    boolean companyNamed = filter.isSearch() && jobs.anyOpenJobAtCompany(filter.companyPhrase());
    filter = filter.withDescriptions(descriptions || !companyNamed);
    // A page number too large for the database query is the last one it can reach (an empty page, not an error)
    int pageNumber = PageResult.safePage(page, UserJobService.MAX_PAGE_SIZE);
    Page<JobRow> p = userJobs.page(viewer, filter, pageNumber, size);
```

A **controller** is the class that receives an HTTP request. `@GetMapping("/jobs")` connects the address to this method. Each `@RequestParam` is one value from the address. Spring converts the text `"30"` into the number 30 for you, and uses `defaultValue` when the value is missing. If someone sends `page=abc`, the method is never called and the answer is the status 400, which means "your request is wrong".

Three lines are about safety:

- `currentUser.viewUserId(userId)` decides whose data this is. For a visitor the `userId` in the address is ignored, and the person who is logged in is used. If the code trusted the address, anybody could read another person's list by changing one number.
- `JobFilter.of(...)` and the `with...` methods turn loose texts into one checked object. A value like `exp=100` throws an error with a clear message.
- `safePage` keeps the page number in a range the database can reach.

Notice what is *not* here: no SQL and no rules about scores. A controller translates between HTTP and Java.

### 4. The service, and dependency injection

**[`UserJobService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/UserJobService.java#L30-L62)** · lines 30–31, 45–62

```java
@Service
public class UserJobService {
// ...
    private final JobRepository jobs;
    private final UserJobRepository userJobs;
    private final JobMatchRepository matches;
    private final ApplicationTracker tracker;

    public UserJobService(JobRepository jobs, UserJobRepository userJobs, JobMatchRepository matches, ApplicationTracker tracker) {
        this.jobs = jobs;
        this.userJobs = userJobs;
        this.matches = matches;
        this.tracker = tracker;
    }

    /** One page of the user's Jobs list: one query for the rows (with his score and status) and one for the total. */
    @Transactional(readOnly = true)
    public Page<JobRow> page(Long userId, JobFilter filter, int page, int size) {
        PageRequest request = PageRequest.of(Math.max(0, page), Math.min(MAX_PAGE_SIZE, Math.max(1, size)));
        return jobs.pageForUser(userId, filter, request);
    }
```

This class needs four other objects. It does not write `new JobRepository()`. It asks for them in its constructor, and Spring passes them in. This is **dependency injection**: you say what you need, and someone else brings it.

Why is this useful? A test can pass in a fake. And if the way a repository is built changes, this class does not change. The fields are `final`, so nobody can replace them later by mistake.

`Math.min(MAX_PAGE_SIZE, Math.max(1, size))` is a small and important line. Somebody may ask for a million rows. The answer has at most 200. Never trust a number from outside, even when your own page always sends 30.

### 5. The repository builds the question

**[`JobPageQueryImpl.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/repo/JobPageQueryImpl.java#L42-L196)** · lines 42–48, 181–196

```java
private static final String FROM = """
         from Job j
         left join JobMatch m on m.jobId = j.id and m.userId = :userId
         left join UserJob u on u.jobId = j.id and u.userId = :userId
        """;
private static final String SELECT_ROWS = "select new com.jobhunter.userdata.JobRow(j, m, u)";
private static final String SELECT_COUNT = "select count(j)";
// ...
private static Conditions conditionsFor(Long userId, JobFilter f) {
    Conditions c = new Conditions(userId);
    // A job made from somebody's application e-mail ("Application at Acme") is listed only for that person
    c.add("(j.source <> 'email:application' or u.id is not null)");
    if (f.status() != null) addListCondition(c, f.status());
    if (f.activeOnly()) c.add("(u.status is null or (u.hidden = false and u.status <> com.jobhunter.model.JobStatus.REJECTED))");
    // A closed posting leaves every job list at once (service.ClosedJobService); the user's own lists (saved,
    // hidden, application stages) keep showing it
    if (f.openJobsOnly()) c.add("j.closedAt is null");
    addPlaceCondition(c, f);
    if (f.relevantOnly()) c.add(f.where() == JobFilter.Where.INDIA ? "m.relevant = true" : RELEVANT_OR_ABROAD_WITH_SKILLS);
    if (f.experience() != JobFilter.Experience.ANY) addExperienceCondition(c, f.experience());
    if (f.jobType() != null) c.add("j.jobType = :jobType", "jobType", f.jobType());
    // Scores are 0-100, so a minimum of 0 needs no condition. The plain column (no coalesce around it) lets the
    // database use the (user, score) index; a job without a score row fails the test, as a score of 0 would.
    if (f.minScore() > 0) c.add("m.score >= :minScore", "minScore", f.minScore());
```

A **repository** is the only place that talks to the database. The language here is **JPQL**: it looks like SQL, but it names Java classes and fields and not tables and columns.

The first part joins three things: the shared job, this user's score, and this user's own state. `left join` means "keep the job, even if the other side has no row". That matters: users have no state row for a job they never touched. With a normal `join` all new jobs would vanish.

The second part adds one condition for each filter that is in use. No filter, no condition. The values travel separately as parameters (`:source`, `:minScore`). What the user types is never glued into the query text. That is the protection against **SQL injection**, an attack where typed text becomes part of the command.

A comment in this class gives the reason for building the query in pieces. A single fixed query with many optional conditions was about twice as slow on PostgreSQL with 5,000 jobs.

### 6. The answer gets its shape

**[`ApiController.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/ApiController.java#L87-L292)** · lines 87–93, 285–292

```java
public record JobView(Long id, String title, String company, String location, String url, String source,
                      String sourceDetail, String alsoSeenIn, int score, String skills, Integer expMin, Integer expMax,
                      boolean remote, String salary, Instant postedAt, Instant firstSeen, String status, String notes,
                      String snippet, String companyPay, String javaFit, boolean relevant, String foundBy, boolean stale,
                      String researchRank, int contacts, boolean saved, boolean hidden, boolean closed,
                      Boolean overseas, String region, Integer expMinYears, Integer expMaxYears, String jobType,
                      String regionLabel) {}
// ...
/** The rows as the dashboard shows them; the contact counts come from ONE grouped query. */
List<JobView> views(Long userId, List<JobRow> rows) {
    Map<Long, Integer> counts = contactCounts(userId, rows);
    boolean javaSkills = !rows.isEmpty() && hasJavaSkill(profile.list(userId));
    List<JobView> out = new ArrayList<>();
    for (JobRow row : rows) out.add(view(row, counts, javaSkills));
    return out;
}
```

`JobView` is a **DTO**, a data transfer object: a class whose only job is to describe what goes over the wire. The database class `Job` has more fields, such as old columns that are kept for old data. If the controller returned `Job` directly, every new database column would appear in the public answer without anybody deciding it. Spring turns the record into **JSON**, the text format that both Java and JavaScript understand.

Look at `contactCounts`. It asks once for the whole page: "how many contacts for these 30 jobs?" It does not ask 30 times. [Chapter 3](03-database.md) explains why this is so important.

### 7. The page draws the cards

**[`ui.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/common/ui.js#L11-L29)** · lines 11–29

```js
/** A new element: attrs are class, text, on<event> handlers or any attribute; kids are elements or texts. */
function el(tag, attrs = {}, ...kids) {
  const e = document.createElement(tag);
  for (const [k, v] of Object.entries(attrs)) {
    if (v == null || v === false) continue;
    if (k === 'class') e.className = v;
    else if (k === 'text') e.textContent = v;
    else if (k.startsWith('on') && typeof v === 'function') e.addEventListener(k.slice(2), v);
    else e.setAttribute(k, v === true ? '' : v);
  }
  for (const kid of kids.flat()) if (kid != null && kid !== false) e.append(kid instanceof Node ? kid : document.createTextNode(String(kid)));
  return e;
}

const safeHref = url => (/^(https?:\/\/|mailto:)/i.test(url || '') ? url : null);
/** A link that opens in a new tab, or plain text when the address is not a web or mail address. */
function link(url, text, cls) {
  const href = safeHref(url);
  return href ? el('a', { href, target: '_blank', rel: 'noopener noreferrer', class: cls, text }) : el('span', { text });
```

`el` is the project's small replacement for a framework. It builds one HTML element. The important word is `textContent`. Job titles come from strangers on the internet. If a title contains `<script>`, `textContent` shows it as harmless letters. With `innerHTML` the browser would run it. That attack is called **XSS**.

`safeHref` accepts only `http`, `https` and `mailto`. A link that starts with `javascript:` becomes plain text.

The cards themselves are built in [`job-cards.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/parts/job-cards.js) with this function.

### 8. When something is refused

**[`ApiController.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/ApiController.java#L157-L162)** · lines 157–162

```java
@ExceptionHandler(IllegalArgumentException.class)
public ResponseEntity<Map<String, String>> badRequest(IllegalArgumentException e, HttpServletRequest request) {
    String message = e.getMessage() == null ? "Invalid request" : e.getMessage();
    RefusalLog.write(request, HttpStatus.BAD_REQUEST, message);
    return ResponseEntity.badRequest().body(Map.of("error", message));
}
```

`@ExceptionHandler` catches an error that any method of this controller throws. The deeper code can say `throw new IllegalArgumentException("exp must be intern, 0-1, ...")` and forget about HTTP. This one method turns it into status 400 with a small JSON message, and writes one line to the log.

On the other side, [`api.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/common/api.js) reads the status. 401 means "not logged in", so it opens the login page. 403 means "not allowed". Any other error becomes a JavaScript `Error` with the server's message, and `loadJobs` shows it at the bottom of the screen.

> [!IMPORTANT]
> The page hides buttons that a user may not use. That is comfort, not security. Anyone can send a request without your page. Every check that matters is on the server. [Chapter 6](06-login-and-security.md) is about those checks.

## One query for the page

How do we know the code stays fast next year? There is a test for it. [`JobsPageQueryTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/userdata/JobsPageQueryTest.java) creates 5,000 jobs and scores for 3 users. It loads one page of 50 jobs and records each SQL command. The table of jobs must be read exactly twice: once for the rows and once for the total. The whole request may send at most 5 commands. If someone adds a query inside the loop, the count jumps to 50 or more and the test fails.

A total is needed for "Showing 1 to 30 of 412". Sometimes the second query is skipped. When the first page is not full, its size is already the total.

## Why it is built this way

**Layers instead of one big method.** You could write SQL in the controller. For three pages that is even faster to write. The cost comes later: the rule "at most 200 rows" would be copied into each place that lists jobs.

**A query made of parts instead of one fixed query.** A fixed query in an annotation is easier to read. Here it was slower. The price is more Java code, so all parts are kept in one class.

**A counter instead of cancelling.** The browser could also cancel the old request. The counter is one line and always correct. The cost: the server still finishes work that nobody needs.

## When things go wrong

- **The database is busy.** A request waits at most 10 seconds for a free connection (`connection-timeout` in `application.yml`). Then it fails with a clear error and does not hang.
- **The words look like a company name, but nothing is found.** Such a search leaves out the long descriptions at first. With 0 results the controller tries once more and includes them.
- **The session ended.** The API answers 401 and the page goes to the login, once, even if several requests fail together.
- **What is weak here.** `ApiController` has 19 objects in its constructor and handles jobs, skills, companies and more. It would be easier to read as several controllers. And a wrong `status` value gives a message that contains the name of a Java class, which a user should not see.

## Try it yourself

Sign in as the admin and use **Jobs** in the admin menu. It uses the same script and the same API.

1. **Easy.** In [`jobs.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/pages/jobs.js) change `JOBS_PAGE_SIZE` from 30 to 10. Restart and open the page. Check the number of pages, and find `size=10` in the Network tab of the browser tools (F12).
2. **Medium.** In [`job-cards.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/parts/job-cards.js) add a chip "New" for jobs that were first seen in the last 24 hours. The value is `j.firstSeen`. Look at how the chip for `j.salary` is made, and return `null` when there is nothing to show.
3. **Hard.** Add a filter `salaried=true` that lists only jobs with a salary text. You need a `@RequestParam` in [`ApiController.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/ApiController.java), one more value in [`JobFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/userdata/JobFilter.java), and one condition in [`JobPageQueryImpl.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/repo/JobPageQueryImpl.java) (`j.salaryText is not null`). Test it with `/api/jobs?salaried=true` in the address bar while you are signed in.

## Check yourself

<details><summary>What would happen without the line "if (myReq !== jobs.req) return"?</summary>

When two requests are on the way, the slower one wins, because it draws last. The user would see results for an old search under the new words.

</details>

<details><summary>Why is the maximum page size checked in the service and not only in the page script?</summary>

The script runs on the user's computer, so the user can change it or skip it. Only a check on the server is sure to run.

</details>

<details><summary>Interview question: what is dependency injection, in two sentences?</summary>

A class does not create the objects it needs; it receives them, usually through its constructor. This keeps classes loosely connected and makes them easy to test with fakes.

</details>

<details><summary>Interview question: why return a DTO and not the entity?</summary>

The answer stays stable when the table changes, private or old columns do not leak, and you can combine data from several tables. The cost is one more class and the code that copies the values.

</details>

<details><summary>Why is it a left join and not an inner join with the user's own state?</summary>

A row in that table exists only after the user did something with the job. An inner join would show only jobs the user already touched, and a new user would see an empty page.

</details>

[← Previous](01-big-picture.md) · [All chapters](../README.md) · [Next →](03-database.md)
