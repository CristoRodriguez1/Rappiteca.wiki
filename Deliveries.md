<details>
<summary>Delivery 1</summary>

# 1. Introduction

## 1.1 Product perspective
Rappiteca is a standalone, self-contained web application. It is not a component of a larger system and does not depend on or integrate with any pre-existing institutional platform. Users and administrators interact with Rappiteca directly through their own accounts created within the system.

The software operates under the following constraints:

a) System interfaces: Rappiteca does not interface with external systems. All functionality is self-contained within the application.

b) User interfaces: Rappiteca is accessed through a responsive web interface, usable from desktop and mobile browsers. Two main interface views exist: a user-facing interface and an administrator dashboard.

c) Hardware interfaces: No specialized hardware is required. All operations are performed manually through the web interface; no barcode or QR code scanners are used.

d) Software interfaces: Rappiteca relies on a relational database management system to store and manage catalog, user, loan, and fine data. It uses Python with the Django framework for the application logic.

e) Communications interfaces: The system communicates over standard HTTP/HTTPS protocols. Notifications (due date reminders, overdue alerts, availability, and fine notifications) are delivered through in-app notifications and email (SMTP).

f) Memory: Not applicable / no specific memory constraints beyond standard web hosting requirements.

g) Operations: The system is expected to be available for continuous, unattended operation (24/7), with scheduled/automated processes (e.g., overdue checks, notification triggers) running periodically in the background.

h) Site adaptation requirements: No special site adaptation is required, as the system is accessed entirely through a web browser.

## 1.2 Product functions

Rappiteca provides the following main functions:

* User account management: Allows users and administrators to register, log in, and manage their profile information.
* Book catalog management: Allows users to search and browse the book catalog by title, author, category, or ID, and view real-time availability status and book details. Allows administrators to add, edit, and remove books from the inventory.
* Loan management: Allows users to request loans, renew active loans, reserve unavailable books, cancel reservations, and view their active loans and loan history.
* Notification management: Automatically notifies users about due dates, overdue loans, book availability (for reservations), and applicable fines, through in-app notifications.
* Fine management: Automatically calculates and applies fines for overdue loans, and allows administrators to track payment status.
* Loan traceability and reporting: Allows administrators to trace who currently holds each book, monitor due dates and overdue items, manage registered users, and generate reports.

## 1.3 User characteristics

Rappiteca is intended for two main types of users:

Library users: Users are expected to have basic computer literacy and familiarity with web applications, such as browsing websites and filling out online forms. No specialized technical knowledge is required. Users may have varying levels of experience with digital library systems, ranging from frequent users to first-time users, so the interface must be intuitive and easy to navigate without prior training.
Administrators: Administrators are expected to have basic to intermediate computer literacy and some familiarity with library management processes (cataloging, loan policies, fine calculation). While they do not require technical/programming expertise, they are expected to be trained on how to use the system's administrative dashboard, given the greater responsibility and impact of their actions (e.g., inventory changes, fine management).

Both user types are assumed to have reliable access to a computer or mobile device with an internet connection and a modern web browser.

## 1.4 Limitations

a) Regulatory policies: Not applicable. Rappiteca is an academic project and is not subject to specific regulatory or industry compliance policies.

b) Hardware limitations: Not applicable, since no specialized hardware is used. The system only requires standard hosting infrastructure and devices with a modern web browser.

c) Interfaces to other applications: Not applicable, since Rappiteca is a standalone system with no integration with external applications or platforms.

d) Parallel operation: The system must support multiple users (regular users and administrators) accessing and performing operations concurrently (e.g., simultaneous searches, loan requests, and inventory updates) without data inconsistency.

e) Audit functions: The system shall keep a record of administrator actions (e.g., inventory changes, fine management) through an admin activity log, to support traceability of critical operations.

f) Control functions: Access to administrative functions (inventory control, fine management, user management, reports) shall be restricted to users with the administrator role.

g) Signal handshake protocols: Not applicable, as the system does not use low-level communication protocols; all communication is handled over standard HTTP/HTTPS.

h) Quality requirements: The system shall be reliable and available, ensuring accurate, real-time tracking of book availability and loan status to prevent conflicts (e.g., two users borrowing the same copy simultaneously).

i) Criticality of the application: Rappiteca is not a safety-critical or life-critical application. However, it is important for the continuity of the library's daily loan operations, so extended downtime would negatively affect users and administrators.

j) Safety and security considerations: The system shall protect user account information (e.g., passwords) and restrict access to sensitive administrative functions through role-based authentication.

k) Physical/mental considerations: Not applicable beyond standard usability and accessibility good practices.

# 2. Specific requirements

Requirements are written using EARS syntax (Easy Approach to Requirements Syntax): each statement follows a fixed pattern (`THE system SHALL...`, `IF... THEN THE system SHALL...`, `WHILE... THE system SHALL...`, `AFTER... THE system SHALL...`) so that every requirement is unambiguous, singular, and verifiable, per the characteristics defined for this specification.

Priority follows MoSCoW: **Must**, **Should**, **Could**, **Won't**.

---

## 2.1. Functions

| ID | Requirement (exact wording) | Priority |
|---|---|---|
| FR-01 | IF a new user provides valid registration information THEN THE Rappiteca system SHALL create a new user account within 3 seconds.| Must |
| FR-02 | THE system SHALL allow a user to log in using institutional email and password. | Must |
| FR-03 | IF a user enters incorrect credentials during login THEN THE system SHALL display an authentication error message. | Must |
| FR-04 | THE system SHALL allow an administrator to log in using administrator credentials. | Must |
| FR-05 | THE system SHALL allow a user to log out. | Must |
| FR-06 | THE system SHALL allow a user to recover access to their account through a password recovery process. | Should |
| FR-07 | THE system SHALL allow a user to view their registered personal information. | Should |
| FR-08 | THE system SHALL allow an administrator to register a new book in the inventory, including title, author, category, and ISBN. | Must |
| FR-09 | THE system SHALL allow an administrator to remove a book from the inventory. | Must |
| FR-10 | THE system SHALL allow an administrator to edit the information of an existing book. | Must |
| FR-11 | THE system SHALL allow an administrator to import a book catalog from an external file. | Won't |
| FR-12 | THE system SHALL allow a user to search for books by title, author, category, or ISBN. | Must |
| FR-13 | THE system SHALL display each book's availability status (available, borrowed, or reserved) in real time. | Must |
| FR-14 | THE system SHALL display a book's description, location, and number of available copies. | Must |
| FR-15 | THE system SHALL provide the user with the ability to filter and sort search results. | Should |
| FR-16 | THE system COULD display a book's cover image. | Could |
| FR-17 | WHILE a book is available THE system SHALL allow a user to request a loan for that book. | Must |
| FR-18 | THE system SHALL allow a user to register the return of a book without administrator involvement. | Must |
| FR-19 | WHILE a loan is active THE system SHALL allow a user to renew that loan. | Must |
| FR-20 | THE system SHALL display a user's active loans and corresponding due dates. | Must |
| FR-21 | THE system SHALL allow an administrator to identify which user currently holds a given book. | Must |
| FR-22 | WHILE a book is unavailable THE system SHALL allow a user to reserve that book. | Should |
| FR-23 | WHILE a reservation is active THE system SHALL allow a user to cancel that reservation. | Should |
| FR-24 | THE system SHALL display a user's loan history. | Should |
| FR-25 | THE system COULD allow multiple users to register on a waitlist for a reserved book. | Could |
| FR-26 | THE system SHALL notify a user before a loan's due date. | Must |
| FR-27 | IF a loan becomes overdue THEN THE system SHALL notify the corresponding user. | Should |
| FR-28 | AFTER a reserved book becomes available THE system SHALL notify the corresponding user. | Should |
| FR-29 | AFTER a fine is applied to a user's account THE system SHALL notify that user. | Should |
| FR-30 | IF a loan is overdue THEN THE system SHALL calculate a fine for that loan. | Should |
| FR-31 | AFTER a fine is calculated THE system SHALL apply the fine to the corresponding user's account. | Should |
| FR-32 | THE system SHALL display the payment status of a user's fines. | Should |
| FR-33 | THE system SHALL allow an administrator to register the payment of a fine. | Should |
| FR-34 | THE system SHALL allow an administrator to view a user's profile. | Should |
| FR-35 | THE system SHALL allow an administrator to edit a user's profile. | Should |
| FR-36 | AFTER an administrator performs an action THE system COULD log that action, recording the administrator, the action, and a timestamp. | Could |
| FR-37 | THE system SHALL generate a report of the most borrowed books over a selectable date range. | Should |
| FR-38 | THE system SHALL generate a report of the overdue loan rate over a selectable date range. | Should |
| FR-39 | THE system COULD generate a report of the most active users over a selectable date range. | Could |
| FR-40 | THE system SHALL allow an administrator to register the return of a book on behalf of a user. | Should |

## 2.2. Usability requirements

| ID | Requirement |
|---|---|
| US-01 | THE web application SHALL maintain a consistent visual structure across all pages, using the same style and color palette. |
| US-02 | THE web application SHALL load within 3 seconds on a stable internet connection. |
| US-03 | THE web application SHALL display feedback confirming that an action (e.g., loan request, return, reservation) completed successfully. |
| US-04 | THE web application SHALL display a clear and specific error message when an action cannot be completed. |
| US-05 | THE web application SHALL complete a book loan or return request within 3 seconds under normal load conditions. |
| US-06 | THE web application SHALL allow a first-time user to complete a book search without external assistance or a help guide. |
| US-07 | THE web application SHALL allow a returning user to complete a loan renewal in no more than 3 steps (clicks/taps) from the active loans view. |
| US-08 | THE web application SHALL achieve a minimum average user satisfaction score of 4 out of 5 in post-release usability surveys. |

---
## 2.3 Logical Database Requirements

Stack: Django (Python) with MongoDB. The following requirements are derived from the entities implied by the Functional Requirements in Section 2.1 (User, Book, Loan, Reservation, Fine, AuditLog)

| ID | Requirement |
|---|---|
| LDR-01 | A `User` document shall store name, institutional email, password hash, and role (`user` or `admin`). |
| LDR-02 | A `Book` document shall store title, author, category, ISBN, description, location, total copies, and available copies. |
| LDR-03 | A `Loan` document shall reference exactly one `User` (via `user_id`) and one `Book` (via `book_id`). |
| LDR-04 | `Book.isbn` shall be unique and indexed. |
| LDR-05 | A user may hold at most one active `Loan` per book (unique constraint on the combination of `user_id`, `book_id`, and `status = active`). |
| LDR-06 | `Book.copies_available` shall be indexed, since availability status is queried on every search and every book detail view. |
| LDR-07 | Only administrators shall have write access to the `Book` collection; regular users shall have read-only access. |
| LDR-08 | Only the owning user or an administrator shall have read access to a given user's `Loan` and `Fine` documents. |
| LDR-09 | `Loan` documents shall be retained indefinitely to preserve loan history, as required by FR-24. |
| LDR-10 | `AuditLog` documents shall be retained for a minimum of 90 days, consistent with FR-36. |

# 3. Video
https://youtu.be/NQEa0skPDaM

## Video Transcript — Rappiteca (Deliverable 1)

**Duration:** ~6 minutes

---

### Cristobal Rodríguez Rojas — Introduction

Hi, we're the team behind Rappiteca, a project developed for Proyecto Integrador 1 at Universidad EAFIT.

Let's start with the problem. Educational institutions — students, faculty, and library staff — still rely on slow, error-prone, manual processes to manage their libraries. Checking if a book is available often means walking to the library in person. Requesting a loan, renewing it, or finding out when a reserved book becomes available usually involves paper forms or waiting in line. And on the administration side, staff have to track inventory, due dates, and fines manually, which leads to delays and human error.

We saw an opportunity here: what if students and library staff could manage the entire loan process — from checking availability to returning a book — in real time, from any device?

---

### Emanuell Torres López — Team Introduction

Let me introduce the team behind Rappiteca.

I'm Emanuell Torres López — I've worked on organizing our requirements and setting up our project documentation.
Cristobal Rodríguez, who you just heard from, has led the definition of the project's backlog and repository structure.
Juan Camilo Ríos Rodríguez has worked on defining our functional requirements and coordinating the team's workload.
And Carlos Ochoa has supported the task of requirements prioritization and development of code.

Together, we're a team of four Systems Engineering students building a real solution to a problem we've all experienced as students ourselves.

---

### Juan Camilo Ríos Rodríguez — Proposed Solution

So, what exactly is Rappiteca?

Rappiteca is a web application that lets library users check book availability in real time, request loans, renew them, and reserve titles that are currently unavailable — all without depending on in-person, paper-based procedures. Users also get automatic notifications for due dates and when a reserved book becomes available.

For administrators, Rappiteca centralizes inventory control, loan and return tracking, and automatically generates reports on overdue items and catalog usage.

Our value proposition is simple: we eliminate manual and paper-based processes to reduce operating costs, we increase user satisfaction through a self-service, agile experience, and we remove the friction that currently limits how many loans and reservations a library can actually process — all while building a solution that's scalable enough to be implemented across multiple institutions.

---

### Carlos Ochoa Cifuentes — Top 10 Functional Requirements

To make this vision real, we defined and prioritized our functional requirements using the MoSCoW method. Here are our top 10 "Must-have" requirements for Rappiteca:

1. User registration
2. User login
3. Search books by title, author, category, or ID
4. Real-time availability status — available, borrowed, or reserved
5. Book detail view, including description, location, and copies available
6. Requesting a loan directly through the platform
7. Viewing active loans and their due dates
8. Renewing a current loan
9. Self-service book returns
10. Admin visibility into who currently has each book checked out

These ten requirements form the core loop of Rappiteca: search, borrow, track, and return — with full visibility for both users and staff.

Thanks for watching — this is Rappiteca.
</details>
