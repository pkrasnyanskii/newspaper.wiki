# Vision Document

**Periodical Publishing Software** - Stage 1

Bukhanov Bogdan Pavlovich, group 24215<br>
Kiryushin Ivan Sergeevich, group 24215<br>
Krasnyanski Petr Mikhailovich, group 24214

Curator: Ivan Mikhailovich Kuzin

NSU FIT

[Visual Paradigm model](https://github.com/pkrasnyanskii/newspaper/blob/e4c34b99ca0868ad62c5811e002df75ad2057718/Periodical_Publishing_Software.vpp). The UML diagrams are exports from this project.

---

## Contents

1. [Introduction](#1-introduction)
2. [Glossary](#2-glossary)
3. [Functional Requirements](#3-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [Technology Stack](#5-technology-stack)
6. [Use Case Diagram](#6-use-case-diagram)
7. [System Design](#7-system-design)
   - 7.1 [Class Diagram](#7-1-class-diagram)
   - 7.2 [Data Storage Model](#7-2-data-storage-model)
   - 7.3 [Client-Server Architecture](#7-3-client-server-architecture)
8. [Use Cases](#8-use-cases)
   - 8.1 [UC-1: Set up cover](#uc-1)
   - 8.2 [UC-2: Manage articles](#uc-2)
   - 8.3 [UC-3: Manage table of contents](#uc-3)
   - 8.4 [UC-4: Style article text](#uc-4)
   - 8.5 [UC-5: Manage page layout](#uc-5)
   - 8.6 [UC-6: Manage advertisements](#uc-6)
   - 8.7 [UC-7: Manage issue](#uc-7)
   - 8.8 [UC-8: Export issue](#uc-8)
   - 8.9 [UC-9: Work on a shared issue](#uc-9)

---

## 1. Introduction

The goal of this project is to build software for creating multi-page periodical publications - newspapers, journals and similar old-school printed editions - as an alternative to the mix of general office tools and manual layout that small editorial teams rely on today.

Stage 1 is being developed by a team of three people. It is a desktop client-server application in which three staff roles - Editor, Journalist and Layout Designer - work on the same issue at the same time, each from their own computer. Together they create and save an issue, put together its cover, articles, table of contents, styling, page layout and advertisements, and export the result to a print-ready PDF. This document describes Stage 1 only.

Section 6 shows this functionality as a use case diagram, grouped by role: Editor, Journalist and Layout Designer. Section 7 describes the system design as a class diagram, a data storage model and the client-server architecture, and Section 8 describes each use case in detail. One server holds the issue and keeps it consistent; a client of each role connects to it over the network (see UC-9).

## 2. Glossary

- **Issue** - one published edition of the periodical, identified by an issue number and a date.
- **Cover** - the first page of an issue: title, issue number, date and a cover image.
- **Article** - a piece of editorial content: a title, an author, body text and, optionally, images.
- **Advertisement** - a block placed on a page, made of a text field, an image, or both.
- **Page** - one printed sheet of an issue, with its own number, margins and a set of elements placed on it.
- **Page format** - the paper size of the issue's pages, for example A4 or A3; all pages of an issue have the same format.
- **Page element** - anything that can be placed on a page: an article, an advertisement or a standalone image block.
- **Image block** - a standalone image placed on a page, not part of an article or an advertisement.
- **Page template** - a saved set of layout choices (columns, margins, header/footer content) that can be reused on other pages.
- **Text style** - a font size from 6 to 96 pt and a normal or bold weight applied to a selected range of article text.
- **Table of contents** - a list of article titles and their page numbers, generated from the current layout of the issue.
- **Issue file** - an `.issue` file that stores one issue: a ZIP archive with the issue's JSON document and all images it uses (see [Section 7.2](#7-2-data-storage-model)).
- **Recovery file** - a copy of the open issue that the server writes automatically after accepted changes, used to restore the issue after a server crash.
- **Role** - the kind of work a user does with the issue: Editor, Journalist or Layout Designer. A user works in one role per connection.
- **Server** - the application instance that holds the open issue and is its only source of truth; clients never exchange data with each other directly.
- **Client** - the desktop application of one user, connected to the server.
- **Edit lock** - a short-lived reservation of an article by one client, so that nobody else changes the article while it is being edited.

## 3. Functional Requirements

The table below lists every functional requirement, the area of functionality it belongs to, and the use case in Section 8 that describes it step by step.

| ID | Type | Requirement | Use Case |
|---|---|---|---|
| FR-1 | Cover | The Editor can set up an issue's cover: title, issue number, issue date, and an optional cover image. | [UC-1](#uc-1) |
| FR-2 | Articles | The Journalist can create, edit and delete articles, each with a title, author, text and images. | [UC-2](#uc-2) |
| FR-3 | Table of contents | The system generates a table of contents from the issue's articles. | [UC-3](#uc-3) |
| FR-4 | Table of contents | The table of contents updates automatically whenever articles are added, removed, edited or moved - no manual correction of page numbers. | [UC-3](#uc-3) |
| FR-5 | Styling | The Layout Designer can set text layout and styling for article text - font size and font weight. | [UC-4](#uc-4) |
| FR-6 | Page layout | The Layout Designer can save a page's layout as a page template and reuse it across pages. | [UC-5](#uc-5) |
| FR-7 | Page layout | The Layout Designer can lay out article text in columns on a page. | [UC-5](#uc-5) |
| FR-8 | Page layout | The Layout Designer can place article blocks, advertisement blocks and standalone images on a page. | [UC-5](#uc-5) |
| FR-9 | Page layout | Page numbers are generated automatically. | [UC-5](#uc-5) |
| FR-10 | Page layout | Preview and export show the issue number and date in each content page's header, with optional custom text. The footer shows the page number. | [UC-5](#uc-5) |
| FR-11 | Page layout | The Layout Designer can configure a page's margins. | [UC-5](#uc-5) |
| FR-12 | Advertisements | The Editor can add a text-field advertisement block to a page. | [UC-6](#uc-6) |
| FR-13 | Advertisements | The Editor can add an image-based advertisement block to a page. | [UC-6](#uc-6) |
| FR-14 | Advertisements | The Editor can edit and delete advertisements already added to the issue. | [UC-6](#uc-6) |
| FR-15 | Page layout | The Layout Designer can add and remove pages; page numbers and headers/footers of all pages are updated automatically. | [UC-5](#uc-5) |
| FR-16 | Issue | The Editor can create a new issue on the server, open a saved issue file and save the issue to a file. The server stores the open issue automatically after every accepted change and restores it after a crash (see NFR-7). | [UC-7](#uc-7) |
| FR-17 | Issue | The Editor can export the issue to a print-ready PDF file. | [UC-8](#uc-8) |
| FR-18 | Issue | When creating an issue, the Editor chooses its page format (for example A4 or A3); every page of the issue has this size. | [UC-7](#uc-7) |
| FR-19 | Collaboration | When connecting to the server, the user chooses a role (Editor, Journalist or Layout Designer). The server enforces role permissions for edits, article locks, issue files and recovery. Each role can read the current issue. | [UC-9](#uc-9) |
| FR-20 | Collaboration | Users in different roles work on the same issue at the same time from different computers; a change made by one user is shown to all other connected users without reloading. | [UC-9](#uc-9) |
| FR-21 | Collaboration | While a user edits an article, the system reserves it (edit lock); other users see who is editing it and cannot change it until the lock is released. | [UC-9](#uc-9) |

## 4. Non-Functional Requirements

The requirements below describe the platform, deployment and resource characteristics the application must meet, rather than a single feature.

| ID | Requirement |
|---|---|
| NFR-1 | Platform: the client is a native desktop application, not a web application, and must run on Windows 11 (version 23H2 or later, x64) and on Linux - Ubuntu 24.04 LTS and Debian 12 (x86-64). The server runs on the same platforms. |
| NFR-2 | Hosting: the application consists of a client and a lightweight server. The server runs on one of the team's own computers (any machine the clients can reach); no external hosting or cloud services are required. |
| NFR-3 | Data storage: the server stores issue data in files on its own disk (see Section 7.2); no database server is required. Clients keep no persistent copy of the issue. |
| NFR-4 | Hardware requirements: the application must run on a machine with at least a dual-core CPU and 4 GB of RAM, typical of a modern laptop or desktop. |
| NFR-5 | Network: clients and server communicate over TCP/IP (HTTP) in a local network or over the internet; a connection of at least 1 Mbit/s per client is sufficient. Without a connection a client shows the last known state read-only and a connection indicator; editing resumes after reconnecting. |
| NFR-6 | Performance: recalculating the table of contents after an edit must complete on the server within 1 second, so the users' editing flow is not interrupted. |
| NFR-7 | Data safety: the server writes the open issue to its recovery file within 5 seconds after every accepted change and restores it on the next start. After a server crash no more than 5 seconds of accepted changes may be lost; a client crash loses only the edit window that was open in that client. |
| NFR-8 | Synchronization: connected clients should show the metadata of an accepted change within 3 seconds. Uncached images load independently. |
| NFR-9 | Concurrency: the server supports at least three clients connected at the same time (one per role) without loss of changes. |
| NFR-10 | Access: Stage 1 has no passwords or accounts; a user connects with the server address and a role, and the server checks every request against the permissions of that role (FR-19). The system is intended for a trusted local network. |

**Verification scope.** The three-second synchronization target covers an accepted change's metadata. A client can show updated contents and a download indicator before it has cached the original images. The editor stays read-only while it loads and verifies those images. A 20 MiB original alone takes about 168 seconds to transfer at 1 Mbit/s. HTTP integration tests exercise three roles, early contents updates, archive round trips and recovery after a restart. The packaged Windows server also starts with a custom port and data directory.

The Linux check built the application image and `.deb` on Ubuntu 24.04 and Debian 12 (x86-64, 2 CPU cores and 4 GiB of RAM per container). On each system, the installed server accepted connections from three desktop windows under Xvfb. A separate load test used one `IssueClient` per role over loopback. Each role submitted 60 changes over 30 seconds. All 180 changes were present in the final issue, which had 36 pages, 132 articles and 13.5 MiB of images. The clients and saved archive agreed on the final state.

| System | Poll visibility (p95 / max) | Longest edit response | Final state observed in recovery archive |
|---|---:|---:|---:|
| Ubuntu 24.04 | 1,822 / 2,003 ms | 22 ms | 1,147 ms |
| Debian 12 | 1,821 / 1,997 ms | 22 ms | 1,229 ms |

Timing is measured for this workload on loopback. A throttled 1 Mbit/s connection still needs a separate test. [Linux validation logs](https://github.com/pkrasnyanskii/newspaper/actions/runs/49292402605).

## 5. Technology Stack

Stage 1 is a desktop client and a lightweight server built by three developers, which keeps the stack intentionally small. One Gradle project with three modules (`shared`: domain model and message types, `server`, `client`) lets both sides use the same classes.

| Area | Choice | Rationale |
|---|---|---|
| Language | Java 21 (LTS) | One code base for Windows and Linux (NFR-1). |
| User interface | JavaFX 21 | Cross-platform desktop UI toolkit for Java (NFR-1). |
| Domain model | Plain Java classes from the class diagram (Section 7) | The domain logic does not depend on the UI, storage or PDF libraries and can be tested on its own. |
| Architecture | Client-server: JavaFX clients and one Java server, JSON over HTTP (see [Section 7.3](#7-3-client-server-architecture)) | Lets three roles work in parallel on different computers (FR-20, NFR-9). |
| Server | Javalin (embedded Jetty), started by the same application with a `--server` option | A lightweight HTTP server without an application container or database. One distribution includes both launch modes (NFR-2). |
| Synchronization | Clients poll the server for changes every 2 seconds | The polling interval leaves time for ordinary metadata updates within the three-second target (NFR-8). |
| Data storage | Issue file on the server: JSON (Jackson) and images packed into a ZIP archive (see [Section 7.2](#7-2-data-storage-model)) | No database server is needed (NFR-3); the same format is used for the recovery file (NFR-7). |
| PDF export | Apache PDFBox 3 | Open-source library for generating print-ready PDF files (FR-17). |
| Testing | JUnit 5 | Standard unit testing framework for Java. |
| Build and packaging | Gradle, jpackage | jpackage builds installers for Windows and Linux with a bundled Java runtime (NFR-1, NFR-2). |

## 6. Use Case Diagram

The diagram below is a UML use case diagram built from the functional requirement groups in Section 3. It shows three role-based actors: an Editor, responsible for the issue as a whole (creating, saving, exporting), the cover, the table of contents and advertisements; a Journalist, responsible for articles; and a Layout Designer, responsible for text styling and page layout, including pages and page templates. Each main use case corresponds to one use case in Section 8; `<<include>>` marks steps that always happen (for example, regenerating the table of contents), `<<extend>>` marks optional steps. Each role works in its own client on its own computer at the same time as the others (UC-9); all three roles can also view the whole issue, but change only the data of their own role.

<img alt="Use case diagram" src="diagrams/usecase_diagram.png" width="720" />

## 7. System Design

This section describes the main classes, the issue archive and the client-server protocol. The diagrams show the classes and operations that explain the use cases. A `Change` carries a command kind, an object UUID, its expected version and the command payload. A `Session` gives the client a session ID and an issue snapshot.

### 7.1 <a id="7-1-class-diagram"></a>Class Diagram

<img alt="Class diagram" src="diagrams/class_diagram.png" width="100%" />

The diagram shows selected types and operations. A filled diamond indicates composition. An issue owns its cover, pages, articles, advertisements and templates. A page owns placements, and a placement owns its optional standalone image block. With shared aggregation, a placement refers to an issue-owned article or advertisement by ID and a page refers to a reusable template by ID. Removing the page removes its placements and standalone images. The issue keeps its articles, advertisements and templates.

| Class | Responsibility | Use Cases |
|---|---|---|
| Issue | Immutable edition with its cover, articles, advertisements, pages and templates. Changes go through the aggregate, which checks references and printable bounds. Page numbers follow page order, and all pages use the issue's page format. | UC-1, UC-2, UC-3, UC-5, UC-6, UC-7, UC-8 |
| Cover, ImageAsset | The cover holds the title and optional image. `ImageAsset` validates PNG and JPEG data and supplies the hash used by storage and transport. | UC-1 |
| Article | A page element with a title, author, text and images; validates that the title is not empty and applies text styles. | UC-2, UC-4 |
| StyledRange | A range of article text together with the text style applied to it; this is how an applied style is stored in the article. | UC-4 |
| TableOfContents, TocEntry | The server's issue snapshot carries a derived list of article titles and page numbers. The client presents those entries in article order and uses a dash for an unplaced article. | UC-3 |
| TextStyle | A value containing font size (6–96 pt) and normal or bold weight. Construction validates both values. | UC-4 |
| Page | Holds columns, margins, optional template ID, header/footer text and placements. Its dimensions come from the issue format and its number from its position in the issue. The printable area subtracts margins from the page size. | UC-5, UC-6, UC-7, UC-8 |
| PageTemplate | A reusable set of layout choices (columns, margins, header/footer) that can be applied to a page. | UC-5 |
| PageElement, Page.Placement | `PageElement` is a sealed interface implemented by Article, Advertisement and ImageElement. A placement pairs an element ID with a rectangle on one page. A standalone image is owned by its placement. | UC-5 |
| Advertisement | A page element made of a text field, an image, or both; detects an empty advertisement. | UC-6 |
| ImageElement | A standalone image block placed on a page. | UC-5 |
| ImageSource | Shared interface for traversing image assets. Issues, pages, placements, covers and page elements expose images through this interface. | UC-1, UC-2, UC-5, UC-6, UC-7 |
| IssueStorage, IssueDocument | `IssueStorage` reads and writes the ZIP archive, including optional recovery metadata. `IssueDocument` maps `issue.json` and checks its schema and object references. | UC-7 |
| IssueServer | Holds the open `Issue` and the connected sessions; checks every change against the role's permissions and the edit locks, applies it, increases the issue revision and hands it to `IssueStorage`. Operations: `connect`, `applyChange`, `getChanges`, `lock`, `unlock`. | UC-7, UC-9 |
| IssueClient | Sends commands through the Javalin adapter over HTTP, polls for snapshots and passes them to the UI. Operations: `connect`, `send`, `poll`. | UC-9 |
| HttpIssueServer, MainApp | Javalin HTTP adapter and JavaFX workspace. The adapter delegates to the server. The workspace uses the transport and runs PDF export locally. | UC-1–UC-9 |
| Role | Enumeration EDITOR, JOURNALIST, LAYOUT_DESIGNER; `canPerform(kind)` tells whether a change belongs to the role. | UC-9 |
| EditLock | The reservation of one article by one session, represented by the nested record `Protocol.EditLock`. Polling keeps a session's locks alive. A lock expires after two minutes without session activity. | UC-2, UC-4, UC-9 |
| PdfExporter | Renders the cover and all pages of the issue into a print-ready PDF file. | UC-8 |

### 7.2 <a id="7-2-data-storage-model"></a>Data Storage Model

An issue is stored as a single issue file with the `.issue` extension on the server's disk. The file is a ZIP archive with one JSON document that holds the whole object structure of the issue, and the image files the issue uses. The same format is used for the autosave recovery file (NFR-7). `IssueStorage` is the only class that reads and writes this format; the domain classes from Section 7.1 do not depend on it.

**Why a file and not a database.** An issue is one document of 30 to 40 pages that the application always loads into memory as a whole and saves as a whole; there are no queries across issues, and all clients work through the server, which is the only program that reads and writes the file, so there is no concurrent file access. A JSON document maps directly onto the classes of the class diagram, needs no database server (NFR-3) and can be copied, sent or backed up as one file. An embedded database (for example SQLite) would add a relational schema and a mapping layer without solving a problem the application has in Stage 1.

The diagram below shows the structure of an issue file as a UML class diagram. A composition means that one part is nested in another: a file inside the archive, or a JSON object inside another one. A dashed dependency is a reference by id (`templateId`) or by image path (`coverImage`, `image`, `images[]`). The labels on the compositions are the names of the JSON elements.

<img alt="Data storage model" src="diagrams/storage_model.png" width="100%" />

**File structure**

```
issue-42.issue              ZIP archive
├── issue.json              the issue document: format, version and all objects of the issue
├── images/
│   ├── 3a7bd3e2….jpg        every image used in the issue,
│   └── 9f86d081….png        named by the SHA-256 hash of its content
└── recovery.json           only in the recovery file: issue name in issues/ and autosave time
```

Each image is stored once, under the SHA-256 hash of its content: the same image used on the cover and in an article takes space only once, file names never collide, and an image that is no longer used is simply not written on the next save. Images are stored in the archive without compression, since JPEG and PNG files are already compressed.

**Document structure.** `issue.json` follows the composition hierarchy of the class diagram: the `Issue` object is the root and contains the objects it owns. The issue and every object that can be referenced from another object have a stable `id` (a UUID); references are stored as ids, never as copies of the object.

| JSON element | Class | Stored fields |
|---|---|---|
| root object | Issue | `format`, `formatVersion`, `id`, `issueNumber`, `publicationDate`, `pageFormat` and the elements below |
| `cover` | Cover | `title`, `coverImage` |
| `templates[]` | PageTemplate | `id`, `name`, `columns`, `margins`, `headerFooterText` |
| `articles[]` | Article | `id`, `title`, `author`, `text`, `images[]`, `styledRanges[]`, `position`, `size` |
| `articles[].styledRanges[]` | StyledRange, TextStyle | `start`, `end` - the text range in `text`; `style` - the embedded text style: `fontSize`, `fontWeight` |
| `advertisements[]` | Advertisement | `id`, `text`, `image` (`null` if the advertisement has only text), `position`, `size` |
| `pages[]` | Page | `id`, `columns`, `margins`, `headerFooterText`, `templateId` (`null` if no template is used), `elements[]` - ids of the elements placed on the page, in drawing order, `imageElements[]` |
| `pages[].imageElements[]` | ImageElement | `id`, `image`, `position`, `size`; a standalone image exists only on its page, so it is stored inside the page |

The data types from Section 7 are stored as follows:

| Data type | JSON form |
|---|---|
| `Date` | ISO 8601 string: `"2026-11-01"` |
| `Image` | Path of the image inside the archive: `"images/<sha256>.jpg"` |
| `Position` | `{ "x": 15, "y": 30 }` - millimetres from the top left corner of the page |
| `Size` | `{ "width": 120, "height": 180 }` - millimetres |
| `Margins` | `{ "top": 20, "right": 15, "bottom": 20, "left": 15 }` - millimetres |
| `TextRange` | `start` and `end` - character offsets in the article text, `end` not included |
| `FontWeight` | Name of the enum constant: `"NORMAL"`, `"BOLD"` |
| `PageFormat` | `{ "name": "A4", "width": 210, "height": 297 }` - millimetres |

Ids (`UUID` on the diagram) are stored as strings in the standard UUID form, and the autosave time in `recovery.json` (`DateTime`) as an ISO 8601 string, for example `"2026-11-01T14:05:00Z"`.

Values that are derived from other data are not stored and are recomputed after the issue is opened, so a file can never contain values that contradict each other:

- the page number of a page is its position in `pages[]` plus one;
- the size of every page is taken from the issue's `pageFormat`;
- the page number of a page element is taken from the page whose `elements[]` lists it; an article or advertisement that no page lists is not placed;
- the table of contents (`TableOfContents`, `TocEntry`) is regenerated from the articles and pages (FR-3, FR-4).

The printable rectangle is derived from the page format and its margins. Article and advertisement rectangles are stored in the corresponding records, and standalone image rectangles are stored in the page's `imageElements[]`.

**Example** (ids and hashes are shortened):

```json
{
  "format": "periodical-issue",
  "formatVersion": 2,
  "id": "0b9f6c1e…",
  "issueNumber": 42,
  "publicationDate": "2026-11-01",
  "pageFormat": { "name": "A4", "width": 210, "height": 297 },
  "cover": {
    "title": "City Herald",
    "coverImage": "images/3a7bd3e2….jpg"
  },
  "templates": [
    {
      "id": "c41d07aa…",
      "name": "Three columns",
      "columns": 3,
      "margins": { "top": 20, "right": 15, "bottom": 20, "left": 15 },
      "headerFooterText": "City Herald"
    }
  ],
  "articles": [
    {
      "id": "7f3c92e0…",
      "title": "New bridge opens",
      "author": "A. Petrova",
      "text": "The new bridge across the river opened on Monday. Traffic in the city centre…",
      "images": ["images/9f86d081….png"],
      "styledRanges": [
        { "start": 0, "end": 49, "style": { "fontSize": 14, "fontWeight": "BOLD" } }
      ],
      "position": { "x": 15, "y": 30 },
      "size": { "width": 120, "height": 180 }
    }
  ],
  "advertisements": [
    {
      "id": "e2a9415b…",
      "text": "Bakery on Main Street - fresh bread every morning",
      "image": null,
      "position": { "x": 140, "y": 230 },
      "size": { "width": 55, "height": 40 }
    }
  ],
  "pages": [
    {
      "id": "1d07b6f4…",
      "columns": 3,
      "margins": { "top": 20, "right": 15, "bottom": 20, "left": 15 },
      "headerFooterText": "City Herald - No. 42 - 1 November 2026",
      "templateId": "c41d07aa…",
      "elements": ["7f3c92e0…", "b5e8c3d2…", "e2a9415b…"],
      "imageElements": [
        {
          "id": "b5e8c3d2…",
          "image": "images/3a7bd3e2….jpg",
          "position": { "x": 140, "y": 30 },
          "size": { "width": 55, "height": 70 }
        }
      ]
    }
  ]
}
```

**Saving and opening.** The operations of `IssueStorage` work with this format as follows:

| Operation | Behaviour |
|---|---|
| `save(issue, file)` | Writes the document and images to a temporary file next to the target, then replaces it atomically. A write failure raises an `IOException` and preserves the previous file. |
| `open(file)` | Requires a valid archive, supported version, existing references, unique placements, and valid domain values. A failed check raises an `IOException` and the server keeps the open issue. Page numbers and contents are derived after opening. |
| `saveRecovery(issue, file, currentFile)` | The server checks for unsaved changes every second. It writes the latest issue to `recovery.issue` using the same atomic save, targeting at most five seconds after acceptance. In `recovery.json`, `currentFile` names the corresponding file in the server's `issues/` directory, if any, and `savedAt` records the autosave time. |
| `openRecovery(file)` | Reads the issue and validates the optional metadata using the same open archive. At startup the Editor can restore or discard the draft. Saving successfully or stopping the server normally clears recovery for the open issue. An unresolved startup draft is preserved on shutdown. |

**Format versions.** The server writes version 2 and opens the version 1 prototype archives through the same validated mapping. A newer version is rejected with a message to update the application.

**Mapping to the domain model.** `IssueDocument` maps a Jackson tree to the domain records, checks field types and resolves image references through a reader supplied by `IssueStorage`. The domain records carry no storage annotations. Archive round-trip tests check that opening a saved issue produces an equal domain value.

**Multi-user operation.** The model was designed for sharing: every object has a stable UUID, so a change always names the object it applies to; images are addressed by their content hash, so a client only has to upload images the server does not have yet. The server keeps a revision counter and per-object versions in memory only (they are not written to the file and restart from zero with the server); the rules are described in [Section 7.3](#7-3-client-server-architecture).

### 7.3 <a id="7-3-client-server-architecture"></a>Client-Server Architecture

The application is one program that can run in two modes: as a **client** (JavaFX user interface plus `IssueClient`) and as a **server** (`IssueServer`, the domain model from Section 7.1 and `IssueStorage`). A typical deployment is three computers, one per role; the server runs on any of them or on a separate machine. Clients talk only to the server, never to each other. `PdfExporter` runs on the client that requests the export, from a snapshot of the issue received from the server, so the PDF is written to the Editor's own disk (UC-8).

The distribution bundles a Java runtime. The `NewspaperServer` launcher starts in server mode, including when given options such as `--host`, `--port` and `--data-dir`. When running from source, pass `--server` to the application. Each client uses the desktop launcher.

<img alt="Deployment diagram" src="diagrams/deployment_diagram.png" width="100%" />

The root Gradle application starts either mode and runs the integration tests. Both `client` and `server` depend on `shared` and exchange HTTP messages at runtime. The client uses PDFBox. The server uses Javalin and handles archive storage.

**Protocol.** Command, snapshot and error bodies use JSON over HTTP. Image bodies carry the original bytes. After connecting the client supplies the session ID in `X-Newspaper-Session`.

| Request | Purpose | Possible refusals |
|---|---|---|
| `POST /sessions` (role) | Connect: returns the session id, the current snapshot of the issue and its revision. | - |
| `GET /issue` | Full snapshot, for reconnecting and for PDF export. | - |
| `HEAD /images/{sha256}`, `PUT /images/{sha256}`, `GET /images/{sha256}` | Check, upload or download an image by its content hash. | 422 unsupported or too large image |
| `POST /changes` | Send one change (for example *add article*, *update article content*, *style text range*, *place element*), naming the object by its UUID and the object version the client saw. | 403 not allowed for the role; 409 locked by another session or object changed meanwhile; 422 validation failed (for example empty article title) |
| `GET /changes?since=<revision>&epoch=<epoch>` | Poll about every two seconds for recent accepted-change summaries, current locks and a fresh snapshot when the revision or epoch differs. | - |
| `POST /locks/{articleId}`, `DELETE /locks/{articleId}` | Take and release the edit lock of an article. | 409 already locked |
| `DELETE /sessions/current` | End the session and release its locks. | - |
| `GET /files`, `POST /files/open`, `POST /files/save` | List, open and save server-side issues as Editor. | 403 wrong role; 409 changed revision or existing file; 422 invalid file |
| `POST /recovery` | Restore or discard a startup recovery file as Editor. | 403 wrong role; 409 outdated choice; 422 corrupt recovery |

Clients send individual changes to single objects, never the whole issue; otherwise the last save would overwrite what other roles have done in the meantime.

**What each role may change.** All roles can read the whole issue.

| Role | May change | Use cases |
|---|---|---|
| Editor | cover, issue details and page format, advertisements, saving, opening and exporting the issue | UC-1, UC-3, UC-6, UC-7, UC-8 |
| Journalist | articles: title, author, text, images | UC-2 |
| Layout Designer | text styles, pages, columns, margins, page templates, placement of article, advertisement and image blocks | UC-4, UC-5 |

**Conflicts.** The data of the roles hardly overlap, so no merge algorithm is needed: the server is the single source of truth and processes changes one at a time. Three rules cover the rest:

1. A change that names an object version older than the server's is refused with 409 and the client reloads the object.
2. Journalists edit article content and Layout Designers style it. Both roles also see its placement. The server checks article content and placement versions separately. One edit lock per article covers both, so they never edit it at the same time; when the text changes, the server trims styled ranges that no longer fit it.
3. The server builds the contents from the current articles and page order once per changed issue state when it builds the snapshot. Clients derive page numbers and printed headers and footers from that same issue state.

**Connection loss.** A client keeps its last complete issue read-only while reconnecting. Poll responses carry a bounded change summary and a current snapshot when the revision changes. When the snapshot references missing images, the client can show its updated contents and a download indicator first. Editing resumes when the complete snapshot has been checked and loaded. An edit lock expires after two minutes without activity from its session.

## 8. Use Cases

This section describes each use case in detail: the actor responsible, a precondition, a postcondition, and both a successful and an unsuccessful flow. Each use case covers one or more functional requirements from Section 3. Each use case is followed by a UML sequence diagram that shows how the objects of the classes from Section 7 interact to carry out the use case. The messages show the user actions, HTTP requests and class operations relevant to the flow; `alt` fragments show the unsuccessful flow, `opt` fragments optional steps and `loop` fragments repeated steps. The UI sketches are design references. The implemented JavaFX workspace uses Issue details, Articles, Pages and Contents tabs with role-specific actions. The text flows and sequence diagrams describe the application.

### 8.1 <a id="uc-1"></a>UC-1: Set up cover

**Actor:** Editor<br>
**Precondition:** An issue has been created and is open for editing.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the cover editing window. |
| 2 | Editor enters the issue title, issue number and issue date. |
| 3 | Editor can select a PNG or JPEG for the cover, then applies the details. |
| 4 | System saves the cover with the entered data and image. |

**Postcondition:** The issue's cover shows the entered title, number, date and optional image.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor opens the cover editing window. |
| 2 | Editor enters the issue title, issue number and issue date. |
| 3 | Editor selects a file that is not a supported image format. |
| 4 | System rejects the file and shows an error message. |

**Postcondition:** The cover keeps its previous data, no invalid file is saved.

**Sequence diagram - UC-1: Set up cover**

<img alt="Sequence diagram UC-1: Set up cover" src="diagrams/sequence_uc1.png" />

**User interface sketch - UC-1: Set up cover**

<img alt="User interface sketch UC-1: Set up cover" src="diagrams/ui_uc1.png" width="100%" />

### 8.2 <a id="uc-2"></a>UC-2: Manage articles

**Actor:** Journalist<br>
**Precondition:** An issue is open for editing.

| Step | Successful flow |
|---|---|
| 1 | Journalist opens the "New article" window. |
| 2 | Journalist enters a title, author name and body text. |
| 3 | Journalist optionally adds one or more images to the article. |
| 4 | Journalist saves the article. |
| 5 | System adds the article to the issue and regenerates the table of contents (see [UC-3](#uc-3)). |

**Postcondition:** The new article is part of the issue and appears in the table of contents (with "-" as its page number until it is placed on a page, see [UC-5](#uc-5)).

| Step | Unsuccessful flow |
|---|---|
| 1 | Journalist opens the "New article" window. |
| 2 | Journalist leaves the title field empty and saves the article. |
| 3 | System detects the missing title and shows an error message. |
| 4 | Journalist stays in the editing window with the entered text preserved. |

**Postcondition:** No incomplete article is added to the issue.

*Editing an existing article follows the same steps (the same setters are called on the existing article), with the window pre-filled with the article's current data. Deleting an article removes it from the issue and from its page. Both actions also regenerate the table of contents (see [UC-3](#uc-3)); the sequence diagram shows the creation flow and the lock used for edits and deletion.*

*If another user holds the edit lock of the article (see [UC-9](#uc-9)), the system does not open it for editing and shows who is editing it.*

**Sequence diagram - UC-2: Manage articles**

<img alt="Sequence diagram UC-2: Manage articles" src="diagrams/sequence_uc2.png" />

**User interface sketch - UC-2: Manage articles**

<img alt="User interface sketch UC-2: Manage articles" src="diagrams/ui_uc2.png" width="100%" />

### 8.3 <a id="uc-3"></a>UC-3: Manage table of contents

**Actor:** Editor<br>
**Precondition:** An issue contains at least one article.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the table of contents view. |
| 2 | System lists every article's title together with its current page number ("-" for an article that is not placed yet). |
| 3 | An article is added or removed ([UC-2](#uc-2)) or moved to another page ([UC-5](#uc-5)). |
| 4 | System regenerates the table of contents automatically and the view shows the new titles and page numbers. |

**Postcondition:** The table of contents matches the current set and order of articles.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor opens the table of contents view. |
| 2 | Editor selects an entry to try to change its page number. |
| 3 | The read-only view explains that page numbers come from layout. |

**Postcondition:** The table of contents keeps its automatically generated values, unaffected by the attempted edit.

**Sequence diagram - UC-3: Manage table of contents**

<img alt="Sequence diagram UC-3: Manage table of contents" src="diagrams/sequence_uc3.png" />

**User interface sketch - UC-3: Manage table of contents**

<img alt="User interface sketch UC-3: Manage table of contents" src="diagrams/ui_uc3.png" width="100%" />

### 8.4 <a id="uc-4"></a>UC-4: Style article text

**Actor:** Layout Designer<br>
**Precondition:** An article exists in the issue and contains text.

| Step | Successful flow |
|---|---|
| 1 | Layout Designer selects a block of article text. |
| 2 | Layout Designer opens the text style panel. |
| 3 | Layout Designer sets a font size and font weight for the selection. |
| 4 | System checks the font size, applies the style to the selected text and stores it in the article. |

**Postcondition:** The selected text is displayed with the chosen font size and weight.

| Step | Unsuccessful flow |
|---|---|
| 1 | Layout Designer selects a block of article text. |
| 2 | Layout Designer enters a font size value outside the allowed range. |
| 3 | System rejects the value and shows the allowed range. |

**Postcondition:** The text keeps its previous style, no invalid value is applied.

*Styling an article takes the same edit lock as editing it (see [UC-9](#uc-9)).*

**Sequence diagram - UC-4: Style article text**

<img alt="Sequence diagram UC-4: Style article text" src="diagrams/sequence_uc4.png" />

**User interface sketch - UC-4: Style article text**

<img alt="User interface sketch UC-4: Style article text" src="diagrams/ui_uc4.png" width="100%" />

### 8.5 <a id="uc-5"></a>UC-5: Manage page layout

**Actor:** Layout Designer<br>
**Precondition:** An issue is open. The Layout Designer can add its first page.

| Step | Successful flow |
|---|---|
| 1 | Layout Designer opens the page layout view for a page, optionally adding a new page first; the system then renumbers all pages and updates their headers/footers. |
| 2 | Layout Designer sets the number of text columns and the page's margins. |
| 3 | Layout Designer applies a saved page template, if one exists. |
| 4 | Layout Designer places article blocks, advertisement blocks and standalone images on the page (see [UC-2](#uc-2), [UC-6](#uc-6)). |
| 5 | System checks that each block fits into the printable area, places it and regenerates the table of contents (see [UC-3](#uc-3)). |
| 6 | Layout Designer optionally saves the page's layout as a reusable page template. |

**Postcondition:** The page shows the chosen columns, margins, placed elements and the correct page number; the table of contents shows the new page numbers.

*Removing a page works the same way as adding one: the system renumbers the remaining pages and updates their headers/footers.*

| Step | Unsuccessful flow |
|---|---|
| 1 | Layout Designer opens the page layout view for a page. |
| 2 | Layout Designer tries to place a block outside the page's printable area. |
| 3 | System blocks the placement and shows the page's usable boundaries. |

**Postcondition:** The page layout remains unchanged, the block is not placed outside the boundaries.

**Sequence diagram - UC-5: Manage page layout**

<img alt="Sequence diagram UC-5: Manage page layout" src="diagrams/sequence_uc5.png" />

**User interface sketch - UC-5: Manage page layout**

<img alt="User interface sketch UC-5: Manage page layout" src="diagrams/ui_uc5.png" width="100%" />

### 8.6 <a id="uc-6"></a>UC-6: Manage advertisements

**Actor:** Editor<br>
**Precondition:** An issue contains at least one page.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the "New advertisement" window. |
| 2 | Editor chooses a text field, an image, or both for the advertisement. |
| 3 | Editor places the advertisement block on a page. |
| 4 | System checks that the block fits into the page's printable area (as in [UC-5](#uc-5)) and adds the advertisement to the issue. |

**Postcondition:** The advertisement block appears on the chosen page.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor opens the "New advertisement" window. |
| 2 | Editor tries to save an advertisement with neither text nor an image set. |
| 3 | System detects the empty advertisement and shows an error message. |

**Postcondition:** No empty advertisement block is added to the issue.

*If the block does not fit into the printable area, the system shows the page's usable boundaries and the advertisement is not added. Editing an existing advertisement uses the same window pre-filled with its current data; deleting it removes it from the issue and from its page.*

**Sequence diagram - UC-6: Manage advertisements**

<img alt="Sequence diagram UC-6: Manage advertisements" src="diagrams/sequence_uc6.png" />

**User interface sketch - UC-6: Manage advertisements**

<img alt="User interface sketch UC-6: Manage advertisements" src="diagrams/ui_uc6.png" width="100%" />

### 8.7 <a id="uc-7"></a>UC-7: Manage issue

**Actor:** Editor<br>
**Precondition:** The application is running.

| Step | Successful flow |
|---|---|
| 1 | The Editor connects the desktop client to the running server. If the server has a recovery file, the Editor can choose to restore or discard it. |
| 2 | After resolving any recovery offer, the Editor can continue with the recovered issue, open a saved issue, or create a new issue and choose its page format. |
| 3 | While the issue is open, the server saves it to the recovery file within 5 seconds after every accepted change. |
| 4 | Editor saves the issue to a file on the server. |

**Postcondition:** The issue is open for editing and its current state is saved to the chosen file.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor chooses to open a saved issue. |
| 2 | Editor selects a file that is damaged or is not an issue file. |
| 3 | System shows an error message and does not open the file. |

**Postcondition:** The previously open issue (if any) stays open unchanged. If saving fails (for example, the disk is full), the system shows an error and the issue stays open with its edits.

**Sequence diagram - UC-7: Manage issue**

<img alt="Sequence diagram UC-7: Manage issue" src="diagrams/sequence_uc7.png" />

**User interface sketch - UC-7: Manage issue**

<img alt="User interface sketch UC-7: Manage issue" src="diagrams/ui_uc7.png" width="100%" />

### 8.8 <a id="uc-8"></a>UC-8: Export issue

**Actor:** Editor<br>
**Precondition:** An issue is open and contains at least one content page.

| Step | Successful flow |
|---|---|
| 1 | Editor chooses "Export to PDF" and selects a target file. |
| 2 | System renders the cover and every page with its placed elements, page numbers and headers/footers. |
| 3 | System writes the PDF file and reports success. |

**Postcondition:** A print-ready PDF of the issue exists at the chosen location.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor chooses "Export to PDF" and selects a target file. |
| 2 | Rendering reports an overflow or unsupported character, or the destination file cannot be written. |
| 3 | System shows an error message. |

**Postcondition:** The issue and any previous PDF at the target path stay unchanged.

**Sequence diagram - UC-8: Export issue**

<img alt="Sequence diagram UC-8: Export issue" src="diagrams/sequence_uc8.png" />

**User interface sketch - UC-8: Export issue**

<img alt="User interface sketch UC-8: Export issue" src="diagrams/ui_uc8.png" width="100%" />

### 8.9 <a id="uc-9"></a>UC-9: Work on a shared issue

**Actor:** Editor, Journalist or Layout Designer<br>
**Precondition:** A server is running and an issue is open on it (see [UC-7](#uc-7)).

| Step | Successful flow |
|---|---|
| 1 | User enters the server address and chooses a role. |
| 2 | System connects the client, loads the current state of the issue and shows the views and actions available for the role. |
| 3 | User works in their role (UC-1 to UC-8); each change is sent to the server. |
| 4 | System checks and applies the change, schedules recovery saving and shows it to the other connected users within the NFR-8 target. |
| 5 | When User opens an article for editing, the system reserves it (edit lock) and shows other users that the article is being edited; the lock is released when User saves, cancels or disconnects. |

**Postcondition:** All connected users see the same current state of the issue.

| Step | Unsuccessful flow |
|---|---|
| 1 | Journalist is editing an article. |
| 2 | Layout Designer tries to open or style the same article. |
| 3 | The workspace shows the role that holds the lock. A stale client that tries to acquire it receives HTTP 409 with the same role. |

**Postcondition:** The article is not changed by the second user, who can still view it and work with other elements.

*If the connection is lost, the client becomes read-only, shows a connection indicator and reconnects automatically; changes that were not accepted by the server are not applied (see [Section 7.3](#7-3-client-server-architecture)).*

**Sequence diagram - UC-9: Work on a shared issue**

<img alt="Sequence diagram UC-9: Work on a shared issue" src="diagrams/sequence_uc9.png" />

**User interface sketch - UC-9: Work on a shared issue**

<img alt="User interface sketch UC-9: Work on a shared issue" src="diagrams/ui_uc9.png" width="100%" />
