[← Start page](README.md) · [Next: Job Hunter, chapter 1 →](job-hunter/01-big-picture.md)

# Words to know

Developers use the same 45 words all day and forget that nobody explained them. Here they are, each in plain sentences. Do not learn them by heart. Read once, then come back when a chapter uses one.

## What happens when you open a web page

1. You type an address. The browser asks a **DNS server**, the phone book of the internet, for the number behind the name.
2. It opens a connection and sends a **request**: "GET /jobs, please".
3. A program on the other computer, the **server**, receives it, checks who you are, asks its **database**, and builds an answer.
4. The **response** comes back with a number (200 means fine) and some content.
5. The browser draws it. Often a script on the page then asks for more data in the same way.

Nearly everything in web development is a detail of one of these five steps.

## The web

| Word | In plain words |
|---|---|
| **Frontend / backend** | What runs on the user's device / what runs on the server. Never trust the first one. |
| **HTTP** | The language of requests and responses. GET reads, POST creates, PATCH changes, DELETE removes. |
| **Status code** | The number in an answer. 200 fine, 400 your request is wrong, 401 who are you, 403 you may not, 404 not found, 500 the server made a mistake. |
| **API** | The list of questions a program answers, made for other programs and not for people. |
| **JSON** | Data as text: `{"title": "Java Developer", "score": 88}`. Nearly every language can read it. |
| **Endpoint** | One address of an API, such as `GET /api/jobs`. |
| **Cookie** | A small value that the server gives to the browser. The browser sends it back with each request. |
| **Session** | What the server remembers about you between two requests. |

## Java, Kotlin and their tools

| Word | In plain words |
|---|---|
| **Framework** | A half-finished program. It calls *your* code at the right moments. Spring Boot and Android are frameworks. |
| **Library** | Finished code that *you* call. |
| **Build tool** | Fetches libraries, compiles, runs tests, packs the result. Maven in Job Hunter, Gradle in FocusApp. |
| **Annotation** | A note on code that starts with `@`, read by a tool. `@Entity` says "this class is a table". |
| **Interface** | A promise: "I have these methods". Who keeps the promise does not matter. |
| **Record / data class** | A class that only holds values. |
| **Dependency injection** | A class does not create what it needs. It asks for it, and somebody hands it in. |
| **Coroutine** | Kotlin's way to wait without blocking. A `suspend` function may pause and go on later. |
| **Flow** | A stream of values. You subscribe once and hear about each change. |

## Data

| Word | In plain words |
|---|---|
| **Table, row, column** | Like a sheet: one table for one kind of thing, one row for one thing, one column for one fact. |
| **SQL** | The language for asking a database. |
| **Primary key** | The number that identifies one row for ever. |
| **Foreign key** | A column with the key of a row in another table. The database can check that the row exists. |
| **Index** | Like the index at the end of a book: find a row without reading all of them. |
| **Join** | Put rows from two tables next to each other where they belong together. |
| **Transaction** | Several changes that happen all together or not at all. |
| **Migration** | The steps that turn yesterday's tables into today's without losing data. |
| **ORM** | A library that turns rows into objects: Hibernate in Job Hunter, Room in FocusApp. |
| **Cache** | A copy kept near you, to save the long way. The hard part is knowing when it is out of date. |

## Several things at once

| Word | In plain words |
|---|---|
| **Process** | A running program with its own memory. |
| **Thread** | One line of work inside a process. Several can run at the same time. |
| **Main thread** | The thread that draws the screen on Android. Block it and the app freezes. |
| **Race condition** | A bug where the result depends on who is faster. It hides in tests and appears on a busy day. |
| **Lock / mutex** | A key for a room. One at a time. |
| **Idempotent** | Doing it twice gives the same result as doing it once. Very useful when you do not know whether it already happened. |

## Security

| Word | In plain words |
|---|---|
| **Authentication** | Who are you? |
| **Authorization** | May you do this? |
| **Hash** | A calculation that only goes one way. The same input gives the same result, but nobody can calculate back. |
| **Encryption** | Goes both ways, for whoever has the key. |
| **Token** | A ticket. Whoever carries it is let in, so guard it like money. |
| **Least privilege** | Take only the rights that the job needs. |

## Shipping

| Word | In plain words |
|---|---|
| **Git commit** | A saved state of all files, with a message that says why. |
| **Deploy** | Bring a new version to the place where people use it. |
| **Container** | Your program together with everything it needs, in one box that runs anywhere. |
| **Environment variable** | A setting given to a program from outside, so it does not stand in the code. |
| **CI** | A computer that builds and tests your code after every push. |
| **Log** | The diary of a program. On a server it is often all you have. |

## Three ideas behind all of them

**Everything can fail.** The network, the disk, the other server, the user, you. Good code does not hope. It decides what happens then.

**Programs are read more often than they are written.** The clear way beats the clever way, because the next reader is you in six months.

**Every choice has a price.** Nobody can tell you the best database. A good developer can tell you what each one costs.

[← Start page](README.md) · [Next: Job Hunter, chapter 1 →](job-hunter/01-big-picture.md)
