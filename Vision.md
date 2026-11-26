# Vision Document

**Periodical Publishing Software** - Stage 1

Bukhanov Bogdan Pavlovich, group 24215<br>
Kiryushin Ivan Sergeevich, group 24215<br>
Krasnyanski Petr Mikhailovich, group 24214

Curator: Ivan Mikhailovich Kuzin

NSU FIT

[VPP Files](https://github.com/pkrasnyanskii/newspaper/blob/f32a663167737f78133aee74b9185427879c21f1/Periodical_Publishing_Software.vpp)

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
- **Text style** - a named combination of font size and font weight applied to a block of article text.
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
| FR-1 | Cover | The Editor can set up an issue's cover: title, issue number, issue date, and a cover image. | [UC-1](#uc-1) |
| FR-2 | Articles | The Journalist can create, edit and delete articles, each with a title, author, text and images. | [UC-2](#uc-2) |
| FR-3 | Table of contents | The system generates a table of contents from the issue's articles. | [UC-3](#uc-3) |
| FR-4 | Table of contents | The table of contents updates automatically whenever articles are added, removed, edited or moved - no manual correction of page numbers. | [UC-3](#uc-3) |
| FR-5 | Styling | The Layout Designer can set text layout and styling for article text - font size and font weight. | [UC-4](#uc-4) |
| FR-6 | Page layout | The Layout Designer can save a page's layout as a page template and reuse it across pages. | [UC-5](#uc-5) |
| FR-7 | Page layout | The Layout Designer can lay out article text in columns on a page. | [UC-5](#uc-5) |
| FR-8 | Page layout | The Layout Designer can place article blocks, advertisement blocks and standalone images on a page. | [UC-5](#uc-5) |
| FR-9 | Page layout | Page numbers are generated automatically. | [UC-5](#uc-5) |
| FR-10 | Page layout | Each page shows a header/footer containing the issue number, publication date and similar auxiliary information. | [UC-5](#uc-5) |
| FR-11 | Page layout | The Layout Designer can configure a page's margins. | [UC-5](#uc-5) |
| FR-12 | Advertisements | The Editor can add a text-field advertisement block to a page. | [UC-6](#uc-6) |
| FR-13 | Advertisements | The Editor can add an image-based advertisement block to a page. | [UC-6](#uc-6) |
| FR-14 | Advertisements | The Editor can edit and delete advertisements already added to the issue. | [UC-6](#uc-6) |
| FR-15 | Page layout | The Layout Designer can add and remove pages; page numbers and headers/footers of all pages are updated automatically. | [UC-5](#uc-5) |
| FR-16 | Issue | The Editor can create a new issue on the server, open a saved issue file and save the issue to a file. The server stores the open issue automatically after every accepted change and restores it after a crash (see NFR-7). | [UC-7](#uc-7) |
| FR-17 | Issue | The Editor can export the issue to a print-ready PDF file. | [UC-8](#uc-8) |
| FR-18 | Issue | When creating an issue, the Editor chooses its page format (for example A4 or A3); every page of the issue has this size. | [UC-7](#uc-7) |
| FR-19 | Collaboration | When connecting to the server, the user chooses a role (Editor, Journalist or Layout Designer). The system accepts only the operations of that role and refuses all others. | [UC-9](#uc-9) |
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
| NFR-8 | Synchronization: a change accepted by the server is shown on all other connected clients within 3 seconds. |
| NFR-9 | Concurrency: the server supports at least three clients connected at the same time (one per role) without loss of changes. |
| NFR-10 | Access: Stage 1 has no passwords or accounts; a user connects with the server address and a role, and the server checks every request against the permissions of that role (FR-19). The system is intended for a trusted local network. |

## 5. Technology Stack

Stage 1 is a desktop client and a lightweight server built by three developers, which keeps the stack intentionally small. One Gradle project with three modules (`shared`: domain model and message types, `server`, `client`) lets both sides use the same classes.

| Area | Choice | Rationale |
|---|---|---|
| Language | Java 21 (LTS) | One code base for Windows and Linux (NFR-1). |
| User interface | JavaFX 21 | Cross-platform desktop UI toolkit for Java (NFR-1). |
| Domain model | Plain Java classes from the class diagram (Section 7) | The domain logic does not depend on the UI, storage or PDF libraries and can be tested on its own. |
| Architecture | Client-server: JavaFX clients and one Java server, JSON over HTTP (see [Section 7.3](#7-3-client-server-architecture)) | Lets three roles work in parallel on different computers (FR-20, NFR-9). |
| Server | Javalin (embedded Jetty), started by the same application with a `--server` option | A lightweight HTTP server without an application container or database; one jar for client and server (NFR-2). |
| Synchronization | Clients poll the server for changes every 2 seconds; WebSocket push may replace polling later | Simple and robust, meets the 3-second limit (NFR-8). |
| Data storage | Issue file on the server: JSON (Jackson) and images packed into a ZIP archive (see [Section 7.2](#7-2-data-storage-model)) | No database server is needed (NFR-3); the same format is used for the recovery file (NFR-7). |
| PDF export | Apache PDFBox 3 | Open-source library for generating print-ready PDF files (FR-17). |
| Testing | JUnit 5 | Standard unit testing framework for Java. |
| Build and packaging | Gradle, jpackage | jpackage builds installers for Windows and Linux with a bundled Java runtime (NFR-1, NFR-2). |

## 6. Use Case Diagram

The diagram below is a UML use case diagram built from the functional requirement groups in Section 3. It shows three role-based actors: an Editor, responsible for the issue as a whole (creating, saving, exporting), the cover, the table of contents and advertisements; a Journalist, responsible for articles; and a Layout Designer, responsible for text styling and page layout, including pages and page templates. Each main use case corresponds to one use case in Section 8; `<<include>>` marks steps that always happen (for example, regenerating the table of contents), `<<extend>>` marks optional steps. Each role works in its own client on its own computer at the same time as the others (UC-9); all three roles can also view the whole issue, but change only the data of their own role.

<img alt="Use case diagram" src="diagrams/usecase_diagram.png" width="720" />

## 7. System Design

This section describes the structure of the system as a UML class diagram (7.1), the model in which an issue is stored on the server (7.2) and the client-server architecture with the rules of synchronization (7.3). The classes and their operations are derived from the use cases in Section 8: every step that a Journalist, Editor or Layout Designer performs in UC-1 to UC-9 is covered by a public operation of one of the classes below. At this stage only public operations are shown. Simple value types (`Date`, `File`, `Image`, `Position`, `Size`, `Margins`, `Rectangle`, `TextRange`, `FontWeight`, `PageFormat`, `Change`, `Session`) are treated as data types and are not drawn as separate classes. `Change` is one change sent by a client (its kind, the UUID and version of the object it changes and the new values); `Session` is what a client receives on connection (session id, snapshot of the issue and its revision).

### 7.1 <a id="7-1-class-diagram"></a>Class Diagram

<img alt="Class diagram" src="diagrams/class_diagram.png" width="100%" />

The main classes of the diagram:

| Class | Responsibility | Use Cases |
|---|---|---|
| Issue | The edition being prepared. Owns its cover, pages, articles, advertisements, page templates and table of contents. All placements go through `placeElement`, so the issue regenerates the table of contents itself; `addPage`/`removePage` renumber pages and update headers/footers automatically. Holds the page format of the issue and passes its size to every page (`setPageFormat`, `addPage`). | UC-1, UC-2, UC-3, UC-5, UC-6, UC-7, UC-8 |
| Cover | Title and cover image of the issue; rejects files that are not a supported image format. | UC-1 |
| Article | A page element with a title, author, text and images; validates that the title is not empty and applies text styles. | UC-2, UC-4 |
| StyledRange | A range of article text together with the text style applied to it; this is how an applied style is stored in the article. | UC-4 |
| TableOfContents, TocEntry | The list of article titles and page numbers, regenerated automatically; entries are read-only. | UC-3 |
| TextStyle | A named combination of font size and font weight; checks the allowed font size range. | UC-4 |
| Page | One page of the issue: page size, columns, margins, page number, header/footer and the elements placed on it; the printable area is the page size minus the margins, and placements outside it are refused. | UC-5, UC-6, UC-7, UC-8 |
| PageTemplate | A reusable set of layout choices (columns, margins, header/footer) that can be applied to a page. | UC-5 |
| PageElement | Abstract base class for everything that can be placed on a page (position, size). Its page number is derived from the page it is placed on. | UC-5 |
| Advertisement | A page element made of a text field, an image, or both; detects an empty advertisement. | UC-6 |
| ImageElement | A standalone image block placed on a page. | UC-5 |
| IssueStorage | Saves and opens issue files on the server, autosaves the open issue to a recovery file after accepted changes and restores it after a server crash. | UC-7 |
| IssueServer | Holds the open `Issue` and the connected sessions; checks every change against the role's permissions and the edit locks, applies it, increases the issue revision and hands it to `IssueStorage`. Operations: `connect`, `applyChange`, `getChanges`, `lock`, `unlock`. | UC-7, UC-9 |
| IssueClient | The client side of the connection: sends the user's changes to `IssueServer`, polls for changes of other users and passes them to the UI. Operations: `connect`, `send`, `poll`. | UC-9 |
| Role | Enumeration EDITOR, JOURNALIST, LAYOUT_DESIGNER; `canPerform(change)` tells whether a change belongs to the role. | UC-9 |
| EditLock | The reservation of one article by one session; expires after 2 minutes without activity. | UC-2, UC-4, UC-9 |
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
└── recovery.json           only in the recovery file: path of the original issue file and autosave time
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

- the page number of a page is its position in `pages[]` plus one (`renumberPages`);
- the size of every page (`Page.pageSize`) is taken from the issue's `pageFormat`;
- the page number of a page element is taken from the page whose `elements[]` lists it; an article or advertisement that no page lists is not placed;
- the table of contents (`TableOfContents`, `TocEntry`) is regenerated from the articles and pages (FR-3, FR-4).

`Rectangle` values (`getBounds`, `getPrintableArea`) are computed and `File` values are only passed to operations, so neither is stored.

**Example** (ids and hashes are shortened):

```json
{
  "format": "periodical-issue",
  "formatVersion": 1,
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
| `save(issue, file)` | Writes the document and the images to a temporary file next to the target (`issue-42.issue.tmp`) and then replaces the target with an atomic rename. If writing fails, for example because the disk is full, the previous version of the file stays intact and the operation returns `false` (UC-7). |
| `open(file)` | Reads the archive and checks it: `issue.json` is present, `format` is `"periodical-issue"`, `formatVersion` is supported, every referenced id and image exists, every element is listed on at most one page, and the objects pass the same checks as user input (for example `Article.isValid()`). If any check fails, the operation returns `null` and the file is not opened (UC-7, unsuccessful flow). Otherwise page numbers and the table of contents are recomputed. |
| `autosave(issue)` | Within 5 seconds after every accepted change, if the issue has unsaved changes, the server writes it in the same format and in the same atomic way to the recovery file in the server's data folder: `%LOCALAPPDATA%\PeriodicalPublishing\recovery.issue` on Windows, `~/.local/share/periodical-publishing/recovery.issue` on Linux. The recovery file also contains an entry `recovery.json` with the path of the issue file it belongs to (if the issue has been saved before) and the autosave time. |
| `hasRecoveryFile()`, `restore()` | On start, the server checks whether the recovery file exists; `restore()` reads it in the same way as `open()`. The recovery file is deleted after a successful save and when the server is stopped normally. |

**Format versions.** `formatVersion` is increased whenever the structure of `issue.json` changes. `IssueStorage` can read every earlier version by converting it step by step to the current one (version 1 to 2, 2 to 3 and so on) before mapping it to domain objects; a file with a newer version than the application supports is rejected with a message to update the application.

**Mapping to the domain model.** `IssueStorage` maps the domain objects to a set of plain document records (Java records) that mirror `issue.json` one to one - the `IssueDocument` and `...Record` classes on the diagram above - and reads and writes these records with Jackson. The domain classes therefore carry no storage annotations, the class diagram in Section 7.1 does not change, and the mapping can be tested on its own: an issue that is saved and opened again must be equal to the original.

**Multi-user operation.** The model was designed for sharing: every object has a stable UUID, so a change always names the object it applies to; images are addressed by their content hash, so a client only has to upload images the server does not have yet. The server keeps a revision counter and per-object versions in memory only (they are not written to the file and restart from zero with the server); the rules are described in [Section 7.3](#7-3-client-server-architecture).

### 7.3 <a id="7-3-client-server-architecture"></a>Client-Server Architecture

The application is one program that can run in two modes: as a **client** (JavaFX user interface plus `IssueClient`) and as a **server** (`IssueServer`, the domain model from Section 7.1 and `IssueStorage`). A typical deployment is three computers, one per role; the server runs on any of them or on a separate machine. Clients talk only to the server, never to each other. `PdfExporter` runs on the client that requests the export, from a snapshot of the issue received from the server, so the PDF is written to the Editor's own disk (UC-8).

The UML deployment diagram below shows this deployment: three client computers, one per role, and one server machine that runs the same `newspaper.jar` with the `--server` option and keeps the issue file and the recovery file on its disk.

<img alt="Deployment diagram" src="diagrams/deployment_diagram.png" width="100%" />

**Protocol.** JSON over HTTP; every request carries the session id received on connection.

| Request | Purpose | Possible refusals |
|---|---|---|
| `POST /sessions` (role) | Connect: returns the session id, the current snapshot of the issue and its revision. | - |
| `GET /issue` | Full snapshot, for reconnecting and for PDF export. | - |
| `PUT /images/{sha256}`, `GET /images/{sha256}` | Upload or download an image by its content hash. | 422 unsupported or too large image |
| `POST /changes` | Send one change (for example *add article*, *update article content*, *style text range*, *place element*), naming the object by its UUID and the object version the client saw. | 403 not allowed for the role; 409 locked by another session or object changed meanwhile; 422 validation failed (for example empty article title) |
| `GET /changes?since=<revision>` | Polling every 2 seconds: all accepted changes after the given revision. | - |
| `POST /locks/{articleId}`, `DELETE /locks/{articleId}` | Take and release the edit lock of an article. | 409 already locked |

Clients send individual changes to single objects, never the whole issue; otherwise the last save would overwrite what other roles have done in the meantime.

**What each role may change.** All roles can read the whole issue.

| Role | May change | Use cases |
|---|---|---|
| Editor | cover, issue details and page format, advertisements, saving, opening and exporting the issue | UC-1, UC-3, UC-6, UC-7, UC-8 |
| Journalist | articles: title, author, text, images | UC-2 |
| Layout Designer | text styles, pages, columns, margins, page templates, placement of article, advertisement and image blocks | UC-4, UC-5 |

**Conflicts.** The data of the roles hardly overlap, so no merge algorithm is needed: the server is the single source of truth and processes changes one at a time. Three rules cover the rest:

1. A change that names an object version older than the server's is refused with 409 and the client reloads the object.
2. The only shared object is an article: the Journalist changes its text and the Layout Designer styles it. One edit lock per article covers both, so they never edit it at the same time; when the text changes, the server trims styled ranges that no longer fit it.
3. Page numbers and the table of contents are derived data, recomputed by the server after every change and sent to the clients as part of the changes.

**Connection loss.** A client that loses the connection becomes read-only and tries to reconnect; on success it fetches the changes since its last revision (or a full snapshot). Edit locks of a session that is silent for 2 minutes are released.

## 8. Use Cases

This section describes each use case in detail: the actor responsible, a precondition, a postcondition, and both a successful and an unsuccessful flow. Each use case covers one or more functional requirements from Section 3. Each use case is followed by a UML sequence diagram that shows how the objects of the classes from Section 7 interact to carry out the use case. The messages are the public operations from the class diagram; `alt` fragments show the unsuccessful flow, `opt` fragments optional steps and `loop` fragments repeated steps. Below the sequence diagram, a user interface sketch shows the windows the user works with in the successful and unsuccessful flows; the numbered black circles refer to the step numbers in the flow tables.

### 8.1 <a id="uc-1"></a>UC-1: Set up cover

**Actor:** Editor<br>
**Precondition:** An issue has been created and is open for editing.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the cover editing window. |
| 2 | Editor enters the issue title, issue number and issue date. |
| 3 | Editor selects an image file for the cover. |
| 4 | System saves the cover with the entered data and image. |

**Postcondition:** The issue's cover shows the entered title, number, date and image.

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

*Editing an existing article follows the same steps (the same setters are called on the existing article), with the window pre-filled with the article's current data. Deleting an article removes it from the issue and from its page. Both actions also regenerate the table of contents (see [UC-3](#uc-3)); the sequence diagram shows creating and deleting.*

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
| 2 | Editor attempts to type a page number for an entry directly. |
| 3 | System rejects the manual edit, since page numbers are generated automatically. |
| 4 | Editor is informed that page numbers cannot be edited directly. |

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
**Precondition:** An issue contains at least one page.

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
| 1 | The Editor starts the application in server mode or connects to a running server; if the server has a recovery file, the system offers to restore it. |
| 2 | Editor restores the recovered issue, opens a saved issue file or creates a new issue and chooses its page format. |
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
**Precondition:** An issue is open and contains at least one page.

| Step | Successful flow |
|---|---|
| 1 | Editor chooses "Export to PDF" and selects a target file. |
| 2 | System renders the cover and every page with its placed elements, page numbers and headers/footers. |
| 3 | System writes the PDF file and reports success. |

**Postcondition:** A print-ready PDF of the issue exists at the chosen location.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor chooses "Export to PDF" and selects a target file. |
| 2 | The file cannot be written (no write permission or not enough disk space). |
| 3 | System shows an error message. |

**Postcondition:** No PDF file is created; the issue is unchanged.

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
| 4 | System checks, applies and saves the change and shows it to all other connected users within 3 seconds. |
| 5 | When User opens an article for editing, the system reserves it (edit lock) and shows other users that the article is being edited; the lock is released when User saves, cancels or disconnects. |

**Postcondition:** All connected users see the same current state of the issue.

| Step | Unsuccessful flow |
|---|---|
| 1 | Journalist is editing an article. |
| 2 | Layout Designer tries to open or style the same article. |
| 3 | System refuses, because the article is locked, and shows who is editing it. |

**Postcondition:** The article is not changed by the second user, who can still view it and work with other elements.

*If the connection is lost, the client becomes read-only, shows a connection indicator and reconnects automatically; changes that were not accepted by the server are not applied (see [Section 7.3](#7-3-client-server-architecture)).*

**Sequence diagram - UC-9: Work on a shared issue**

<img alt="Sequence diagram UC-9: Work on a shared issue" src="diagrams/sequence_uc9.png" />

**User interface sketch - UC-9: Work on a shared issue**

<img alt="User interface sketch UC-9: Work on a shared issue" src="diagrams/ui_uc9.png" width="100%" />
