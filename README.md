# GameDex

A desktop app for managing your personal game library — cover art, trailers, soundtracks, DLCs, platforms, mods, the whole thing — without needing a server or an internet connection.

**by [Fady Fayez](https://github.com/FadiFayezDev)**

---

## 🎬 Live Demo & Walkthrough

[![GameDex Demo Video](https://img.youtube.com/vi/wQ3GE3jjXrs/maxresdefault.jpg)](https://youtu.be/wQ3GE3jjXrs)

> 👈 **[Click here to watch the full architecture & live demo on YouTube](https://youtu.be/wQ3GE3jjXrs)**

---

## Source Code

| | Repository |
| :--- | :--- |
| Backend (ASP.NET Core API) | [gamedex-api](https://github.com/FadiFayezDev/gamedex-api) |
| Frontend (Next.js) | [gamedex-ui](https://github.com/FadiFayezDev/gamedex-ui) |

---

## Background

The original plan was a full SaaS — cloud hosting, multi-user roles, cloud file storage. I designed the backend around that from day one: Clean Architecture, DDD, CQRS, the full stack.

Then I hit a wall: no server to deploy to.

I had two options — strip down the architecture to something simpler, or find a way to run what I already built locally. I went with the second option. I swapped SQL Server for SQLite, built a local file storage service, exported the Next.js app as static files, and wrapped the whole thing with Tauri instead of spinning up a server. The business logic didn't change at all — just where it runs.

It's not the original vision, but it's a complete, working app that runs on any Windows machine with no setup.

---

## How the Backend is Structured

**ASP.NET Core Web API · .NET 10 · Clean Architecture + DDD**

6 projects: `Domain` · `Application` · `Infrastructure` · `API` · `Service` · `Tests`

### Domain

No external dependencies except MediatR. Everything business-critical lives here.

| | |
| :--- | :--- |
| Aggregates | 8 — Game, Album, Company, Platform, Genre, ModManager, Playlist, GameAssociation |
| Sub-Entities | 8 — Song, Dlc, Requirement, MediaAsset, ControlMapping, PerformanceProfile, Mission, CharacterProfile |
| Value Objects | 3 — Rating, Money, StorageSize |
| Strongly-Typed IDs | 16 — all `readonly record struct` with `New()` / `Empty` |
| Domain Events | 7 — GameCreated, GameDetailsUpdated, RequirementAdded, DlcAdded, AlbumPublished, SongAdded, CompanyAssociatedToGame |
| Custom Exceptions | 7 — each maps to an HTTP status code in the exception middleware |

Sub-collections use private field backing, entities have internal constructors, aggregates expose factory methods. The domain doesn't know anything about EF Core or the API layer.

### Application — CQRS via MediatR

~45 command handlers for writes, ~15 query handlers for reads. Each handler has one job.

Two pipeline behaviors sit in front of every command:
- `ValidationBehavior` runs FluentValidation before the handler executes
- `UnitOfWorkBehavior` calls `SaveChangesAsync` after the handler completes

Read service interfaces (7 of them) are completely separate from write repositories — a query handler has no path to a write operation.

### Infrastructure — the read/write split

I separated reads and writes at the repository level, not just conceptually.

**Writes go through EF Core.** It handles the relationship tracking and state management for complex aggregates — that's what it's good at.

**Reads go through Dapper only.** Raw SQL, no ORM overhead. The game detail query pulls up to 14 result sets in a single round-trip to avoid N+1 on all the sub-entities.

The interfaces for each side are separate and don't overlap. There's no way to accidentally call a write repository from a query handler.

SQLite is the active provider. SQL Server is fully stubbed — separate row models and type converters for both. Switching is a config change.

### API

10 controllers under `/api/v1/`. Media files (covers, screenshots, trailers) are served through API endpoints — the frontend never touches the file system directly.

26 request contract records. Auto-migration runs on startup.

### Tests

304 domain unit tests across 12 files — value objects, aggregates, exceptions, enums, IDs, equality. Plus one integration test using `WebApplicationFactory<Program>` that hits a real endpoint and validates the full response.

---

## Frontend

**Next.js 16 · React 19 · TypeScript 5.9**

| | |
| :--- | :--- |
| Styling | Tailwind CSS v4 + shadcn/ui (OKLCH palette) |
| Server state | TanStack React Query v5 |
| UI state | React Context (Filter, Playlist, Settings, Toast) |
| Animations | Framer Motion 12 |
| Validation | Zod v4 — every API response is validated at runtime |
| List rendering | TanStack React Virtual v3 |
| Icons | Tabler Icons + Lucide React |

A few things worth noting:

- Game details open in a slide-out Sheet (shadcn/ui) — media, sub-entities, full metadata, all in a side panel without navigating away
- Four view modes for the library: grid, tiles, list, details
- Filter requests use AbortController — if you change a filter before the previous request finishes, it cancels it
- The whole app compiles to static files and gets served by the .NET API host inside Tauri
- RTL is enabled in the shadcn config

---

## The `.gdex` format

Since there's no sync server, sharing a game entry between two users is a problem. The solution is a file format.

When you export a game, the app serializes the full metadata to JSON, compresses and encrypts it, then bundles it with all the media files into a single `.gdex` file. Hand that file to someone else, they import it, and the game shows up on their machine with everything intact — metadata, cover, screenshots, trailer.

The export/import logic lives in a separate Windows Forms project (`net10.0-windows`) because `FolderBrowserDialog` requires an STA thread. It's isolated from the API and domain layers.

---

## Full Stack

| | |
| :--- | :--- |
| Desktop wrapper | Tauri |
| Backend | ASP.NET Core Web API, .NET 10 |
| ORM — writes | Entity Framework Core 10 |
| Query layer — reads | Dapper (dual SQLite + SQL Server models) |
| Messaging | MediatR 14 + FluentValidation pipeline |
| Frontend | Next.js 16, React 19, TypeScript 5.9 |
| UI | Tailwind CSS v4, shadcn/ui, Framer Motion 12 |
| Virtualization | TanStack React Virtual v3 |
| Validation | Zod v4 |
| Database | SQLite (SQL Server ready) |
| Media | Local file storage — `Storage/{GameId}/` |
| Data sharing | `.gdex` — ZIP with encrypted JSON + media |
| Tests | xUnit — 304 unit + 1 integration |

---

## Status

Works, and has been used by a small group of friends. There are still some bugs being ironed out. Still actively building.

Distributable build on Google Drive (see Releases).

> Work in progress — feedback is welcome.

---

## If this ever goes to production

The backend was designed assuming it would eventually run in the cloud. To get there:

- Plug in ASP.NET Core Identity — the role model (Managers add/edit games, Users have personal libraries) is already accounted for in the architecture
- Switch to SQL Server — config change
- Replace the local Media Service with Azure Blob Storage or similar
- Deploy the API, deploy Next.js as a normal web app

The local setup is just how it runs right now.

---

*Fady Fayez — Full Stack Developer*  
[GitHub](https://github.com/FadiFayezDev)
