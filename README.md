<img src="images/cover.svg" width="100%" alt="Learn development from two real apps. Job Hunter in Java and Spring Boot, FocusApp in Kotlin and Compose.">

# Learn development from two real apps

Most tutorials stop where the real work starts. They show you how to save a to-do. They do not show you what happens when the phone is restarted, when two people click at the same time, or when a website answers with nonsense at 4 in the night.

This repository does. It walks you through two finished applications, line by line, in simple English. Each piece of code you see here is copied from the real project, with a link to the exact lines.

| | [Job Hunter](job-hunter/01-big-picture.md) | [FocusApp](focus-app/01-big-picture.md) |
|---|---|---|
| **What it does** | Collects jobs from many sites, removes repeats, scores each job for each user | Silences your phone while you work, and keeps to-dos, reminders, diary and goals |
| **Kind** | Web application with a server | Android app without a server |
| **Built with** | Java 21, Spring Boot 4, JPA, H2 or PostgreSQL, plain JavaScript, Docker | Kotlin, Jetpack Compose, Room, WorkManager, Google Drive |
| **Size** | 41,334 lines of Java, 30 tables | 5,604 lines of Kotlin, 12 tables |
| **Tests** | 1,416 | 26 on the laptop, 1 on a device |
| **What it teaches best** | Layers, SQL, security, scheduled work | State on a screen, time, surviving a killed app |

## Start here

- **Completely new?** Read [Words to know](words.md) first. It takes 15 minutes, and you can come back whenever a word is unclear.
- **You know some Java or Kotlin?** Start with chapter 1 of the app that you like more.
- **Interview next week?** Every chapter ends with five questions and answers. That makes 70. Then read [What makes an app production ready](production.md).

## Your path

Tick a box when you have finished the chapter *and* one of its exercises. To tick, edit this file on GitHub and change `[ ]` to `[x]`.

**Part 0: get ready**
- [ ] [Words to know](words.md): 45 words that everybody uses and nobody explains

**Part 1: Job Hunter, a web application**
- [ ] [1. The big picture](job-hunter/01-big-picture.md): what the parts are and how they talk
- [ ] [2. One request, from the button to the database and back](job-hunter/02-one-request.md)
- [ ] [3. The database](job-hunter/03-database.md): tables, indexes, transactions, the N+1 problem
- [ ] [4. Collecting jobs from the internet](job-hunter/04-collecting-jobs.md): schedules, threads, bad answers
- [ ] [5. How a job gets its score](job-hunter/05-scoring.md): one job worked out by hand
- [ ] [6. Login and security](job-hunter/06-login-and-security.md): think like the attacker first
- [ ] [7. Tests and shipping](job-hunter/07-tests-and-shipping.md): from a laptop to a server

**Part 2: FocusApp, an Android app**
- [ ] [1. The big picture](focus-app/01-big-picture.md): an app is a building with many doors
- [ ] [2. Data](focus-app/02-data.md): twelve small tables, and how to change them safely
- [ ] [3. Screens](focus-app/03-screens.md): describe, do not command
- [ ] [4. Reminders that survive a closed app](focus-app/04-reminders.md): the hardest bug of the project
- [ ] [5. Focus mode](focus-app/05-focus-mode.md): silence, calls, blocked apps
- [ ] [6. Backup](focus-app/06-backup-and-google.md): two phones, one truth
- [ ] [7. Tests, building and shipping](focus-app/07-tests-and-release.md)

**Part 3: the bigger picture**
- [ ] [What makes an app production ready](production.md): the same ten habits in both apps, and real tasks for you

## How to study a chapter

Reading code is like watching somebody swim. You learn a little. You learn much more in the water.

1. **Read the problem** and stop. How would you solve it? One minute of thinking is enough.
2. **Read the code before the explanation.** Mark what you do not understand.
3. **Read the explanation** with the real file open next to it.
4. **Break something.** Delete the line you do not understand, run the app or the tests, and look at what fails. Then undo it.
5. **Do one exercise.** Easy is fine. Finished is better than hard.
6. **Explain it aloud** in one minute, as if to a friend. Where you get stuck is what you read again.

## A plan for eight weeks

About one hour on five days a week.

| Week | Read | Build |
|---|---|---|
| 1 | Words, Job Hunter 1 and 2 | Start the app and follow one request in the browser's Network tab |
| 2 | Job Hunter 3 | The N+1 exercise. Watch the SQL in the log |
| 3 | Job Hunter 4 and 5 | Write your own job source with one fake job |
| 4 | Job Hunter 6 | Write a test in which one user tries to read another user's data |
| 5 | Job Hunter 7 | Let the tests run on GitHub with every push |
| 6 | FocusApp 1, 2 and 3 | Add a column with a migration. Add your own colour theme |
| 7 | FocusApp 4 and 5 | Monthly reminders, with tests first |
| 8 | FocusApp 6 and 7, then Production | One task from the list in [production.md](production.md), from idea to finished |

## What is where

```text
README.md        you are here
words.md         the words, in plain sentences
job-hunter/      7 chapters about the web application
focus-app/       7 chapters about the Android app
production.md    what turns a project into a product
images/          the cover
```

> [!NOTE]
> The links above each piece of code lead to one fixed version of the project, so the line numbers never move. The code of [Job Hunter](https://github.com/sandeep-kumar1215/job-hunter) is public. The FocusApp repository is private, so its links open only for people with access. Everything you need from it is printed in the chapters.

**Ready?** Go to [Words to know](words.md), or jump into [Job Hunter, chapter 1](job-hunter/01-big-picture.md).
