# Vision Document

**Periodical Publishing Software** - Stage 1

Bukhanov Bogdan Pavlovich, group 24215<br>
Kiryushin Ivan Sergeevich, group 24215<br>
Krasnyanski Petr Mikhailovich, group 24214

NSU FIT

---

## Contents

1. [Introduction](#1-introduction)
2. [Glossary](#2-glossary)
3. [Requirements](#3-requirements)
   - 3.1 [Cover](#31-cover)
   - 3.2 [Articles](#32-articles)
   - 3.3 [Table of contents](#33-table-of-contents)
   - 3.4 [Styling](#34-styling)
   - 3.5 [Page layout](#35-page-layout)
   - 3.6 [Advertisements](#36-advertisements)
4. [Technology Stack](#4-technology-stack)
5. [UML Diagram](#5-uml-diagram)

---

## 1. Introduction

The goal of this project is to build software for creating multi-page periodical publications - newspapers, journals and similar old-school printed editions - as an alternative to the mix of general office tools and manual layout that small editorial teams rely on today.

Stage 1 is being developed by a team of three people and covers a single-user workflow: putting together an issue's cover, articles, table of contents, styling, page layout and advertisements, from a blank issue to a print-ready result. This document describes Stage 1 only.

## 2. Glossary

- **Issue** – one published edition of the periodical, identified by an issue number and a date.
- **Cover** – the first page of an issue: title, issue number, date and a cover image.
- **Article** – a piece of editorial content: a title, an author, body text and, optionally, images.
- **Advertisement** – a block placed on a page, made of a text field, an image, or both.
- **Page** – one printed sheet of an issue, with its own number, margins and a set of elements placed on it.
- **Page element** – anything that can be placed on a page, an article or an advertisement are both page elements.
- **Page template** – a saved set of layout choices (columns, margins, header/footer content) that can be reused on other pages.
- **Text style** – a named combination of font size and font weight applied to a block of article text.
- **Table of contents** – a list of article titles and their page numbers, generated from the current layout of the issue.

## 3. Requirements

The requirements below are grouped the same way the project brief groups them, one group per area of functionality Stage 1 must cover.

### 3.1 Cover

| ID | Requirement |
|---|---|
| FR-1 | The user can set up an issue's cover: title, issue number, issue date, and a cover image. |

### 3.2 Articles

| ID | Requirement |
|---|---|
| FR-2 | The user can create, edit and delete articles, each with a title, author, text and images. |

### 3.3 Table of contents

| ID | Requirement |
|---|---|
| FR-3 | The system generates a table of contents from the issue's articles. |
| FR-4 | The table of contents updates automatically whenever articles are added, removed, edited or moved - no manual correction of page numbers. |

### 3.4 Styling

| ID | Requirement |
|---|---|
| FR-5 | The user can set text layout and styling for article text - font size and font weight. |
| FR-6 | The user can define a page template and reuse it across pages. |

### 3.5 Page layout

| ID | Requirement |
|---|---|
| FR-7 | The user can lay out article text in columns on a page. |
| FR-8 | The user can place images on a page. |
| FR-9 | Page numbers are generated automatically. |
| FR-10 | Each page shows a header/footer containing the issue number, publication date and similar auxiliary information. |
| FR-11 | The user can configure a page's margins. |

### 3.6 Advertisements

| ID | Requirement |
|---|---|
| FR-12 | The user can add a text-field advertisement block to a page. |
| FR-13 | The user can add an image-based advertisement block to a page. |

## 4. Technology Stack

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

## 5. UML Diagram

The diagram below is a UML class diagram of the main entities described above. An issue is composed of a cover, one or more pages and a table of contents (filled diamonds). A page is composed of page elements; articles and advertisements both extend the abstract `PageElement` class (hollow triangles), since a page places them the same way regardless of which one they are. A page uses one page template, and a template can be reused by several pages. The table of contents depends on articles to build its list of entries (dashed arrow).

<img width="550" height="620" alt="class_diagram" src="https://github.com/user-attachments/assets/767bb6e8-9d61-42aa-8c9d-88234fbb3b94" />
