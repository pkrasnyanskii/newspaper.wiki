# Vision Document

**Periodical Publishing Software** - Stage 1

Bukhanov Bogdan Pavlovich, group 24215<br>
Kiryushin Ivan Sergeevich, group 24215<br>
Krasnyanski Petr Mikhailovich, group 24214

Curator: Ivan Mikhailovich Kuzin

NSU FIT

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
8. [Use Cases](#8-use-cases)
   - 8.1 [UC-1: Set up cover](#uc-1)
   - 8.2 [UC-2: Manage articles](#uc-2)
   - 8.3 [UC-3: Manage table of contents](#uc-3)
   - 8.4 [UC-4: Style article text](#uc-4)
   - 8.5 [UC-5: Manage page layout](#uc-5)
   - 8.6 [UC-6: Manage advertisements](#uc-6)
   - 8.7 [UC-7: Manage issue](#uc-7)
   - 8.8 [UC-8: Export issue](#uc-8)

---

## 1. Introduction

The goal of this project is to build software for creating multi-page periodical publications - newspapers, journals and similar old-school printed editions - as an alternative to the mix of general office tools and manual layout that small editorial teams rely on today.

Stage 1 is being developed by a team of three people and covers a single-user workflow: creating and saving an issue, putting together its cover, articles, table of contents, styling, page layout and advertisements, and exporting the result to a print-ready PDF. This document describes Stage 1 only.

Section 6 shows this functionality as a use case diagram, grouped by role: Editor, Journalist and Layout Designer. Section 7 describes the system design as a class diagram, and Section 8 describes each use case in detail. In Stage 1 a single user takes on all three roles; the split becomes relevant if the application is later extended to a multi-user workflow.

## 2. Glossary

- **Issue** - one published edition of the periodical, identified by an issue number and a date.
- **Cover** - the first page of an issue: title, issue number, date and a cover image.
- **Article** - a piece of editorial content: a title, an author, body text and, optionally, images.
- **Advertisement** - a block placed on a page, made of a text field, an image, or both.
- **Page** - one printed sheet of an issue, with its own number, margins and a set of elements placed on it.
- **Page element** - anything that can be placed on a page: an article, an advertisement or a standalone image block.
- **Image block** - a standalone image placed on a page, not part of an article or an advertisement.
- **Page template** - a saved set of layout choices (columns, margins, header/footer content) that can be reused on other pages.
- **Text style** - a named combination of font size and font weight applied to a block of article text.
- **Table of contents** - a list of article titles and their page numbers, generated from the current layout of the issue.
- **Recovery file** - a local copy of the open issue written automatically by autosave, used to restore unsaved edits after a crash.

## 3. Functional Requirements

The table below lists every functional requirement, the area of functionality it belongs to, and the use case in Section 8 that describes it step by step.

| ID | Type | Requirement | Use Case |
|---|---|---|---|
| FR-1 | Cover | The user can set up an issue's cover: title, issue number, issue date, and a cover image. | [UC-1](#uc-1) |
| FR-2 | Articles | The user can create, edit and delete articles, each with a title, author, text and images. | [UC-2](#uc-2) |
| FR-3 | Table of contents | The system generates a table of contents from the issue's articles. | [UC-3](#uc-3) |
| FR-4 | Table of contents | The table of contents updates automatically whenever articles are added, removed, edited or moved - no manual correction of page numbers. | [UC-3](#uc-3) |
| FR-5 | Styling | The user can set text layout and styling for article text - font size and font weight. | [UC-4](#uc-4) |
| FR-6 | Page layout | The user can save a page's layout as a page template and reuse it across pages. | [UC-5](#uc-5) |
| FR-7 | Page layout | The user can lay out article text in columns on a page. | [UC-5](#uc-5) |
| FR-8 | Page layout | The user can place article blocks, advertisement blocks and standalone images on a page. | [UC-5](#uc-5) |
| FR-9 | Page layout | Page numbers are generated automatically. | [UC-5](#uc-5) |
| FR-10 | Page layout | Each page shows a header/footer containing the issue number, publication date and similar auxiliary information. | [UC-5](#uc-5) |
| FR-11 | Page layout | The user can configure a page's margins. | [UC-5](#uc-5) |
| FR-12 | Advertisements | The user can add a text-field advertisement block to a page. | [UC-6](#uc-6) |
| FR-13 | Advertisements | The user can add an image-based advertisement block to a page. | [UC-6](#uc-6) |
| FR-14 | Advertisements | The user can edit and delete advertisements already added to the issue. | [UC-6](#uc-6) |
| FR-15 | Page layout | The user can add and remove pages; page numbers and headers/footers of all pages are updated automatically. | [UC-5](#uc-5) |
| FR-16 | Issue | The user can create a new issue, save it to a local file and open a saved issue. The open issue is autosaved and can be restored after a crash (see NFR-7). | [UC-7](#uc-7) |
| FR-17 | Issue | The user can export the issue to a print-ready PDF file. | [UC-8](#uc-8) |

## 4. Non-Functional Requirements

The requirements below describe the platform, deployment and resource characteristics the application must meet, rather than a single feature.

| ID | Requirement |
|---|---|
| NFR-1 | Platform: the application is a native desktop application, not a web application, and must run on Windows 11 (version 23H2 or later, x64) and on Linux - Ubuntu 24.04 LTS and Debian 12 (x86-64). |
| NFR-2 | Hosting: the application requires no external hosting or server infrastructure; it runs entirely on the user's local machine. |
| NFR-3 | Data storage: issue data must be stored locally on the user's machine; the application does not require a database server. |
| NFR-4 | Hardware requirements: the application must run on a machine with at least a dual-core CPU and 4 GB of RAM, typical of a modern laptop or desktop. |
| NFR-5 | Network: Stage 1 does not require network access or a minimum bandwidth; the application works fully offline. |
| NFR-6 | Performance: recalculating the table of contents after an edit must complete within 1 second, so the user's editing flow is not interrupted. |
| NFR-7 | Data safety: in the event of an application crash or unexpected shutdown, no more than 5 minutes of unsaved edits may be lost; the application must autosave the current issue to a local recovery file at least every 5 minutes and offer to restore it on the next launch. |

## 5. Technology Stack

Stage 1 is a single-user desktop application built by three developers, which keeps the stack intentionally small.

| Area | Choice | Rationale |
|---|---|---|
| Language | Java 21 (LTS) | One code base for Windows and Linux (NFR-1). |
| User interface | JavaFX 21 | Cross-platform desktop UI toolkit for Java (NFR-1). |
| Domain model | Plain Java classes from the class diagram (Section 7) | The domain logic does not depend on the UI, storage or PDF libraries and can be tested on its own. |
| Data storage | Local issue file: JSON (Jackson) and images packed into a ZIP archive | No database server is needed (NFR-3); the same format is used for the autosave recovery file (NFR-7). |
| PDF export | Apache PDFBox 3 | Open-source library for generating print-ready PDF files (FR-17). |
| Testing | JUnit 5 | Standard unit testing framework for Java. |
| Build and packaging | Gradle, jpackage | jpackage builds installers for Windows and Linux with a bundled Java runtime (NFR-1, NFR-2). |

## 6. Use Case Diagram

The diagram below is a UML use case diagram built from the functional requirement groups in Section 3. It shows three role-based actors: an Editor, responsible for the issue as a whole (creating, saving, exporting), the cover, the table of contents and advertisements; a Journalist, responsible for articles; and a Layout Designer, responsible for text styling and page layout, including pages and page templates. Each main use case corresponds to one use case in Section 8; `<<include>>` marks steps that always happen (for example, regenerating the table of contents), `<<extend>>` marks optional steps. In Stage 1 a single user takes on all three roles; they are kept separate here to show which group of requirements each role is responsible for.

<img alt="Use case diagram" src="diagrams/usecase_diagram.png" width="720" />

## 7. System Design

This section describes the structure of the system as a UML class diagram. The classes and their operations are derived from the use cases in Section 8: every step that a Journalist, Editor or Layout Designer performs in UC-1 to UC-8 is covered by a public operation of one of the classes below. At this stage only public operations are shown. Simple value types (`Date`, `File`, `Image`, `Position`, `Size`, `Margins`, `Rectangle`, `TextRange`, `FontWeight`) are treated as data types and are not drawn as separate classes.

### 7.1 <a id="7-1-class-diagram"></a>Class Diagram

<img alt="Class diagram" src="diagrams/class_diagram.png" width="100%" />

The main classes of the diagram:

| Class | Responsibility | Use Cases |
|---|---|---|
| Issue | The edition being prepared. Owns its cover, pages, articles, advertisements, page templates and table of contents. All placements go through `placeElement`, so the issue regenerates the table of contents itself; `addPage`/`removePage` renumber pages and update headers/footers automatically. | UC-1, UC-2, UC-3, UC-5, UC-6, UC-7, UC-8 |
| Cover | Title and cover image of the issue; rejects files that are not a supported image format. | UC-1 |
| Article | A page element with a title, author, text and images; validates that the title is not empty and applies text styles. | UC-2, UC-4 |
| StyledRange | A range of article text together with the text style applied to it; this is how an applied style is stored in the article. | UC-4 |
| TableOfContents, TocEntry | The list of article titles and page numbers, regenerated automatically; entries are read-only. | UC-3 |
| TextStyle | A named combination of font size and font weight; checks the allowed font size range. | UC-4 |
| Page | One page of the issue: columns, margins, page number, header/footer and the elements placed on it; refuses placements outside the printable area. | UC-5, UC-6, UC-8 |
| PageTemplate | A reusable set of layout choices (columns, margins, header/footer) that can be applied to a page. | UC-5 |
| PageElement | Abstract base class for everything that can be placed on a page (position, size). Its page number is derived from the page it is placed on. | UC-5 |
| Advertisement | A page element made of a text field, an image, or both; detects an empty advertisement. | UC-6 |
| ImageElement | A standalone image block placed on a page. | UC-5 |
| IssueStorage | Saves and opens issue files, autosaves the open issue to a recovery file and restores it after a crash. | UC-7 |
| PdfExporter | Renders the cover and all pages of the issue into a print-ready PDF file. | UC-8 |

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
| 1 | On launch, the system checks for a recovery file and, if one exists, offers to restore it. |
| 2 | Editor restores the recovered issue, opens a saved issue file or creates a new issue. |
| 3 | While the issue is open, the system autosaves it to the recovery file every 5 minutes. |
| 4 | Editor saves the issue to a file. |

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
