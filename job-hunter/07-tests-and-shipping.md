[← Previous](06-login-and-security.md) · [All chapters](../README.md) · [Next →](../focus-app/01-big-picture.md)

# 7. Tests and shipping

Writing a feature is half of the work; the other half is knowing that it still works next month, on a computer that is not yours, at three in the night.

> [!NOTE]
> **You will learn**
> - four kinds of tests, with one real example of each
> - how the same program gets different settings on a laptop and on a server
> - how Docker and Caddy put the app on the internet
> - how backups, health checks and logs help when something breaks
>
> **Read it with the code open.** About 25 minutes.

## The problem

Imagine this. You repair a small thing in the scoring on Friday evening. It works on your laptop. You copy it to the server. On Saturday a user writes: "I can see another person's notes".

You did not touch the notes. But you did change a method that the notes also use. Nobody can keep 41,000 lines of code in their head. So before every release something else must check everything again, without getting tired. That is what the tests are for. And after the release, something must watch the app while you sleep.

```mermaid
flowchart LR
  A["Your change"] --> B["Tests"]
  B --> C["Build one jar file"]
  C --> D["Backup on the server"]
  D --> E["New container"]
  E --> F["Health check and logs"]
  F -. "a problem" .-> A
```

## Four kinds of tests

The repository has 173 test files, about 31,000 lines. The last full run executed 1,416 tests in 260 seconds, and all passed. The folders under `src/test/java` have the same names as the folders of the main code, so the test for a class is where you expect it.

### 1. A unit test: one class, no helpers

**[`TotpTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/security/twostep/TotpTest.java#L20-L35)** · lines 20–35

```java
@Test
void theCodesAreTheTestValuesOfRfc6238() {
    // RFC 6238 appendix B, SHA-1, 8 digits: time in seconds -> code
    assertThat(Totp.code(RFC_SECRET, stepOf(59), 8)).isEqualTo("94287082");
    assertThat(Totp.code(RFC_SECRET, stepOf(1111111109L), 8)).isEqualTo("07081804");
    assertThat(Totp.code(RFC_SECRET, stepOf(1111111111L), 8)).isEqualTo("14050471");
    assertThat(Totp.code(RFC_SECRET, stepOf(1234567890L), 8)).isEqualTo("89005924");
    assertThat(Totp.code(RFC_SECRET, stepOf(2000000000L), 8)).isEqualTo("69279037");
    assertThat(Totp.code(RFC_SECRET, stepOf(20000000000L), 8)).isEqualTo("65353130");
}

@Test
void theAppsSixDigitCodeIsTheLastSixDigitsWithLeadingZeros() {
    assertThat(Totp.code(RFC_SECRET, stepOf(59))).isEqualTo("287082");
    assertThat(Totp.code(RFC_SECRET, stepOf(1111111109L))).isEqualTo("081804");
}
```

This test checks the 2-step codes from [chapter 6](06-login-and-security.md). It starts no server and no database, and it finishes in a few milliseconds. The expected numbers were not made by running the code and copying the answer. They come from the official document of the standard. That is important: a test that copies the output of the code only proves that the code does what it does.

### 2. A test with a mock: replace the neighbour

**[`IngestRescoreTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/service/IngestRescoreTest.java#L48-L54)** · lines 48–54

```java
private Job seeAgain(Job job, String listLocation) {
    JobRepository repo = mock(JobRepository.class);
    when(repo.findFirstByUrl(anyString())).thenReturn(Optional.of(job));
    when(repo.findByDedupeKey(anyString())).thenReturn(Optional.of(job));
    new IngestService(repo, matcher).ingest(List.of(sighting(listLocation)));
    return job;
}
```

`IngestService` needs a database to look for known jobs. A **mock** is a stand-in, like an actor who plays the database: "when somebody asks for this address, answer with this job". So the test can create an exact situation in three lines. The danger: a mock says what you told it. If the real database behaves differently, this test does not notice.

### 3. A test through the front door

**[`SecurityRulesTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/security/SecurityRulesTest.java#L160-L196)** · lines 160–166, 187–196

```java
@ParameterizedTest(name = "{0} {1}")
@CsvSource({
        "GET,    /api/admin/users",
        "PATCH,  /api/admin/users/1",
        "POST,   /api/admin/users/1/reset-password",
        "POST,   /api/refresh",
        "POST,   /api/explore",
// ...
        "GET,    /api/export/jobs.csv"
})
void aVisitorGets403OnEveryAdminOnlyEndpoint(String method, String url) throws Exception {
    AppUser visitor = newAccount(UserRole.VISITOR);

    mvc.perform(request(HttpMethod.valueOf(method), url).with(loggedInAs(visitor)).with(csrf())
                    .contentType(MediaType.APPLICATION_JSON).content("{}"))
            .andExpect(status().isForbidden())
            .andExpect(jsonPath("$.error").value(JsonSecurityErrors.NOT_ALLOWED));
}
```

**MockMvc** sends a request through all the filters and controllers, but without a real network. `@ParameterizedTest` runs the same method once for each line of the list. Here 26 admin addresses are tried by a normal visitor, and each one must answer 403. If somebody opens one of them by mistake, the test with that address in its name turns red.

### 4. The whole app with a database in memory

**[`UserDataIsolationTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/userdata/UserDataIsolationTest.java#L40-L107)** · lines 40–49, 95–107

```java
@SpringBootTest(properties = {
        "spring.datasource.url=jdbc:h2:mem:userdata-test;DB_CLOSE_DELAY=-1",
        "spring.config.import=",               // never read the real config/local.yml in tests
        "jobhunter.refresh-cron=-",
        "jobhunter.refresh-on-startup=false",
        "jobhunter.first-run-refresh=false",
        "logging.file.name=",
        "jobhunter.research.downloads-file="
})
class UserDataIsolationTest {
// ...
    @Test
    void aVisitorSeesOnlyHisOwnApplicationsEvenWhenHeAsksForAnotherUsers() throws Exception {
        bilalAppliesWithNotes();

        mvc.perform(get("/api/applications").with(as(asha)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.total").value(0));
        mvc.perform(get("/api/applications").param("userId", String.valueOf(bilal.getId())).with(as(asha)))
                .andExpect(jsonPath("$.total").value(0));          // ?userId= is ignored for a visitor
        mvc.perform(get("/api/applications").with(as(bilal)))
                .andExpect(jsonPath("$.total").value(1))
                .andExpect(jsonPath("$.items[0].events[0].kind").value("APPLIED"));
    }
```

`@SpringBootTest` starts the complete application. The database is **H2 in memory**: a real SQL database that disappears when the tests end. The settings switch off everything that must not happen in a test, such as reading your private file or visiting job websites.

Read the test like a story. Bilal applies for a job. Asha asks for the applications, and even asks with Bilal's id. Asha gets zero. This one test protects the promise that matters most to the users.

It is slower, because the application has to start. That is why there are many small tests and fewer big ones: 42 files in the test folder carry `@SpringBootTest`. Classes with the same settings share one started application, which saves a lot of time.

There are two special kinds as well. [`AlertLinksSafetyTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/source/email/AlertLinksSafetyTest.java) feeds text patterns with one megabyte of nasty input and checks that they stay fast. [`JobsQuerySpeedTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/userdata/JobsQuerySpeedTest.java) asks for one page out of 3,000 jobs and fails when the query takes longer than half a second.

## One program, different settings

On the laptop the app listens only to the laptop itself and uses a small file database. On the server it needs PostgreSQL and a domain. You do not want two versions of the program, so the differences live outside the code:

**[`application.yml`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/application.yml#L9-L56)** · lines 9–16, 54–56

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
```

These are the defaults. A private file, `.jobhunter/local.yml`, may change them. It lies in your user folder and not in the project folder, so a copy or a zip of the project never contains a password. `optional:` means: no file, no problem.

Environment variables are stronger than both. An environment variable is a setting that the operating system hands to a program at its start. Spring turns `SPRING_DATASOURCE_URL` into `spring.datasource.url` by itself.

Many Spring projects use **profiles**, one settings file for each place where the app runs. This app has none. Two places, private file and environment, are enough here, and there is one thing less to forget.

> [!WARNING]
> Never put a password into Git, not even for five minutes. A later commit does not remove it, because Git keeps the history. If it happened, change the password at once. Deleting the line is not enough.

Passwords that the app has to keep, such as the one for a mailbox, are encrypted in the database by [`SecretBox.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/util/SecretBox.java). The key is a separate file, `secret.key`, in the same private folder. So a copy of the database alone does not reveal them. [`PrivateFolderCheck.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/config/PrivateFolderCheck.java) runs at every start and warns when a file inside the project still holds a secret.

## Packing it: Docker

"It works on my laptop" is the oldest excuse in software. **Docker** packs the program together with everything that it needs, here Java 21, into an **image**. A running copy of an image is a **container**. Think of a dabba: whoever carries it, the same lunch arrives.

[`Dockerfile`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/deploy/oracle/Dockerfile) has only a few lines. One of them deserves your attention: `USER app`. The program does not run as root, the all-powerful user. So somebody who breaks into the app is not the master of the container.

One container is not enough. **Docker Compose** starts three together: the database, the app, and Caddy. This is the app's part:

**[`docker-compose.yml`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/deploy/oracle/docker-compose.yml#L24-L53)** · lines 24–42, 49–53

```yaml
app:
  build: .
  restart: unless-stopped
  depends_on:
    db:
      condition: service_healthy
  environment:
    SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/jobhunter
    SPRING_DATASOURCE_USERNAME: jobhunter
    SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
    # Answer the other containers (Caddy), not only itself; this also makes /setup ask for the setup code
    SERVER_ADDRESS: 0.0.0.0
    # Behind Caddy: the visitor's real address and "https" come from Caddy's X-Forwarded-* headers
    SERVER_FORWARD_HEADERS_STRATEGY: native
    # Session cookies only over HTTPS
    SERVER_SERVLET_SESSION_COOKIE_SECURE: "true"
    # The app answers only to its own domain (web/LocalGuardFilter, jobhunter.allowed-hosts)
    JOBHUNTER_ALLOWEDHOSTS: ${DOMAIN:?Put DOMAIN in .env}
    JAVA_TOOL_OPTIONS: ${JAVA_MEMORY:--Xmx1536m}
# ...
  volumes:
    - app-data:/app/data
    - app-private:/home/app/.jobhunter
  expose:
    - "8080"
```

- `depends_on` with `service_healthy` waits until PostgreSQL really answers, not only until it was started.
- `${POSTGRES_PASSWORD}` comes from a file called `.env` on the server. The repository holds only an empty example of it.
- `:?` stops the start with a clear message when a value is missing. A clear stop is better than a strange error an hour later.
- `volumes` are folders outside the container. Containers are thrown away at every update, and volumes stay. Without them, each update would delete all data.
- `expose` names the port for the other containers. There is no `ports:` line, so the app cannot be reached from the internet directly.

Only [`Caddyfile`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/deploy/oracle/Caddyfile) talks to the outside. **Caddy** is a web server that stands in front of the app as a **reverse proxy**, like the reception of an office: visitors speak with reception, and reception passes them on. Caddy also gets the HTTPS certificate and renews it by itself. Its file has four working lines.

## Backup and restore

**[`backup.sh`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/deploy/oracle/scripts/backup.sh#L9-L23)** · lines 9–23

```bash
KIT="$(cd "$(dirname "$0")/.." && pwd)"
cd "$KIT"
STAMP="$(date +%Y-%m-%d-%H%M)"
mkdir -p backups
chmod 700 backups

docker compose exec -T db pg_dump -U jobhunter -d jobhunter -F c > "backups/jobhunter-$STAMP.dump"
docker compose exec -T app tar -C /home/app -czf - .jobhunter > "backups/private-$STAMP.tgz"
chmod 600 "backups/jobhunter-$STAMP.dump" "backups/private-$STAMP.tgz"

# Keep 14 days
find backups -name 'jobhunter-*.dump' -mtime +14 -delete
find backups -name 'private-*.tgz' -mtime +14 -delete

echo "$(date '+%F %T') backup ok: backups/jobhunter-$STAMP.dump ($(du -h "backups/jobhunter-$STAMP.dump" | cut -f1))"
```

This runs every night at 03:00. `pg_dump` writes the whole database into one file. The second line saves the private folder, because a database without `secret.key` has passwords that nobody can open. Files older than 14 days are deleted.

`set -euo pipefail` at the top of the script means "stop at the first error". Without it, a shell script runs happily on after a failure and prints "backup ok" at the end.

A backup that was never restored is only a hope. [`restore.sh`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/deploy/oracle/scripts/restore.sh) brings one back. It asks you to type `yes`, because it replaces everything, and it makes a fresh backup first, in case you chose the wrong file.

## Is it alive?

A web app can be running and still be useless: the page opens, but no new job has come in for three days. So the app tests itself every morning at 07:00, after every full refresh, and whenever the admin asks. There are seven checks. This is one:

**[`HealthChecks.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/health/HealthChecks.java#L297-L312)** · lines 297–312

```java
// ------------------------------------------------------------------ g. the database

public HealthCheck database() {
    long started = System.nanoTime();
    long open = queries.countOpenJobs();
    Duration took = Duration.ofNanos(System.nanoTime() - started);
    Map<String, Long> numbers = new LinkedHashMap<>();
    numbers.put("milliseconds", took.toMillis());
    numbers.put("open jobs", open);
    if (took.compareTo(SLOW_DATABASE) > 0) {
        return Check.DATABASE.result(HealthStatus.FAIL, "Counting the open jobs took " + took.toMillis()
                + " ms (more than " + SLOW_DATABASE.toSeconds() + " s): pages will be slow. Close other heavy "
                + "programs; if it stays slow, restart PostgreSQL.", numbers);
    }
    return Check.DATABASE.result(HealthStatus.PASS, "Answered in " + took.toMillis() + " ms.", numbers);
}
```

Others ask better questions than "does the server answer?". Do the sample searches find jobs? Did every source work lately? Did a company's reader fall from many jobs to zero? Each result is PASS, WARN or FAIL with a sentence that says what to do. A check that crashes counts as FAIL and does not stop the other checks.

When something is wrong, you read the **log**, the diary of the app. Each request that is refused with a message writes one line, such as `Refused GET /api/admin/users (403): You are not allowed to do this`. The code is in [`RefusalLog.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/util/RefusalLog.java). Look at what is *not* written: no password, no request body, and secrets in the text are hidden. Line breaks are removed as well. Otherwise somebody could put a line break into an address and write a false line into your diary.

## Before a release

1. Run all tests: `./mvnw clean test`. The word `clean` matters. Once, pages that had been removed came back, because an old build folder still had them. [`BuildOutputTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/web/BuildOutputTest.java) now stops such a build.
2. Check that no secret is in the files you copy.
3. Make a backup. [`update.sh`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/deploy/oracle/scripts/update.sh) does it for you before it starts the new version.
4. Keep the old jar file under another name, so that you can go back.
5. Start, and watch the log until the app is up. Expect about half a minute without the site.
6. Open the Health card, then try the app like a new visitor in a private window.

## Why it is built this way

**Most tests are small, some are big.** Only big tests would take far longer. Only small tests would miss mistakes between the parts. The price of the mix is judgement: you have to choose the right kind each time.

**H2 in tests, PostgreSQL on the server.** H2 starts in a moment and needs no installation. But it is a different database. The code has a comment about one real difference: the two sort missing dates differently. A library called Testcontainers could start a real PostgreSQL for tests, at the cost of Docker and more time.

**One server, three containers.** No cloud services, no cluster. It is cheap, and one person can understand all of it. The price: if this one machine is down, the site is down.

## When things go wrong

- **The database starts slower than the app.** The connection pool tries again for up to 60 seconds, and [`DatabaseStartupWait.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/config/DatabaseStartupWait.java) writes to the log what it is waiting for.
- **The app crashes.** `restart: unless-stopped` starts the container again.
- **The machine is lost.** The nightly backups are on the same disk, so they are lost too, unless you copied them somewhere else. The deployment guide says so clearly.
- **A new version changes a table.** Hibernate adds missing columns at the start, but it never renames or removes them ([chapter 3](03-database.md)). Going back is not automatic.
- **Nobody ran the tests.** The repository has no automatic test run on every push, and the commands in the deployment guide build without the tests. Today the discipline is yours. The second exercise changes that.
- **The guide has a gap.** It says itself that the Docker files could not be tried on the laptop where they were written. Treat your first deployment as a test, not as a launch.

## Try it yourself

1. **Easy.** In [`TotpTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/security/twostep/TotpTest.java) change one digit of an expected code and run `./mvnw -Dtest=TotpTest test`. Learn to read the message: what was expected, what came, in which line. Then undo it.
2. **Medium.** In your own copy of the repository, add `.github/workflows/tests.yml`: check out the code, set up Java 21, and run `./mvnw -B clean test` on every push. Push, and watch the run in the Actions tab.
3. **Hard.** Add an eighth health check for free disk space, with WARN below 1 GB. You need a new value in the `Check` list, a method in [`HealthChecks.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/health/HealthChecks.java), one line in [`SelfTestService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/health/SelfTestService.java), and a test in [`SelfTestTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/health/SelfTestTest.java). Press "Run self-test now" on the Health card to see it.

## Check yourself

<details><summary>Interview: what is the difference between a unit test and an integration test?</summary>

A unit test checks one class alone, so it is fast and points directly at the mistake. An integration test checks that several parts work together, for example controller, security and database. It is slower, but it finds mistakes between the parts, such as a wrong query.

</details>

<details><summary>When is a mock a bad idea?</summary>

When the behaviour that you want to check is in the thing that you replace. If you test a query with a mocked repository, you test your own invented answer. Use a real database in memory for that.

</details>

<details><summary>Why does the backup contain two files?</summary>

The database holds encrypted secrets, and the key for them is in the private folder. With only the database you get your jobs and accounts back, but the saved mailbox passwords and the 2-step secrets can never be opened again.

</details>

<details><summary>Interview: what does a reverse proxy do?</summary>

It receives all requests from outside and passes them on to the app. It can handle HTTPS, compress the answers, and hide the app and the database from the internet. In this project it is Caddy.

</details>

<details><summary>The site is up, but users say that no new jobs appear. Where do you look first?</summary>

At the Health card: it shows whether the last full refresh is too old, which sources fail, and which company readers dropped to zero. Then in the log, at the lines with WARN from the self-test and the errors of those sources.

</details>

You have now followed one job posting from a company's website into the database, into a score, through the security checks and onto a server. The next part shows a very different kind of program, one that lives on a phone.

[← Previous](06-login-and-security.md) · [All chapters](../README.md) · [Next →](../focus-app/01-big-picture.md)
