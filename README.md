# How to Master C#: The Complete 2027 Roadmap for C# and .NET

> A free, staged path from your first `Console.WriteLine` to senior-level C# and .NET: language fundamentals, OOP, LINQ, async, generics, ASP.NET Core, Entity Framework Core, testing, performance, architecture and cloud, with time estimates, the best resources and projects for every stage.

**Last reviewed: December 2026** (current versions: **.NET 11** with **C# 15**, released November 10, 2026; **.NET 10** is the current LTS)

If you are searching for **how to master C#** or **how to learn .NET** in 2027, this roadmap shows you what to learn, in what order, how long it takes, and which free resources are actually worth your time. It works whether you are completely new to programming, coming from Java, JavaScript or Python, or a working C# developer who wants to fill gaps and reach senior level.

Paid resources are marked **(paid)**. Everything else is free.

---

## Table of Contents

- [Why C# and .NET in 2027](#why-c-and-net-in-2027)
- [Which .NET Version Should You Use?](#which-net-version-should-you-use)
- [The Roadmap at a Glance](#the-roadmap-at-a-glance)
- [Stage 0: Setup](#stage-0-setup)
- [Stage 1: C# Fundamentals](#stage-1-c-fundamentals)
- [Stage 2: Object-Oriented C# and the Type System](#stage-2-object-oriented-c-and-the-type-system)
- [Stage 3: Collections, Generics and LINQ](#stage-3-collections-generics-and-linq)
- [Stage 4: Modern C# Features](#stage-4-modern-c-features)
- [Stage 5: Async, Concurrency and I/O](#stage-5-async-concurrency-and-io)
- [Stage 6: Testing and Tooling](#stage-6-testing-and-tooling)
- [Stage 7: Pick a Specialization](#stage-7-pick-a-specialization)
- [Stage 8: ASP.NET Core and EF Core in Depth](#stage-8-aspnet-core-and-ef-core-in-depth)
- [Stage 9: Performance and Runtime Internals](#stage-9-performance-and-runtime-internals)
- [Stage 10: Architecture, Cloud and Production](#stage-10-architecture-cloud-and-production)
- [What Is New in C# 14 and C# 15](#what-is-new-in-c-14-and-c-15)
- [Best Free Courses and Docs](#best-free-courses-and-docs)
- [Books](#books)
- [YouTube Channels and Communities](#youtube-channels-and-communities)
- [IDE Comparison](#ide-comparison)
- [Projects by Level](#projects-by-level)
- [Interview Preparation](#interview-preparation)
- [Common Mistakes](#common-mistakes)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)

---

## Why C# and .NET in 2027

- **One language, many targets:** web APIs and sites (ASP.NET Core, Blazor), cloud services, desktop (WPF, WinForms, Avalonia, Uno, .NET MAUI), mobile (.NET MAUI), games (Unity, Godot's C# support) and tools.
- **Open source and cross-platform:** .NET runs on Windows, Linux and macOS. The runtime ([dotnet/runtime](https://github.com/dotnet/runtime)) and the language design ([dotnet/csharplang](https://github.com/dotnet/csharplang)) are developed in the open on GitHub.
- **Fast:** modern .NET is a high-performance runtime with a JIT, tiered compilation, Native AOT, and spans for low-allocation code.
- **A steady release cadence:** a new major .NET version every November, with a new C# version alongside it.
- **Strong job market** in enterprise, finance, healthcare, government, gaming (Unity) and SaaS.

---

## Which .NET Version Should You Use?

.NET ships a new major version every November. Even-numbered versions are **LTS** (Long-Term Support), odd-numbered versions are **STS** (Standard-Term Support). According to the official [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core), STS releases now get two years of support.

| Version | Type | Released | End of support | C# version |
|---|---|---|---|---|
| .NET 11 | STS | November 10, 2026 | November 14, 2028 | C# 15 |
| .NET 10 | LTS | November 11, 2025 | November 14, 2028 | C# 14 |
| .NET 9 and earlier | - | - | Out of support | - |

**Best pick for learners:** install the latest SDK (.NET 11) from [dotnet.microsoft.com/download](https://dotnet.microsoft.com/en-us/download) so you can use the newest language features. For production at work, many teams standardize on the LTS release (.NET 10). Since both are supported until November 2028, either is a reasonable choice today.

Avoid tutorials built on the old Windows-only **.NET Framework 4.x** unless you maintain legacy apps. Modern ".NET" (formerly ".NET Core") is what you want.

---

## The Roadmap at a Glance

Time estimates assume about 10 hours per week. Experienced programmers from another language can usually halve stages 1-3.

| Stage | Topic | Time | You are done when you can... |
|---|---|---|---|
| 0 | Setup | 1-2 days | Create, run and debug a console app with the `dotnet` CLI and an IDE |
| 1 | Fundamentals | 4-6 weeks | Write programs with types, control flow, methods, arrays, strings, exceptions |
| 2 | OOP and type system | 3-4 weeks | Explain classes vs structs vs records, interfaces, inheritance, value vs reference semantics |
| 3 | Collections, generics, LINQ | 3-4 weeks | Pick the right collection, write generic methods, query data fluently with LINQ |
| 4 | Modern C# | 2-3 weeks | Use pattern matching, nullable reference types, records, collection expressions, unions |
| 5 | Async and concurrency | 3-4 weeks | Write correct `async`/`await` code, use cancellation, avoid deadlocks, use channels |
| 6 | Testing and tooling | 2 weeks | Write unit and integration tests, use the debugger, analyzers and NuGet |
| 7 | Specialization | 4-8 weeks | Ship a small app in web, desktop/mobile, games or cloud |
| 8 | ASP.NET Core + EF Core deep dive | 6-8 weeks | Build a secure, tested, documented API with a database, auth and migrations |
| 9 | Performance and internals | 4 weeks | Profile, benchmark, reduce allocations, understand the GC |
| 10 | Architecture and production | Ongoing | Design, deploy, observe and maintain real services |

Total: about 9-12 months part-time to a strong junior/mid level; mastery takes years of real projects.

---

## Stage 0: Setup

1. Install the [.NET SDK](https://dotnet.microsoft.com/en-us/download).
2. Pick an IDE (see the [IDE comparison](#ide-comparison)): Visual Studio Community, JetBrains Rider or VS Code with C# Dev Kit.
3. Learn the core [`dotnet` CLI commands](https://learn.microsoft.com/en-us/dotnet/core/tools/):

```bash
dotnet new console -o HelloWorld   # create a project
cd HelloWorld
dotnet run                         # build and run
dotnet new sln                     # solution files group projects
dotnet add package Humanizer       # add a NuGet package
dotnet test                        # run tests
dotnet publish -c Release          # produce a deployable build
```

For quick experiments without a project: [.NET Fiddle](https://dotnetfiddle.net) in the browser, [SharpLab](https://sharplab.io) to see what the compiler generates, and [LINQPad](https://www.linqpad.net) (free edition, paid upgrades) on Windows.

---

## Stage 1: C# Fundamentals

**Time:** 4-6 weeks.

Learn:
- Variables and built-in types (`int`, `long`, `double`, `decimal`, `bool`, `char`, `string`), `var`, constants.
- Operators, `if`/`switch`, loops (`for`, `foreach`, `while`).
- Methods, parameters (`ref`, `out`, `in`, `params`), optional and named arguments.
- Strings: interpolation, `StringBuilder`, immutability, comparisons with `StringComparison`.
- Arrays, `List<T>`, `Dictionary<TKey, TValue>` basics.
- Exceptions: `try`/`catch`/`finally`, `throw`, when to catch and when not to.
- Namespaces, top-level statements, the `Main` method.
- Reading input, formatting output, parsing with `int.TryParse`.
- Using the debugger: breakpoints, stepping, watches.

**Best resources:**
- [A tour of C#](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/) and the [C# docs hub](https://learn.microsoft.com/en-us/dotnet/csharp/) (free, official).
- [Get started with C#](https://learn.microsoft.com/en-us/training/paths/get-started-c-sharp-part-1/) learning path on Microsoft Learn (free, interactive).
- [Foundational C# with Microsoft](https://www.freecodecamp.org/learn/foundational-c-sharp-with-microsoft/) on freeCodeCamp (free, with a certification exam).
- [Exercism C# track](https://exercism.org/tracks/csharp) (free, with mentor feedback).

**Exercises:** a number-guessing game; a tip calculator with input validation; a word-frequency counter for a text file; FizzBuzz variations with methods and unit tests (after stage 6).

---

## Stage 2: Object-Oriented C# and the Type System

**Time:** 3-4 weeks. This is where C# starts to feel different from scripting languages.

| Concept | What to understand |
|---|---|
| Classes and objects | Fields, properties, constructors, `init` setters, `required` members |
| Structs vs classes | Value vs reference semantics; when structs help; boxing |
| Records | `record class` and `record struct`, value equality, `with` expressions |
| Interfaces | Contracts, default interface members, static abstract members |
| Inheritance and polymorphism | `virtual`/`override`, `abstract`, `sealed`; prefer composition |
| Encapsulation | Access modifiers, immutability |
| Enums | Flags enums, parsing |
| `static` | Static classes, extension methods, utility code |
| Equality | `==` vs `Equals`, `GetHashCode`, `IEquatable<T>` |
| Nullability | Nullable value types (`int?`) and [nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references) |

**Exercises:** model a library system (books, members, loans) with interfaces and records; refactor an inheritance-heavy design into composition; implement value equality correctly and prove it with tests.

---

## Stage 3: Collections, Generics and LINQ

**Time:** 3-4 weeks.

### Collections

| Need | Use |
|---|---|
| Ordered list, index access | `List<T>` |
| Key → value lookup | `Dictionary<TKey, TValue>` |
| Unique items, fast contains | `HashSet<T>` |
| FIFO / LIFO | `Queue<T>` / `Stack<T>` |
| Priority-based processing | `PriorityQueue<TElement, TPriority>` |
| Sorted keys | `SortedDictionary`, `SortedSet` |
| Read-only exposure | `IReadOnlyList<T>`, `IReadOnlyDictionary` |
| Thread-safe | `ConcurrentDictionary`, `Channel<T>` (stage 5) |
| Immutable snapshots | `System.Collections.Immutable` / frozen collections |

### Generics
Generic classes and methods, constraints (`where T : class, new()`, `notnull`, interfaces), covariance and contravariance (`IEnumerable<out T>`), generic math with static abstract interface members.

### LINQ
Learn both method syntax and query syntax, deferred vs immediate execution, `IEnumerable<T>` vs `IQueryable<T>` (critical for EF Core), and the common operators: `Where`, `Select`, `SelectMany`, `GroupBy`, `Join`, `OrderBy`, `Aggregate`, `Any`, `All`, `First`/`Single` (and their differences), `ToDictionary`, `Chunk`, `DistinctBy`, `CountBy`. Official guide: [LINQ overview](https://learn.microsoft.com/en-us/dotnet/csharp/linq/).

**Exercises:** load a CSV of sales into records and answer ten business questions with LINQ; write a generic `Result<T>` type; implement your own `Where` and `Select` with `yield return` to understand deferred execution.

---

## Stage 4: Modern C# Features

**Time:** 2-3 weeks. Idiomatic modern C# looks very different from C# written ten years ago.

- **Pattern matching:** `switch` expressions, property, positional, relational and list patterns.
- **Nullable reference types:** enable them in every new project; treat warnings as design feedback.
- **Records and `with` expressions** for immutable data.
- **Primary constructors** for classes and structs.
- **Collection expressions:** `int[] a = [1, 2, 3];`, spread `..`.
- **Raw string literals** (`"""`) for JSON, SQL and multi-line text.
- **File-scoped namespaces, global usings, top-level statements.**
- **Extension members** (C# 14) and **union types** and **closed hierarchies** (C# 15). See [What is new](#what-is-new-in-c-14-and-c-15).

Follow the official [C# coding conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions) and turn on the built-in [code analysis](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview).

---

## Stage 5: Async, Concurrency and I/O

**Time:** 3-4 weeks. Async is essential for web development and the most common source of subtle bugs.

Learn:
- `Task`, `Task<T>`, `ValueTask`, `async`/`await` and what the compiler generates.
- The [asynchronous programming model](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/) in the docs.
- `CancellationToken` everywhere, timeouts.
- `Task.WhenAll`, `Task.WhenAny`, `Parallel.ForEachAsync`.
- `IAsyncEnumerable<T>` and `await foreach`.
- Avoiding deadlocks: never block on async code with `.Result` or `.Wait()`; understand `ConfigureAwait(false)` in libraries.
- Thread safety: `lock` (and the `System.Threading.Lock` type), `Interlocked`, concurrent collections, `SemaphoreSlim`.
- Producer/consumer with `System.Threading.Channels`.
- File and network I/O with `HttpClient` (use `IHttpClientFactory` in apps), streams, `System.Text.Json`.

**Exercises:** a concurrent web crawler with a max degree of parallelism and cancellation; a background job queue using `Channel<T>`; convert a synchronous file processor to async and measure the difference.

---

## Stage 6: Testing and Tooling

**Time:** 2 weeks, then continuously.

| Area | Tools |
|---|---|
| Unit testing | [xUnit](https://xunit.net), [NUnit](https://nunit.org), MSTest; see [testing in .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/) |
| Mocking | NSubstitute, Moq, FakeItEasy |
| Integration tests | `WebApplicationFactory` for ASP.NET Core, Testcontainers for real databases |
| Benchmarks | [BenchmarkDotNet](https://github.com/dotnet/BenchmarkDotNet) |
| Packages | [NuGet](https://www.nuget.org) |
| Code quality | Roslyn analyzers, `.editorconfig`, `dotnet format` |

Learn the Arrange-Act-Assert structure, test naming, what to mock (boundaries, not everything), and why integration tests are especially valuable for web APIs.

---

## Stage 7: Pick a Specialization

**Time:** 4-8 weeks for a first project.

| Path | Main technologies | Best for | Start here |
|---|---|---|---|
| **Web backend / APIs** | ASP.NET Core, Minimal APIs, EF Core | **Most jobs; best default pick** | [ASP.NET Core docs](https://learn.microsoft.com/en-us/aspnet/core/) |
| Full-stack web in C# | Blazor | Teams that want C# in the browser | [Blazor docs](https://learn.microsoft.com/en-us/aspnet/core/blazor/) |
| Cross-platform mobile + desktop | .NET MAUI | Native mobile and desktop apps | [.NET MAUI docs](https://learn.microsoft.com/en-us/dotnet/maui/) |
| Desktop (alternatives) | WPF, WinForms (Windows), [Avalonia](https://avaloniaui.net), [Uno Platform](https://platform.uno) | Line-of-business desktop apps | Their official docs |
| Games | [Unity](https://learn.unity.com), [Godot](https://godotengine.org) (C# supported) | Game development | Unity Learn pathways (free) |
| Cloud-native / distributed | Aspire, containers, Orleans, Azure | Microservices and cloud apps | [Aspire](https://aspire.dev), [Orleans](https://learn.microsoft.com/en-us/dotnet/orleans/) |
| Real-time | SignalR | Chat, dashboards, notifications | [SignalR intro](https://learn.microsoft.com/en-us/aspnet/core/signalr/introduction) |

---

## Stage 8: ASP.NET Core and EF Core in Depth

**Time:** 6-8 weeks. This is the core skill set for most C# jobs.

### ASP.NET Core
- The host, configuration (appsettings, environment variables, user secrets), logging.
- **Dependency injection:** lifetimes (singleton, scoped, transient) and common lifetime bugs.
- Middleware pipeline and request handling order.
- [Minimal APIs](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/minimal-apis) and controllers: routing, model binding, validation, problem details.
- OpenAPI documentation for your endpoints.
- Authentication and authorization: cookies, JWT bearer, policies, ASP.NET Core Identity, OpenID Connect with an identity provider.
- Caching (in-memory, distributed, output caching), rate limiting, health checks.
- Background services (`IHostedService`, `BackgroundService`).

### Entity Framework Core
- DbContext, entities, relationships, migrations. Docs: [EF Core](https://learn.microsoft.com/en-us/ef/core/).
- Querying with LINQ, tracking vs no-tracking, loading related data, projections to DTOs.
- Avoiding N+1 queries and cartesian explosions; reading generated SQL.
- Transactions and concurrency tokens.
- When to use raw SQL or a micro-ORM like Dapper instead.

**Project:** a REST API for a real domain (for example, a habit tracker or a small store) with authentication, EF Core with PostgreSQL or SQL Server, migrations, validation, OpenAPI docs, integration tests with Testcontainers, and a Docker image.

---

## Stage 9: Performance and Runtime Internals

**Time:** 4 weeks.

- How the CLR runs your code: IL, JIT, tiered compilation, [Native AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/).
- [Garbage collection](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/): generations, the large object heap, server vs workstation GC.
- Allocation-aware code: `Span<T>`, `Memory<T>`, `stackalloc`, `ArrayPool<T>`, `string.Create` ([memory and spans guide](https://learn.microsoft.com/en-us/dotnet/standard/memory-and-spans/)).
- Measuring first: BenchmarkDotNet, `dotnet-counters`, `dotnet-trace`, profilers in Visual Studio and Rider.
- `struct` layout, `readonly struct`, `ref struct`, and when value types hurt.
- Read Microsoft's annual "Performance Improvements in .NET" posts on the [.NET Blog](https://devblogs.microsoft.com/dotnet/); they are long but exceptionally educational.

**Exercise:** take a JSON log-processing tool, benchmark it, then cut allocations by at least half using spans and pooling, proving each step with BenchmarkDotNet.

---

## Stage 10: Architecture, Cloud and Production

**Time:** ongoing.

- Clean code and SOLID, applied with judgment.
- Layered, Clean/Onion and vertical slice architectures; modular monoliths before microservices. Microsoft's free [.NET architecture guides](https://learn.microsoft.com/en-us/dotnet/architecture/) (including the microservices e-book) are a good start. Popular community templates: [ardalis/CleanArchitecture](https://github.com/ardalis/CleanArchitecture) and [jasontaylordev/CleanArchitecture](https://github.com/jasontaylordev/CleanArchitecture).
- Messaging: queues, outbox pattern, idempotency.
- Observability: structured logging, OpenTelemetry traces and metrics.
- Containers and deployment: Docker images, `dotnet publish` container support, Kubernetes or Azure Container Apps.
- [Aspire](https://aspire.dev) for orchestrating multi-service apps locally with telemetry built in.
- Security: OWASP Top 10, secrets management, dependency updates.

---

## What Is New in C# 14 and C# 15

Knowing recent features signals that your knowledge is current. Official pages: [What's new in C# 14](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14), [What's new in C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15), and the [.NET 11 overview](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/overview).

| Version | Feature | One-line summary |
|---|---|---|
| C# 14 (.NET 10) | Extension members | `extension` blocks that add properties and static members, not only methods |
| C# 14 | `field` keyword | Access a property's compiler-generated backing field inside accessors |
| C# 14 | Null-conditional assignment | `customer?.Order = order;` |
| C# 15 (.NET 11) | Union types | `public union Pet(Cat, Dog, Bird);` with exhaustive `switch` checking |
| C# 15 | Closed hierarchies | `closed` classes that can only be derived within their assembly, enabling exhaustive matching |
| C# 15 | Extension indexers | Indexers declared in `extension` blocks |
| C# 15 | Collection expression arguments | `[with(capacity: 10), .. items]` to pass constructor arguments |
| C# 15 | Labeled `break` / `continue` | Exit or continue an outer loop by label |
| C# 15 | Memory safety (preview) | A new opt-in model that ties `unsafe` to actual memory access operations |

Example using C# 15 unions:

```csharp
public record Ok(int Value);
public record Error(string Message);
public union Result(Ok, Error);

static string Describe(Result r) => r switch
{
    Ok ok => $"Value: {ok.Value}",
    Error e => $"Failed: {e.Message}",
};
```

---

## Best Free Courses and Docs

| Resource | Type | Level | Notes |
|---|---|---|---|
| [C# documentation](https://learn.microsoft.com/en-us/dotnet/csharp/) | Docs | All | **Best pick**; official, current, with tutorials |
| [.NET learning hub](https://dotnet.microsoft.com/en-us/learn) | Hub | Beginner | Videos, tutorials and learning paths by topic |
| [Get started with C# (Microsoft Learn)](https://learn.microsoft.com/en-us/training/paths/get-started-c-sharp-part-1/) | Interactive course | Beginner | Browser-based exercises |
| [Foundational C# with Microsoft (freeCodeCamp)](https://www.freecodecamp.org/learn/foundational-c-sharp-with-microsoft/) | Course + cert | Beginner | Free certification |
| [Exercism C# track](https://exercism.org/tracks/csharp) | Practice | Beginner-Intermediate | Free mentoring |
| [ASP.NET Core docs](https://learn.microsoft.com/en-us/aspnet/core/) | Docs | Intermediate | Tutorials for APIs, MVC, Blazor |
| [EF Core docs](https://learn.microsoft.com/en-us/ef/core/) | Docs | Intermediate | Performance section is essential |
| [.NET architecture guides](https://learn.microsoft.com/en-us/dotnet/architecture/) | Free e-books | Intermediate-Advanced | Microservices, cloud-native, modernization |
| [.NET Blog](https://devblogs.microsoft.com/dotnet/) | Blog | All | Release notes, deep dives, performance posts |
| [Unity Learn](https://learn.unity.com) | Courses | Beginner | For C# game development |

---

## Books

| Book | Author | Level | Cost |
|---|---|---|---|
| *C# 14 and .NET 10 - Modern Cross-Platform Development Fundamentals* ([code repo](https://github.com/markjprice/cs14net10)) | Mark J. Price | Beginner-Intermediate | Paid (Packt); companion code free on GitHub |
| *C# 12 in a Nutshell* ([book site](https://www.albahari.com/nutshell/)) | Joseph Albahari | Intermediate-Advanced reference | Paid (O'Reilly) |
| *C# in Depth, 4th ed.* ([Manning](https://www.manning.com/books/c-sharp-in-depth-fourth-edition), [author site](https://csharpindepth.com)) | Jon Skeet | Intermediate-Advanced | Paid; covers up to C# 7, still excellent for understanding language design |
| *Dependency Injection Principles, Practices, and Patterns* ([Manning](https://www.manning.com/books/dependency-injection-principles-practices-patterns)) | Steven van Deursen, Mark Seemann | Intermediate | Paid |
| [Syncfusion Succinctly series](https://www.syncfusion.com/succinctly-free-ebooks) | Various | All | Free e-books (registration required) on many .NET topics |
| Microsoft's [.NET architecture e-books](https://learn.microsoft.com/en-us/dotnet/architecture/) | Microsoft | Intermediate | Free |

**Best pick:** Mark J. Price's book for a structured beginner path, then *C# in a Nutshell* as the desk reference.

---

## YouTube Channels and Communities

| Channel | Good for |
|---|---|
| [dotnet (official)](https://www.youtube.com/@dotnet) | .NET Conf talks, beginner series, release overviews |
| [Nick Chapsas](https://www.youtube.com/@nickchapsas) | Modern C# features, performance, ASP.NET Core |
| [IAmTimCorey](https://www.youtube.com/@IAmTimCorey) | Long, beginner-friendly practical lessons |
| [Milan Jovanović](https://www.youtube.com/@MilanJovanovicTech) | Clean architecture, EF Core, ASP.NET Core patterns |
| [Raw Coding](https://www.youtube.com/@RawCoding) | ASP.NET Core internals and auth |

Communities: the [.NET Foundation](https://www.dotnetfoundation.org), the r/csharp and r/dotnet subreddits, the C# Discord, and curated lists like [awesome-dotnet](https://github.com/quozd/awesome-dotnet) and [awesome-dotnet-core](https://github.com/thangchung/awesome-dotnet-core).

---

## IDE Comparison

| IDE | Platforms | Cost | Best for |
|---|---|---|---|
| [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) | Windows | Free for individuals, students, open source and small teams (license terms apply) | **Best pick on Windows**; best debugger and profilers |
| [JetBrains Rider](https://www.jetbrains.com/rider/) | Windows, macOS, Linux | Free for non-commercial use; paid for commercial | **Best pick on macOS/Linux**; powerful refactoring |
| [VS Code + C# Dev Kit](https://code.visualstudio.com/docs/csharp/get-started) | Windows, macOS, Linux | Free editor; C# Dev Kit follows Visual Studio licensing | Lightweight, good for web and cloud work |

---

## Projects by Level

| Level | Project | Skills |
|---|---|---|
| Beginner | Console budget tracker that saves to JSON | Classes, collections, file I/O, `System.Text.Json` |
| Beginner | Text adventure game | Control flow, OOP, state |
| Beginner | Unit-converter library with tests | Methods, testing |
| Intermediate | CSV-to-report CLI with LINQ queries | LINQ, records, generics |
| Intermediate | Concurrent link checker | async, `HttpClient`, channels, cancellation |
| Intermediate | REST API for a to-do or habit tracker | ASP.NET Core, EF Core, auth, tests |
| Intermediate | Blazor dashboard over your API | Blazor, components, state |
| Intermediate | Unity or Godot 2D game | Game loop, physics, C# scripting |
| Advanced | Real-time chat with SignalR and Redis backplane | SignalR, scaling |
| Advanced | Event-driven order system with an outbox and a message broker | Messaging, consistency |
| Advanced | Multi-service app orchestrated with Aspire, with OpenTelemetry dashboards | Cloud-native .NET |
| Advanced | Contribute a fix to an open-source .NET library | Real-world code reading |

---

## Interview Preparation

Topics commonly covered in C#/.NET interviews:

- Value vs reference types; stack vs heap (and why "structs live on the stack" is an oversimplification).
- `class` vs `struct` vs `record`; `==` vs `Equals`.
- `IEnumerable` vs `IQueryable`; deferred execution.
- `async`/`await` internals; `Task` vs `ValueTask`; why `async void` is dangerous.
- DI lifetimes and the captive dependency problem.
- Middleware ordering in ASP.NET Core.
- EF Core tracking, N+1 queries, migrations.
- Garbage collection generations; `IDisposable` and `using`.
- Exception handling strategy; when to create custom exceptions.
- SOLID, design patterns, testing strategy.
- Live coding: LINQ transformations, a small API endpoint, refactoring exercise.

---

## Common Mistakes

1. Learning from .NET Framework-era tutorials (Web Forms, old ASP.NET MVC 5) instead of modern .NET.
2. Disabling nullable reference types warnings instead of fixing designs.
3. Blocking on async code with `.Result` / `.Wait()`.
4. Creating a new `HttpClient` per request instead of using `IHttpClientFactory`.
5. Calling `ToList()` too early on EF Core queries and loading entire tables.
6. Registering services with the wrong DI lifetime.
7. Overengineering: Clean Architecture plus CQRS plus microservices for a to-do app.
8. Never reading compiler warnings or analyzer output.

---

## FAQ

### How long does it take to learn C#?
About 2-3 months to be comfortable with the language basics at 10 hours/week, and 9-12 months to be job-ready with ASP.NET Core and EF Core. Experienced developers from Java or TypeScript move much faster.

### Is C# hard to learn?
It is moderate. The syntax is clean and the tooling is excellent. The harder parts are the size of the ecosystem and topics like async and generics.

### Should I learn C# or Java?
Both are excellent, similar languages with strong job markets. Choose based on the jobs and projects around you: C# for Unity games, Microsoft-oriented enterprises and Azure; Java for Android legacy, many large enterprises and big-data tooling. Skills transfer easily.

### Is C# only for Windows?
No. Modern .NET is cross-platform and open source. You can develop on macOS or Linux and deploy to Linux containers, which is very common.

### What is the difference between C#, .NET and ASP.NET Core?
C# is the language. .NET is the runtime, libraries and SDK that run C# (and F#, VB). ASP.NET Core is the web framework built on .NET.

### Should I use .NET 10 or .NET 11?
For learning, use the latest SDK (.NET 11, C# 15). For production, many organizations prefer LTS (.NET 10). Both are supported until November 2028.

### Do I need Visual Studio?
No. Rider and VS Code with C# Dev Kit are fully capable, and the `dotnet` CLI works everywhere.

### Is C# good for game development?
Yes. Unity uses C# for scripting, and Godot supports C#. Game C# often has different performance concerns (avoiding allocations in the game loop).

### Are Microsoft certifications worth it for C# developers?
There is no current Microsoft certification focused purely on C#. Role-based [Microsoft credentials](https://learn.microsoft.com/en-us/credentials/) such as Azure developer certifications can help for cloud roles. A portfolio of projects matters more for most developer jobs.

### Is C# still in demand with AI coding tools around?
Yes. AI tools write a lot of boilerplate, but teams still need developers who understand async correctness, data access performance, security and architecture well enough to review and own the code.

---

## Where to Go Next

- Read the source: browse [dotnet/runtime](https://github.com/dotnet/runtime) and follow language proposals in [dotnet/csharplang](https://github.com/dotnet/csharplang).
- Watch .NET Conf sessions each November on the [dotnet YouTube channel](https://www.youtube.com/@dotnet).
- Learn F# to see functional ideas that keep influencing C#.
- Go deep on one area: high-performance .NET, distributed systems with Orleans, or cross-platform UI.
- Contribute to an open-source .NET project.

---

## Contributing

Corrections and suggestions are welcome via issues and pull requests. Please include a source for factual changes (versions, dates, features), mark paid resources as paid, and keep descriptions in your own words. No pirated books.

If this helped you, a star helps others find it.

## License

This guide is licensed under [CC BY 4.0](LICENSE).

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
