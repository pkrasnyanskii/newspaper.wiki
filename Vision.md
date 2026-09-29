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
   - 3.1 [Cover](#31-cover)
   - 3.2 [Articles](#32-articles)
   - 3.3 [Table of contents](#33-table-of-contents)
   - 3.4 [Styling](#34-styling)
   - 3.5 [Page layout](#35-page-layout)
   - 3.6 [Advertisements](#36-advertisements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [Technology Stack](#5-technology-stack)
6. [Use Case Diagram](#6-use-case-diagram)

---

## 1. Introduction

The goal of this project is to build software for creating multi-page periodical publications - newspapers, journals and similar old-school printed editions - as an alternative to the mix of general office tools and manual layout that small editorial teams rely on today.

Stage 1 is being developed by a team of three people and covers a single-user workflow: putting together an issue's cover, articles, table of contents, styling, page layout and advertisements, from a blank issue to a print-ready result. This document describes Stage 1 only.

Section 6 shows the same functionality grouped by the role that would normally use it: Editor, Journalist and Layout Designer. In Stage 1 a single user takes on all three roles; the split becomes relevant if the application is later extended to a multi-user workflow.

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

The functional requirements are grouped into six areas of functionality Stage 1 must cover. Each group lists its requirements, then describes the corresponding use case step by step: the responsible role, a precondition, a postcondition, and both a successful and an unsuccessful flow.

### 3.1 Cover

| ID | Requirement |
|---|---|
| FR-1 | The user can set up an issue's cover: title, issue number, issue date, and a cover image. |

**UC-1: Set up cover**<br>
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

### 3.2 Articles

| ID | Requirement |
|---|---|
| FR-2 | The user can create, edit and delete articles, each with a title, author, text and images. |

**UC-2: Manage articles**<br>
**Actor:** Journalist<br>
**Precondition:** An issue is open for editing.

| Step | Successful flow |
|---|---|
| 1 | Journalist opens the "New article" window. |
| 2 | Journalist enters a title, author name and body text. |
| 3 | Journalist optionally adds one or more images to the article. |
| 4 | Journalist saves the article. |
| 5 | System adds the article to the issue and regenerates the table of contents (see UC-3). |

**Postcondition:** The new article is part of the issue and appears in the table of contents.

| Step | Unsuccessful flow |
|---|---|
| 1 | Journalist opens the "New article" window. |
| 2 | Journalist leaves the title field empty and saves the article. |
| 3 | System detects the missing title and shows an error message. |
| 4 | Journalist stays in the editing window with the entered text preserved. |

**Postcondition:** No incomplete article is added to the issue.

### 3.3 Table of contents

| ID | Requirement |
|---|---|
| FR-3 | The system generates a table of contents from the issue's articles. |
| FR-4 | The table of contents updates automatically whenever articles are added, removed, edited or moved - no manual correction of page numbers. |

**UC-3: Manage table of contents**<br>
**Actor:** Editor<br>
**Precondition:** An issue contains at least one article.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the table of contents view. |
| 2 | System lists every article's title together with its current page number. |
| 3 | Editor adds, removes or moves an article (see UC-2). |
| 4 | System updates the table of contents automatically to match the new layout. |

**Postcondition:** The table of contents matches the current set and order of articles.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor opens the table of contents view. |
| 2 | Editor attempts to type a page number for an entry directly. |
| 3 | System rejects the manual edit, since page numbers are generated automatically. |
| 4 | Editor is informed that page numbers cannot be edited directly. |

**Postcondition:** The table of contents keeps its automatically generated values, unaffected by the attempted edit.

### 3.4 Styling

| ID | Requirement |
|---|---|
| FR-5 | The user can set text layout and styling for article text - font size and font weight. |
| FR-6 | The user can define a page template and reuse it across pages. |

**UC-4: Style article text**<br>
**Actor:** Layout Designer<br>
**Precondition:** An article exists in the issue and contains text.

| Step | Successful flow |
|---|---|
| 1 | Layout Designer selects a block of article text. |
| 2 | Layout Designer opens the text style panel. |
| 3 | Layout Designer sets a font size and font weight for the selection. |
| 4 | Layout Designer optionally saves the layout as a reusable page template (see UC-5). |
| 5 | System applies the style to the selected text. |

**Postcondition:** The selected text is displayed with the chosen font size and weight.

| Step | Unsuccessful flow |
|---|---|
| 1 | Layout Designer selects a block of article text. |
| 2 | Layout Designer enters a font size value outside the allowed range. |
| 3 | System rejects the value and shows the allowed range. |

**Postcondition:** The text keeps its previous style, no invalid value is applied.

### 3.5 Page layout

| ID | Requirement |
|---|---|
| FR-7 | The user can lay out article text in columns on a page. |
| FR-8 | The user can place images on a page. |
| FR-9 | Page numbers are generated automatically. |
| FR-10 | Each page shows a header/footer containing the issue number, publication date and similar auxiliary information. |
| FR-11 | The user can configure a page's margins. |

**UC-5: Manage page layout**<br>
**Actor:** Layout Designer<br>
**Precondition:** An issue contains at least one page.

| Step | Successful flow |
|---|---|
| 1 | Layout Designer opens the page layout view for a page. |
| 2 | Layout Designer sets the number of text columns. |
| 3 | Layout Designer places article and advertisement blocks on the page (see UC-2, UC-6). |
| 4 | Layout Designer sets the page's margins. |
| 5 | Layout Designer applies a saved page template, if one exists (see UC-4). |
| 6 | System updates the page number and header/footer automatically. |

**Postcondition:** The page shows the chosen columns, margins, placed elements and the correct page number.

| Step | Unsuccessful flow |
|---|---|
| 1 | Layout Designer opens the page layout view for a page. |
| 2 | Layout Designer tries to place a block outside the page's printable area. |
| 3 | System blocks the placement and shows the page's usable boundaries. |

**Postcondition:** The page layout remains unchanged, the block is not placed outside the boundaries.

### 3.6 Advertisements

| ID | Requirement |
|---|---|
| FR-12 | The user can add a text-field advertisement block to a page. |
| FR-13 | The user can add an image-based advertisement block to a page. |

**UC-6: Manage advertisements**<br>
**Actor:** Editor<br>
**Precondition:** An issue contains at least one page.

| Step | Successful flow |
|---|---|
| 1 | Editor opens the "New advertisement" window. |
| 2 | Editor chooses a text field, an image, or both for the advertisement. |
| 3 | Editor places the advertisement block on a page (see UC-5). |
| 4 | System saves the advertisement as part of the issue. |

**Postcondition:** The advertisement block appears on the chosen page.

| Step | Unsuccessful flow |
|---|---|
| 1 | Editor opens the "New advertisement" window. |
| 2 | Editor tries to save an advertisement with neither text nor an image set. |
| 3 | System detects the empty advertisement and shows an error message. |

**Postcondition:** No empty advertisement block is added to the issue.

## 4. Non-Functional Requirements

The requirements below do not describe a single feature but a quality the whole application must have.

| ID | Requirement |
|---|---|
| NFR-1 | A user should be able to assemble a basic issue (cover plus a few articles) without reading a manual first. |
| NFR-2 | A page template applied to two different pages must produce identical margins, columns and header/footer placement on both. |
| NFR-3 | Recalculating the table of contents after an edit must stay fast enough not to interrupt the user, even for an issue of 30 to 40 pages. |
| NFR-4 | Issue data must be saved regularly so that closing and reopening the application does not lose unsaved work for more than a short interval. |
| NFR-5 | An exported file must open correctly in at least one common PDF viewer and match the on-screen layout. |

## 5. Technology Stack

Stage 1 is a single-user desktop application built by three developers, which keeps the stack intentionally small.

**Main language:** Java (21 LTS)<br>
*Justification: matches the team's existing Java/Kotlin background and was confirmed with the course supervisor as an accepted language for this project.*

**Build tool:** Maven<br>
*Justification: standard dependency and build management for a Java project, keeps the build reproducible across three developers' machines.*

**UI toolkit:** JavaFX<br>
*Justification: Stage 1 is a single-user desktop application, and JavaFX gives enough layout control (panes, canvas) to implement column and page layout without a browser.*

**Print export:** Apache PDFBox<br>
*Justification: a lightweight, well-documented Java library for producing a print-ready PDF that matches the on-screen page layout.*

**Data storage:** Local files (JSON, via Jackson)<br>
*Justification: Stage 1 has a single user and no server, so a full database is unnecessary; saving issue content as structured local files is enough to keep data between sessions and is simple for three developers to run locally.*

**Testing:** JUnit 5<br>
*Justification: standard Java testing framework, used to check layout and table-of-contents logic (e.g. that page numbers stay correct after an edit).*

## 6. Use Case Diagram

The diagram below is a UML use case diagram built from the functional requirement groups in Section 3. It shows three role-based actors: an Editor, responsible for the cover, the table of contents and advertisements; a Journalist, responsible for articles; and a Layout Designer, responsible for text styling and page layout. Each use case corresponds to one of the six requirement groups above. In Stage 1 a single user takes on all three roles; they are kept separate here to show which group of requirements each role is responsible for.

<img width="1416" height="1710" alt="usecase_diagram" src="https://github.com/user-attachments/assets/cae04860-df89-47f8-b772-00681dc50c74" />
