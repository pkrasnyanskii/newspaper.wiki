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

---

## 1. Introduction

The goal of this project is to build software for creating multi-page periodical publications - newspapers, journals and similar old-school printed editions - as an alternative to the mix of general office tools and manual layout that small editorial teams rely on today.

Stage 1 is being developed by a team of three people and covers a single-user workflow: putting together an issue's cover, articles, table of contents, styling, page layout and advertisements, from a blank issue to a print-ready result. This document describes Stage 1 only.

Section 6 shows this functionality as a use case diagram, grouped by role: Editor, Journalist and Layout Designer. Section 7 describes the system design as a class diagram, and Section 8 describes each use case in detail. In Stage 1 a single user takes on all three roles; the split becomes relevant if the application is later extended to a multi-user workflow.

## 2. Glossary

- **Issue** - one published edition of the periodical, identified by an issue number and a date.
- **Cover** - the first page of an issue: title, issue number, date and a cover image.
- **Article** - a piece of editorial content: a title, an author, body text and, optionally, images.
- **Advertisement** - a block placed on a page, made of a text field, an image, or both.
- **Page** - one printed sheet of an issue, with its own number, margins and a set of elements placed on it.
- **Page element** - anything that can be placed on a page, an article or an advertisement are both page elements.
- **Page template** - a saved set of layout choices (columns, margins, header/footer content) that can be reused on other pages.
- **Text style** - a named combination of font size and font weight applied to a block of article text.
- **Table of contents** - a list of article titles and their page numbers, generated from the current layout of the issue.

## 3. Functional Requirements

The table below lists every functional requirement, the area of functionality it belongs to, and the use case in Section 8 that describes it step by step.

| ID | Type | Requirement | Use Case |
|---|---|---|---|
| FR-1 | Cover | The user can set up an issue's cover: title, issue number, issue date, and a cover image. | [UC-1](#uc-1) |
| FR-2 | Articles | The user can create, edit and delete articles, each with a title, author, text and images. | [UC-2](#uc-2) |
| FR-3 | Table of contents | The system generates a table of contents from the issue's articles. | [UC-3](#uc-3) |
| FR-4 | Table of contents | The table of contents updates automatically whenever articles are added, removed, edited or moved - no manual correction of page numbers. | [UC-3](#uc-3) |
| FR-5 | Styling | The user can set text layout and styling for article text - font size and font weight. | [UC-4](#uc-4) |
| FR-6 | Styling | The user can define a page template and reuse it across pages. | [UC-4](#uc-4) |
| FR-7 | Page layout | The user can lay out article text in columns on a page. | [UC-5](#uc-5) |
| FR-8 | Page layout | The user can place images on a page. | [UC-5](#uc-5) |
| FR-9 | Page layout | Page numbers are generated automatically. | [UC-5](#uc-5) |
| FR-10 | Page layout | Each page shows a header/footer containing the issue number, publication date and similar auxiliary information. | [UC-5](#uc-5) |
| FR-11 | Page layout | The user can configure a page's margins. | [UC-5](#uc-5) |
| FR-12 | Advertisements | The user can add a text-field advertisement block to a page. | [UC-6](#uc-6) |
| FR-13 | Advertisements | The user can add an image-based advertisement block to a page. | [UC-6](#uc-6) |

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

To be completed...

## 6. Use Case Diagram

The diagram below is a UML use case diagram built from the functional requirement groups in Section 3. It shows three role-based actors: an Editor, responsible for the cover, the table of contents and advertisements; a Journalist, responsible for articles; and a Layout Designer, responsible for text styling and page layout. Each use case corresponds to one of the six requirement groups above. In Stage 1 a single user takes on all three roles; they are kept separate here to show which group of requirements each role is responsible for.

<img alt="Use case diagram" src="diagrams/usecase_diagram.png" width="720" />

## 7. System Design

This section describes the structure of the system as a UML class diagram. The classes and their operations are derived from the use cases in Section 8: every step that a Journalist, Editor or Layout Designer performs in UC-1 to UC-6 is covered by a public operation of one of the classes below. At this stage only public operations are shown. Simple value types (`Date`, `File`, `Image`, `Position`, `Size`, `Margins`, `Rectangle`, `TextRange`, `FontWeight`) are treated as data types and are not drawn as separate classes.

### 7.1 <a id="7-1-class-diagram"></a>Class Diagram

<img alt="Class diagram" src="diagrams/class_diagram.png" width="100%" />

The main classes of the diagram:

| Class | Responsibility | Use Cases |
|---|---|---|
| Issue | The edition being prepared. Owns its cover, pages, articles, advertisements, page templates and table of contents; renumbers pages and triggers regeneration of the table of contents. | UC-1, UC-2, UC-3, UC-5, UC-6 |
| Cover | Title and cover image of the issue; rejects files that are not a supported image format. | UC-1 |
| Article | A page element with a title, author, text and images; validates that the title is not empty and applies text styles. | UC-2, UC-4 |
| TableOfContents, TocEntry | The list of article titles and page numbers, regenerated automatically; entries are read-only. | UC-3 |
| TextStyle | A named combination of font size and font weight; checks the allowed font size range. | UC-4 |
| Page | One page of the issue: columns, margins, page number, header/footer and the elements placed on it; refuses placements outside the printable area. | UC-5 |
| PageTemplate | A reusable set of layout choices that can be applied to a page. | UC-4, UC-5 |
| PageElement | Abstract base class for everything that can be placed on a page (position, size). | UC-5 |
| Advertisement | A page element made of a text field, an image, or both; detects an empty advertisement. | UC-6 |

## 8. Use Cases

This section describes each use case in detail: the actor responsible, a precondition, a postcondition, and both a successful and an unsuccessful flow. Each use case corresponds to one of the functional requirement groups in Section 3. Each use case is followed by a UML sequence diagram that shows how the objects of the classes from Section 7 interact to carry out the use case. The messages are the public operations from the class diagram; `alt` fragments show the unsuccessful flow, `opt` fragments optional steps and `loop` fragments repeated steps.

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

**Postcondition:** The new article is part of the issue and appears in the table of contents.

| Step | Unsuccessful flow |
|---|---|
| 1 | Journalist opens the "New article" window. |
| 2 | Journalist leaves the title field empty and saves the article. |
| 3 | System detects the missing title and shows an error message. |
| 4 | Journalist stays in the editing window with the entered text preserved. |

**Postcondition:** No incomplete article is added to the issue.

*Editing an existing article follows the same steps, with the window pre-filled with the article's current data. Deleting an article removes it from the article list; both actions also regenerate the table of contents (see [UC-3](#uc-3)).*

**Sequence diagram - UC-2: Manage articles**

<img alt="Sequence diagram UC-2: Manage articles" src="diagrams/sequence_uc2.png" />

### 8.3 <a id="uc-3"></a>UC-3: Manage table of contents

**Actor:** Editor<br>
**Precondition:** An issue contains at least one article.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the table of contents view. |
| 2 | System lists every article's title together with its current page number. |
| 3 | Editor adds, removes or moves an article (see [UC-2](#uc-2)). |
| 4 | System updates the table of contents automatically to match the new layout. |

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

### 8.4 <a id="uc-4"></a>UC-4: Style article text

**Actor:** Layout Designer<br>
**Precondition:** An article exists in the issue and contains text.

| Step | Successful flow |
|---|---|
| 1 | Layout Designer selects a block of article text. |
| 2 | Layout Designer opens the text style panel. |
| 3 | Layout Designer sets a font size and font weight for the selection. |
| 4 | Layout Designer optionally saves the layout as a reusable page template (see [UC-5](#uc-5)). |
| 5 | System applies the style to the selected text. |

**Postcondition:** The selected text is displayed with the chosen font size and weight.

| Step | Unsuccessful flow |
|---|---|
| 1 | Layout Designer selects a block of article text. |
| 2 | Layout Designer enters a font size value outside the allowed range. |
| 3 | System rejects the value and shows the allowed range. |

**Postcondition:** The text keeps its previous style, no invalid value is applied.

**Sequence diagram - UC-4: Style article text**

<img alt="Sequence diagram UC-4: Style article text" src="diagrams/sequence_uc4.png" />

### 8.5 <a id="uc-5"></a>UC-5: Manage page layout

**Actor:** Layout Designer<br>
**Precondition:** An issue contains at least one page.

| Step | Successful flow |
|---|---|
| 1 | Layout Designer opens the page layout view for a page. |
| 2 | Layout Designer sets the number of text columns. |
| 3 | Layout Designer places article blocks, advertisement blocks and standalone images on the page (see [UC-2](#uc-2), [UC-6](#uc-6)). |
| 4 | Layout Designer sets the page's margins. |
| 5 | Layout Designer applies a saved page template, if one exists (see [UC-4](#uc-4)). |
| 6 | System updates the page number and header/footer automatically. |

**Postcondition:** The page shows the chosen columns, margins, placed elements and the correct page number.

| Step | Unsuccessful flow |
|---|---|
| 1 | Layout Designer opens the page layout view for a page. |
| 2 | Layout Designer tries to place a block outside the page's printable area. |
| 3 | System blocks the placement and shows the page's usable boundaries. |

**Postcondition:** The page layout remains unchanged, the block is not placed outside the boundaries.

**Sequence diagram - UC-5: Manage page layout**

<img alt="Sequence diagram UC-5: Manage page layout" src="diagrams/sequence_uc5.png" />

### 8.6 <a id="uc-6"></a>UC-6: Manage advertisements

**Actor:** Editor<br>
**Precondition:** An issue contains at least one page.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the "New advertisement" window. |
| 2 | Editor chooses a text field, an image, or both for the advertisement. |
| 3 | Editor places the advertisement block on a page (see [UC-5](#uc-5)). |
| 4 | System saves the advertisement as part of the issue. |

**Postcondition:** The advertisement block appears on the chosen page.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor opens the "New advertisement" window. |
| 2 | Editor tries to save an advertisement with neither text nor an image set. |
| 3 | System detects the empty advertisement and shows an error message. |

**Postcondition:** No empty advertisement block is added to the issue.

**Sequence diagram - UC-6: Manage advertisements**

<img alt="Sequence diagram UC-6: Manage advertisements" src="diagrams/sequence_uc6.png" />
