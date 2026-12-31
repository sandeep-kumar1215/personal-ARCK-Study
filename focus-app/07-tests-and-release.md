[← Previous](06-backup-and-google.md) · [All chapters](../README.md) · [Next →](../production.md)

# 7. Tests, building and shipping

26 tests that run in seconds on a laptop let you change this app without fear. The rest of the chapter is about the way from your code to somebody else's phone.

> [!NOTE]
> **You will learn**
> - how to write code so that testing it is easy
> - how to test network code without a network
> - what the build does, and why the signing key is precious
> - which tests are missing, and why that is said openly
>
> **Read it with the code open.** About 20 minutes.

## The problem

You want to improve how reminders repeat. You change three lines. Does "Monday to Friday" still work? Does it still work on the day when the clocks change in New York? On 29 February?

You could install the app, move the clock of the phone, wait, look, and move the clock again. For every change. Nobody does that for long. After a month you are afraid to touch the file, and code that people are afraid of gets worse every year.

## Two kinds of tests

```mermaid
flowchart LR
  A["Your change"] --> B["Unit tests on the laptop: 26, seconds"]
  B --> C["Device test on a phone: 1, minutes"]
  C --> D["Try it by hand: ringing, calls, restart"]
  D --> E["APK for users"]
```

The fast ones come first, and there are many of them. The slow ones come later, and there are few. You find most mistakes in the cheapest place.

## Code that can be tested

You have already met `CallRules`, `AppRules`, `ReminderTimes`, `QuietTimes`, `EventTimes`, `SyncRules` and `Stats`. They have two things in common: no import from Android, and no hidden questions such as "what time is it?". Everything comes in through the parameters.

**[`RulesTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/RulesTest.kt#L16-L33)** · lines 16–33

```kotlin
class RulesTest {
    @Test fun sameLineInDifferentFormatsMatches() {
        assertTrue(CallRules.sameNumber("+91 98765 43210", "098765-43210"))
        assertTrue(CallRules.sameNumber("9876543210", "+919876543210"))
    }

    @Test fun differentOrShortNumbersDoNotMatch() {
        assertFalse(CallRules.sameNumber("9876543210", "9876543211"))
        assertFalse(CallRules.sameNumber("100", "9876543100"))
        assertFalse(CallRules.sameNumber("", ""))
    }

    @Test fun onlyAllowedOrRepeatCallersRing() {
        assertTrue(CallRules.shouldRing("+919876543210", listOf("9876543210"), emptyList()))
        assertTrue(CallRules.shouldRing("9000000001", emptyList(), listOf("+919000000001")))
        assertFalse(CallRules.shouldRing("9000000001", listOf("9876543210"), emptyList()))
        assertFalse(CallRules.shouldRing("", listOf("9876543210"), listOf("")))
    }
```

Each test has a name that is a sentence. When it fails, the report says `onlyAllowedOrRepeatCallersRing`, and you know what is broken before you read a single line.

Look at *which* cases were chosen. One normal case, and then the dangerous edges: numbers that are too short, numbers that are nearly equal, and the empty one. The last line, `shouldRing("", ..., listOf(""))`, is about two hidden callers. Nobody thinks of that while writing the function. That is why you write such tests while you still remember the danger.

## Testing time

**[`RulesTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/RulesTest.kt#L52-L59)** · lines 52–59

```kotlin
@Test fun repeatingReminderKeepsClockTimeAndSkipsMissedDays() {
    val zone = ZoneId.of("America/New_York")
    val at = ZonedDateTime.of(2026, 3, 7, 9, 0, 0, 0, zone) // the clocks change on 8 March
    val now = at.plusDays(2).plusHours(1)
    val next = ReminderTimes.next(at.toInstant().toEpochMilli(), Repeat.DAILY, now.toInstant().toEpochMilli(), zone)
    assertEquals(at.plusDays(3).toInstant().toEpochMilli(), next)
    assertNull(ReminderTimes.next(0, Repeat.NONE, 1, zone))
}
```

8 March 2026 was the day on which the clocks in New York were changed. The test starts on the 7th, pretends to be on the 9th at 10 o'clock, and expects the next reminder on the 10th at 9 o'clock *by the clock*. If somebody replaces `plusDays(1)` by "plus 24 hours", this test fails at once, even on a laptop in India, where the clocks are never changed.

The trick is again the parameter list: `now` and `zone` are handed in. If the function asked for the time itself, you could only test it on one day of the year.

> [!IMPORTANT]
> If a piece of code is hard to test, do not look for a cleverer test tool first. Look for the hidden input: the clock, the network, the disk, a random number. Make it a parameter.

## Testing the network without a network

**[`BackupTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/BackupTest.kt#L89-L110)** · lines 89–110

```kotlin
/** Runs the real client against a small stand-in for Google Drive. */
@Test fun savesFindsAndReadsBackABackup() {
    var stored: String? = null
    val seen = mutableListOf<String>()
    val server = HttpServer.create(InetSocketAddress("127.0.0.1", 0), 0)
    server.createContext("/") { exchange ->
        val body = exchange.requestBody.readBytes().decodeToString()
        val method = exchange.requestHeaders.getFirst("X-HTTP-Method-Override") ?: exchange.requestMethod
        val path = exchange.requestURI.path
        seen += "$method $path"
        val meta = """{"id":"f1","name":"focusapp-backup.json","modifiedTime":"v1","extra":1}"""
        val (code, reply) = when {
            exchange.requestHeaders.getFirst("Authorization") != "Bearer good" -> 401 to "expired"
            path == "/drive/v3/about" -> 200 to """{"user":{"emailAddress":"someone@example.com"}}"""
            method == "GET" && path == "/drive/v3/files" -> {
                assertEquals("spaces=appDataFolder", exchange.requestURI.query.split("&").first())
                200 to if (stored == null) """{"files":[]}""" else """{"files":[$meta]}"""
            }
            method == "GET" -> 200 to stored!!
            method == "POST" -> { assertTrue("appDataFolder" in body); stored = body.substringAfter("UTF-8\r\n\r\n").substringAfter("UTF-8\r\n\r\n").substringBefore("\r\n--"); 200 to meta }
            else -> { stored = body; 200 to meta }
        }
```

This test starts a small web server on your own computer and tells the real `DriveClient` to talk to it instead of Google. Nothing in the client is replaced. Real requests go out, with real headers, and real answers come back.

It is possible because of one small default value in [`DriveClient.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/google/DriveClient.kt): `private val base: String = "https://www.googleapis.com"`. In the app nobody notices it. In the test it is the address of the stand-in. Such a place, where you can exchange something without changing the code, is called a **seam**.

Port `0` means "give me any free port". A fixed number would fail on the day when another program is using it.

The other way would be a **mock**: an object that only pretends to be the client. That is quicker to write, but it would not have noticed a wrong header or a badly built upload. The stand-in server found the kind of mistake that really happens here: building a request by hand.

## The one test that needs a phone

**[`RestoreTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/androidTest/java/com/focusapp/app/RestoreTest.kt#L49-L61)** · lines 49–61

```kotlin
)
val old = empty()
val fresh = empty()
try {
    old.backupDao().replaceWith(everything)
    val saved = old.backupDao().snapshot(1, "neon").toJson()
    fresh.dao().save(Note(title = "Will be replaced", body = "", updatedAt = 1))
    fresh.backupDao().replaceWith(Backup.fromJson(saved))
    assertEquals(everything, fresh.backupDao().snapshot(1, "neon"))
} finally {
    old.close()
    fresh.close()
}
```

The database is part of Android, so this test runs on an emulator or a phone. It puts a row into each of the twelve tables, saves, restores into another database, and compares. If somebody adds a table and forgets it in the backup, it will still pass until that table is added to the test data. A test protects only what you put into it.

`inMemoryDatabaseBuilder` creates a database that exists only in memory. So the test can never damage the real data on your phone.

## The build

**[`build.gradle.kts`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/build.gradle.kts#L8-L25)** · lines 8–25

```kotlin
android {
    namespace = "com.focusapp.app"
    compileSdk { version = release(37) { minorApiLevel = 2 } }
    buildToolsVersion = "37.0.0"
    defaultConfig {
        applicationId = "com.focusapp.app"
        minSdk = 29 // call screening role and automatic Do Not Disturb rules need Android 10
        targetSdk = 36
        versionCode = 6
        versionName = "1.4"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
    buildFeatures { compose = true }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}
```

- `minSdk = 29`: the oldest Android it runs on (Android 10). The comment gives the reason: older versions have no role for checking calls. A lower number means more users and more special cases.
- `targetSdk = 36`: "I have been tested with the rules of this version." Android gives apps with an old target the old behaviour, so raising this number is a small project and not a formality.
- `versionCode` is for machines and must grow with each release. `versionName` is for people.

All library versions are in one file, [`libs.versions.toml`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/gradle/libs.versions.toml). In the build file you read `libs.room.runtime`, and there you find the number. When a security problem is found in a library, you change one line in one place.

**[`build.gradle.kts`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/build.gradle.kts#L47-L48)** · lines 47–48

```kotlin
// Each database version is written here, so a later version can be checked against what users already have.
ksp { arg("room.schemaLocation", "$projectDir/schemas") }
```

**KSP** runs while the app is being built and lets Room write its code. This one line also makes it save the structure of each database version, which you need for testing migrations.

## The key

An Android app is an APK file, and every APK is **signed** with a private key. The signature is not about being famous or trusted. It only proves: this update comes from the same person as the version already on your phone.

That has a hard consequence. If you lose the key, you can never again send an update to the people who have your app. Android refuses it, because it could come from anybody. They would have to delete the app, and with it their data. So keep a copy of the key in a second place, and never put it into Git.

Google sign-in depends on it too. Google knows the fingerprint of the key, and an app signed with another one gets no token.

## What is missing

A good engineer knows the holes in their own work. Here they are:

- **No tests for the screens.** A button that does nothing would not be noticed. Compose has test tools for this.
- **No migration test.** Chapter 2 explained why that is a risk.
- **Nothing runs by itself on GitHub.** The tests run when you remember to start them. Exercise 3 below fixes that.
- **The shared APK is a debug build.** It is larger and slower than necessary, and its data can be read over a cable when USB debugging is on. For the Play Store you need a release build with its own key and with R8, the tool that removes unused code.
- **Real phones.** The app was tested mostly on an emulator with Android 17. Phones of some brands treat background work more strictly than Google does.

## Why it is built this way

- **Few tests in the right places.** The 26 tests cover the rules whose failure would hurt: calls, times, backup. Nobody tested whether a card has round corners. Counting tests is easy, choosing them is the skill.
- **Festival dates are a checked list and not a calculation.** They depend on the moon, and a mistake would be embarrassing for the user. [`CalendarTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/CalendarTest.kt) compares the well-known ones with the published dates of six years.

## When things go wrong

- **An update cannot be installed.** Almost always the signature: this APK was built on another computer with another key.
- **It works on your phone and crashes on another one.** Look for code that needs a newer Android than the phone has. `Build.VERSION.SDK_INT` in [`Reminders.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/reminders/Reminders.kt) shows how to handle both.
- **A test fails only at your friend's computer.** Suspect the time zone and the language of the system. That is why `StatsTest` passes `ZoneOffset.UTC`.

## Try it yourself

1. **Easy.** Run `./gradlew :app:testDebugUnitTest`. Then change `MIN_SUFFIX` in [`CallRules.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/main/java/com/focusapp/app/focus/CallRules.kt) to 3 and run it again. Which test complains, and which line of it? Change it back.
2. **Medium.** Test-first: write a test for "a birthday on 29 February with a notice 7 days before" in [`CalendarTest.kt`](https://github.com/sandeep-kumar1215/-FocusApp/blob/d864aef962de8e0a7c3a0cdaa4b84024a5d5576b/app/src/test/java/com/focusapp/app/CalendarTest.kt) for a year without a 29 February. Decide the expected date on paper first.
3. **Hard.** Create a GitHub Actions file that runs the unit tests on every push. You need `actions/checkout`, `actions/setup-java` with version 17 or newer, and the Gradle command from the first exercise. Break a test on purpose and watch the red cross appear.

## Check yourself

<details><summary>What makes a function easy to test?</summary>

The same input always gives the same output, and it needs nothing from outside: no clock, no network, no Android. Such functions are called pure.

</details>

<details><summary>What does the stand-in server check that a mock would not?</summary>

The real request: method, path, headers and body. A mock only checks that your code called a function.

</details>

<details><summary>What happens if you lose your signing key?</summary>

You cannot publish updates for the installed app any more. Users would have to uninstall it first and lose their local data.

</details>

<details><summary>What is the difference between <code>minSdk</code> and <code>targetSdk</code>?</summary>

`minSdk` decides who can install the app. `targetSdk` says which Android version's rules you have prepared for, and with it which behaviour Android gives you.

</details>

<details><summary>Interview: "How do you decide what to test?"</summary>

By harm and by likelihood. What would hurt users most if it broke, and where do mistakes happen easily? In this app: who may call, when a reminder rings, and which backup wins. Then the edges of each rule: empty, too short, exactly on the limit, a leap day.

</details>

[← Previous](06-backup-and-google.md) · [All chapters](../README.md) · [Next →](../production.md)
