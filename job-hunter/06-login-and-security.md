[← Previous](05-scoring.md) · [All chapters](../README.md) · [Next →](07-tests-and-shipping.md)

# 6. Login and security

Security is easiest to understand from the other side: first think like the attacker for one minute, then read the few lines that stop them.

> [!NOTE]
> **You will learn**
> - the row of checks that every request passes before your own code runs
> - how passwords, sessions and 2-step codes really work
> - how the app slows down guessing and refuses changes sent by other websites
> - the check that beginners forget most: does this row belong to this user?
>
> **Read it with the code open.** About 30 minutes.

## The problem

Asha keeps notes in Job Hunter: "HR said the salary is flexible". Bilal has an account too. Bilal is curious, knows how to open the browser's developer tools, and can send any request to the server, not only the ones that the pages offer.

So the server may never think "the page does not show that button, so nobody will do it". The page belongs to the user. Only the server belongs to you.

Compare it with a railway journey. The ticket counter checks who you are once. But the ticket is checked again at the gate and again in the coach, and your ticket opens only your berth. A web app needs the same: who are you, may you be here, and is this berth yours?

```mermaid
flowchart TD
  A["Request"] --> B["LocalGuardFilter: right address? safety headers"]
  B --> C["CSRF check: sent by our own page?"]
  C --> D["SignInGuardFilter: too many wrong tries?"]
  D --> E["Password check (login only)"]
  E --> F["DeviceSessionFilter: signed out from elsewhere?"]
  F --> G["AccountCheckFilter: account still valid?"]
  G --> H["URL rules: right role?"]
  H --> I["Controller and service: your own rows only"]
```

Each box is a **filter**: a small class that sees the request before the controller does. It can pass the request on or answer by itself. Spring Security is a library that is built as a chain of such filters. Job Hunter adds its own links to that chain in one file, [`SecurityConfig.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/SecurityConfig.java).

## Who may open which address

**The attack:** a visitor types an admin address into the browser.

**[`SecurityConfig.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/SecurityConfig.java#L146-L164)** · lines 146–164

```java
.authorizeHttpRequests(rules -> rules
    .requestMatchers(RETIRED_FILES).denyAll()
    .requestMatchers(PUBLIC_PAGES).permitAll()
    // The 2-step step of signing in: nobody is signed in yet (twostep/TwoStepSignInController)
    .requestMatchers(TwoStepSignInController.PUBLIC_ADDRESSES).permitAll()
    .requestMatchers(HttpMethod.POST, "/api/register", "/api/setup", "/api/auth/invite-check").permitAll()
    // (and the site's contact details for the footer of the sign-in pages: web/SiteContactController, and the
    // site's name, texts and suggestions the admin set: web/SiteSettingsController)
    .requestMatchers(HttpMethod.GET, "/api/auth/options", "/api/auth/puzzle", "/api/site/contact",
            "/api/site/settings").permitAll()
    // Only the admin manages users, sources and fetching
    .requestMatchers("/api/admin/**", "/api/mail/**", "/api/channels/**", "/api/export/jobs.csv").hasRole("ADMIN")
    .requestMatchers(HttpMethod.POST, "/api/refresh", "/api/explore", "/api/paste",
            "/api/research/import", "/api/research/upload", "/api/companies/**").hasRole("ADMIN")
    .requestMatchers(HttpMethod.PATCH, "/api/companies/**").hasRole("ADMIN")
    // The pages: the server decides who may open which page (signed out: the login page first)
    .requestMatchers(SEEKER_PAGES).hasRole("VISITOR")
    .requestMatchers(ADMIN_PAGES).hasRole("ADMIN")
    .anyRequest().authenticated())
```

There are two roles. An `ADMIN` manages sources and users. A `VISITOR` is a normal user who looks for a job. The rules are read from top to bottom, and the first one that fits decides.

The most important line is the last: `anyRequest().authenticated()`. Everything that was not named needs a login. If you add a new address next month and forget to write a rule, it is closed to strangers. This is called **secure by default**. With the opposite style, "open unless I close it", one forgotten line is a leak.

Without a login the API answers 401 ("I do not know you"). With a login but the wrong role it answers 403 ("I know you, and you may not").

## Storing passwords

**The attack:** somebody gets a copy of the database and reads all passwords. Most people use the same password in many places, so the damage goes far beyond this app.

**[`SecurityConfig.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/SecurityConfig.java#L112-L135)** · lines 112–135

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}

/**
 * The password login. Spring's default checks "disabled" BEFORE the password, so anybody who types a username
 * would learn that this account exists and is disabled. Here nothing is checked before the password, and the
 * account's status only after it: only somebody who knows the password hears "This account is disabled".
 * It is the app's only AuthenticationProvider bean, so Spring uses it for every password login.
 */
@Bean
public DaoAuthenticationProvider passwordLogins(PasswordEncoder passwordEncoder) {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider(userDetails);
    provider.setPasswordEncoder(passwordEncoder);
    provider.setPreAuthenticationChecks(account -> { });     // nothing before the password check
    AccountStatusUserDetailsChecker statusChecks = new AccountStatusUserDetailsChecker();
    provider.setPostAuthenticationChecks(account -> {
        // A sign-up request that the admin has not approved yet opens its own page (/pending), not "disabled"
        if (account instanceof AppUserDetails details && details.isWaitingForApproval()) throw new AccountPendingException();
        statusChecks.check(account);
    });
    return provider;
}
```

The app never stores a password. It stores a **hash**: the result of a calculation that goes only one way. You can turn the password into the hash, but not the hash back into the password. At login, the typed password is hashed again and the two results are compared.

BCrypt is a hash made for passwords. It is slow on purpose. You do not notice a fraction of a second at login, but somebody who wants to try a billion passwords does. It also mixes a random value, the **salt**, into every hash, so two users with the same password have different hashes.

The second method hides a detail that most people miss. Spring normally checks "is this account disabled?" before the password. Then anybody could type names and learn which accounts exist. Here nothing is said about the account until the password was right.

[`PasswordPolicy.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/protection/PasswordPolicy.java) decides which passwords are allowed: at least 12 characters, at most 72 bytes because BCrypt reads no more, and none of the 10,000 most common ones. There is no "one capital, one symbol" rule. It makes passwords harder to remember, not harder to guess.

## Slowing down guessing

**The attack:** a script tries thousands of passwords for one account, or one common password for thousands of accounts.

**[`LoginThrottle.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/protection/LoginThrottle.java#L34-L152)** · lines 34–38, 139–152

```java
public static final int PUZZLE_AFTER_FAILURES = 3;
public static final int PAUSE_AFTER_FAILURES = 5;
public static final Duration FAILURE_WINDOW = Duration.ofMinutes(15);
public static final Duration PAUSE = Duration.ofMinutes(15);
public static final int MAX_FAILURES_PER_ADDRESS = 20;
// ...
private synchronized Attempt start(String accountKey, String address, Instant now) {
    if (address != null) {
        int addressMistakes = addressFailures.count(address, now) + running(addressChecksRunning, address);
        if (addressMistakes >= MAX_FAILURES_PER_ADDRESS) return new Attempt(accountKey, address, Verdict.ADDRESS_WAITS);
    }
    int mistakes = accountFailures.count(accountKey, now) + running(accountChecksRunning, accountKey);
    if (pauseEnd(accountKey, now).isPresent() || mistakes >= PAUSE_AFTER_FAILURES) {
        return new Attempt(accountKey, address, Verdict.ACCOUNT_PAUSED);
    }
    accountChecksRunning.merge(accountKey, 1, Integer::sum);
    if (address != null) addressChecksRunning.merge(address, 1, Integer::sum);
    Verdict verdict = mistakes >= PUZZLE_AFTER_FAILURES ? Verdict.PUZZLE_FIRST : Verdict.CHECK_PASSWORD;
    return new Attempt(accountKey, address, verdict);
}
```

The limits count two things: the account and the network address. After 3 wrong passwords the browser must solve a small calculation first, which a person never notices because the page does it alone. After 5 within 15 minutes the account is paused for 15 minutes. After 20 wrong passwords from one address, that address must wait.

The clever part is `accountChecksRunning`. Imagine 30 requests that arrive in the same moment. Each one asks "how many mistakes so far?", each one hears "zero", and all 30 pass. This is a **race condition**: the result depends on who is faster. Here a running check already counts as a mistake until its answer is known. The word `synchronized` lets only one thread at a time read and change the counters.

> [!IMPORTANT]
> A limit that is only correct when requests come one after the other is not a limit. When you write "check, then act", always ask what happens when two requests do it together.

## Sessions and devices

**The attack:** somebody uses your open login on a computer in a cyber café, or copies your cookie.

After the login, the server keeps a **session**: a small memory with a random id. The browser gets the id in a **cookie**, a value that it sends back with every request. The settings in [`application.yml`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/application.yml) say that page scripts cannot read this cookie, that other websites cannot send it along, and that the session ends after 8 hours without use. At login the session gets a new id, so an id that somebody planted before is worthless.

But what if you change your password at home while the café computer is still logged in? On every API call and every page the account is looked at again:

**[`AccountCheckFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/AccountCheckFilter.java#L64-L75)** · lines 64–75

```java
private boolean isStillValid(HttpServletRequest request, AppUserPrincipal principal, Authentication authentication) {
    // One lookup per request, shared with PasswordChangeFilter (SignedInAccount)
    Optional<AppUser> found = SignedInAccount.of(request, users, principal.appUserId());
    if (found.isEmpty() || !found.get().isEnabled()) return false;
    AppUser account = found.get();
    // The password changed after this login began: only the browser that changed it was signed in again
    if (principal.passwordVersion() != account.getPasswordVersion()) return false;
    // A password login (AppUserDetails) whose account now signs in with Google only: Google proved that the
    // e-mail belongs to somebody else than the person who set the password (see AppUserService.linkGoogle)
    if (principal instanceof AppUserDetails && isGoogleOnly(account)) return false;
    return hasRole(authentication, account.getRole());
}
```

`passwordVersion` is a counter that goes up with every password change. The old session still carries the old number, so it is over at its next request. The same happens when the admin disables the account or changes its role. The price is one database lookup per request. [`DeviceSessionFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/sessions/DeviceSessionFilter.java) does a similar thing for the "Sign out" button in the device list, but from memory.

"Keep me signed in" works for 30 days with a second cookie. Its value changes at every use. If an old value comes back, two people must have the same cookie, and [`RevocableRememberMe.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/sessions/RevocableRememberMe.java) signs out every device of the account. Better one annoyed user than one silent thief.

## The second step

**The attack:** the password is known, from another leaked website or a colleague who watched you type.

With **2-step login** the password alone is not enough. An app on your phone shows six digits that change every 30 seconds. The phone needs no internet for that. At setup, phone and server share a secret key, and both calculate the same code from the key and the current time.

The time is divided into steps of 30 seconds. [`Totp.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/twostep/Totp.java) puts the step number and the key through HMAC, a hash with a key inside, and cuts the result down to six digits. This is a public standard (RFC 6238), so any authenticator app works. The server then compares:

**[`TwoStepService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/twostep/TwoStepService.java#L223-L231)** · lines 223–231

```java
/** The step whose code this is (now, or one step before or after), or -1. Steps up to lastUsedStep never count. */
private static long matchingStep(byte[] secret, String code, long lastUsedStep) {
    if (!APP_CODE.matcher(code).matches()) return -1;
    long now = Totp.stepAt(Instant.now());
    for (long step = now - ALLOWED_CLOCK_STEPS; step <= now + ALLOWED_CLOCK_STEPS; step++) {
        if (step > lastUsedStep && Totp.sameCode(Totp.code(secret, step), code)) return step;
    }
    return -1;
}
```

Three decisions sit in these lines. One step before and after also counts, because phone clocks are a little off. A step that was used already never counts again, so a code seen over your shoulder is dead. And `sameCode` compares in constant time: it does not stop at the first wrong digit, because the time of the answer would tell how many digits were right.

After 10 wrong codes within 15 minutes, no code of that account is checked for a while. For a lost phone there are 10 recovery codes, stored as BCrypt hashes. For the admin, 2-step login is required and cannot be turned off.

## Changes sent by another website

**The attack:** you are logged in to Job Hunter. In another tab you open a page that quietly sends a form to Job Hunter. Your browser adds your cookies by itself, so the request looks like yours. This is **CSRF**, cross-site request forgery.

**[`api.js`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/resources/static/js/common/api.js#L24-L67)** · lines 24–34, 59–67

```js
// Spring Security keeps a CSRF token in the XSRF-TOKEN cookie. Every change (POST, PUT, PATCH, DELETE) sends it back
// in the X-XSRF-TOKEN header. Another website cannot read our cookies, so it cannot send changes in the user's name.
async function readCsrfCookie() {
  if (window.cookieStore) {                         // the modern cookie API (Chrome, Edge, Safari; https or localhost)
    const cookie = await window.cookieStore.get('XSRF-TOKEN');
    return cookie ? cookie.value : '';
  }
  const prefix = 'XSRF-TOKEN=';                     // other browsers
  const cookie = document.cookie.split('; ').find(c => c.startsWith(prefix));
  return cookie ? decodeURIComponent(cookie.slice(prefix.length)) : '';
}
// ...
async function api(path, opts = {}) {
  const method = opts.method || 'GET';
  const headers = {};
  let body;
  if (method !== 'GET' && state.viewAs && PERSONAL_CHANGE.test(path)) { toast(VIEW_AS_READ_ONLY); throw new Error(VIEW_AS_READ_ONLY); }
  if (method !== 'GET') headers['X-XSRF-TOKEN'] = await csrfToken();
  if (opts.file !== undefined) { body = opts.file; headers['Content-Type'] = 'application/octet-stream'; }
  else if (opts.body !== undefined) { body = JSON.stringify(opts.body); headers['Content-Type'] = 'application/json'; }
  const r = await fetch(path, { method, headers, body });
```

The server puts a random token into a cookie that our own pages may read. For every change, the page copies the token into a header. Another website can make your browser *send* the cookie, but it cannot *read* it, so it cannot fill the header. No matching header, no change.

There is a second fence. [`LocalGuardFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/LocalGuardFilter.java) looks at the `Origin` header, in which the browser itself writes which page sent the request. And the session cookie has `SameSite=Lax`, a third fence. Three simple checks are better than one clever check, because each can fail in its own way.

## Your rows, not mine

**The attack:** Bilal changes one of Bilal's own skills, looks at the request, and sees the number 41 in the address. Bilal tries 40.

No login rule helps here. Bilal is logged in, has the right role, and uses an allowed address. Only the code that loads the row can stop it:

**[`ProfileService.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/service/ProfileService.java#L201-L214)** · lines 201–214

```java
/** Changes one of the user's own skills; another user's skill id is "not found". */
@Transactional
public Optional<Skill> update(Long userId, Long skillId, SkillInput in) {
    Optional<Skill> found = skills.findByIdAndUserId(skillId, userId);
    if (found.isEmpty()) return found;
    Skill s = found.get();
    if (in.weight() != null) s.setWeight(clamp(in.weight(), MIN_WEIGHT, MAX_WEIGHT));
    if (in.core() != null) s.setCore(in.core());
    if (in.searchable() != null) s.setSearchable(in.searchable());
    if (in.aliases() != null) s.setAliases(cleanAliases(in.aliases()));
    skills.save(s);
    profileChanged(userId);
    return found;
}
```

`findByIdAndUserId` asks the database for the skill with this id **and** this owner. If the skill belongs to Asha, the answer is empty, and Bilal gets "404 not found". That is better than "403 forbidden", which would tell Bilal that skill 40 exists.

Where does `userId` come from? Never from the request. [`CurrentUser.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/CurrentUser.java) takes it from the login. The admin may add `?userId=` to look at another user's data, and for a visitor this parameter is ignored. This kind of hole has a name, **IDOR** (insecure direct object reference), and it is one of the most common bugs in real apps.

## Safety headers

**The attack:** a job description from outside contains a script, or another website shows your app inside an invisible frame and makes you click on it. The first is called XSS, the second clickjacking.

**[`LocalGuardFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/LocalGuardFilter.java#L76-L93)** · lines 76–93

```java
protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
        throws ServletException, IOException {
    // First of all, so that the refusals below carry them too
    res.setHeader("Referrer-Policy", REFERRER_POLICY);
    res.setHeader("X-Content-Type-Options", "nosniff");
    res.setHeader("X-Frame-Options", "DENY");
    res.setHeader("Content-Security-Policy", CONTENT_SECURITY_POLICY);
    String host = req.getHeader("Host");
    if (host == null || !allowedHosts.contains(host.toLowerCase(Locale.ROOT))) {
        refuse(req, res, "Open the dashboard at http://localhost:" + port);
        return;
    }
    if (!READ_ONLY_METHODS.contains(req.getMethod()) && !isSentByThisApp(req.getHeader("Origin"))) {
        refuse(req, res, "Request refused: it was not sent by a page of this app");
        return;
    }
    chain.doFilter(req, res);
}
```

A header is an instruction for the browser. The Content-Security-Policy says: run scripts only from this app, and let nobody put this app into a frame. Even if a script slips into a text, the browser refuses to run it. The headers are set before anything else, so refused requests carry them too.

## Why it is built this way

**Sessions instead of tokens like JWT.** A JWT is a signed note that the browser carries, and the server remembers nothing. That is nice with many servers, but you cannot easily take a note back. This app wants "sign out everywhere" to work at once. The price: sessions live in the memory of one server, and a restart ends them.

**Counters in memory instead of the database.** It is fast and simple for one app on one machine. The comment in the class says openly that a restart forgets the counts. With two servers, the counts would have to move to a shared place.

**All address rules in one class.** You could also write a rule on each controller method. Then you would have to open every controller to answer "what is public?". One list can be read in a minute.

## When things go wrong

- **An honest user forgets the password.** The pause ends by itself after 15 minutes, and the admin can unlock the account earlier.
- **Too many different names are tried.** The counters keep at most 10,000 keys, so a flood cannot fill the memory.
- **A name without an account is tried.** It is counted and paused the same way, with the same message and the same answer time, so nobody learns which accounts exist.
- **The first start on a public server.** Whoever opens the setup page first would become admin. So there the page asks for a code that only the owner can read in the server's log ([`SetupCode.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/SetupCode.java)).

## Try it yourself

1. **Easy.** Open [`SecurityRulesTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/security/SecurityRulesTest.java) and add the line `"GET,    /api/admin/security-log",` to the list of admin-only addresses. Run `./mvnw -Dtest=SecurityRulesTest test`. Then add `"GET, /api/skills"` and read the failure: why does that one not give 403? Remove it again.
2. **Medium.** Add the header `Cross-Origin-Opener-Policy: same-origin` in [`LocalGuardFilter.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/web/LocalGuardFilter.java), and one line that expects it in [`SecurityHeadersTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/security/SecurityHeadersTest.java). Write the test line first, see it fail, then add the header.
3. **Hard.** Let the login counters survive a restart. Create an entity and a repository for wrong passwords, and use them in [`LoginThrottle.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/main/java/com/jobhunter/security/protection/LoginThrottle.java) instead of the maps. All tests in [`SignInThrottleTest.java`](https://github.com/sandeep-kumar1215/job-hunter/blob/2178cf5cec8e58e917a273878ab67d62cc6e2343/src/test/java/com/jobhunter/security/SignInThrottleTest.java) must still pass, also the ones that send 30 requests at once. That is the difficult part.

## Check yourself

<details><summary>Interview: what is the difference between authentication and authorization?</summary>

Authentication answers "who are you?": password, 2-step code, session. Authorization answers "may you do this?": the URL rules by role and the check that a row belongs to you. A failure of the first is 401, of the second 403 or, for foreign rows, 404.

</details>

<details><summary>Why is a slow hash like BCrypt good for passwords, while SHA-256 is fine for a random token?</summary>

People choose passwords that can be guessed, so every guess must cost time. A long random token cannot be guessed at all, however fast the hash is. The app uses SHA-256 for its trusted-browser tokens and BCrypt for passwords and recovery codes.

</details>

<details><summary>The page hides the admin buttons for a visitor. Why is that not enough?</summary>

The page runs on the visitor's computer, and requests can be sent without it. Hiding buttons is only comfort. The server checks the role for every request.

</details>

<details><summary>Interview: how does a CSRF token stop another website?</summary>

The browser sends cookies along by itself, but it does not let another website read them. The token must also be in a header, and only a page that can read the cookie can fill it. So the forged request has the cookie but not the header, and it is refused.

</details>

<details><summary>You write a new endpoint, DELETE /api/notes/{id}. Which checks do you need?</summary>

A login (it comes by default through the last URL rule), the CSRF token (also by default for every change), and one that nobody adds for you: load the note by its id and the id of the current user, and answer 404 when it is not theirs. Then write a test in which a second user tries it.

</details>

[← Previous](05-scoring.md) · [All chapters](../README.md) · [Next →](07-tests-and-shipping.md)
