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

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | IF a new user provides valid registration information THEN THE Rappiteca system SHALL create a new user account within 3 seconds. | Must |
| FR-02 | IF a user enters valid credentials (email/username and password) THEN THE Rappiteca system SHALL grant access to the user's account within 3 seconds. | Must |
| FR-03 | IF an administrator enters valid credentials THEN THE Rappiteca system SHALL grant access to the admin dashboard within 3 seconds. | Must |
| FR-04 | IF an administrator submits valid book information THEN THE Rappiteca system SHALL add the new book to the inventory within 3 seconds. | Must |
| FR-05 | IF an administrator selects a book to delete THEN THE Rappiteca system SHALL remove the book from the inventory within 3 seconds. | Must |
| FR-06 | IF an administrator modifies a book's information THEN THE Rappiteca system SHALL update the book's record within 3 seconds. | Must |
| FR-07 | IF a user enters a search term (title, author, category, or ID) THEN THE Rappiteca system SHALL display matching book results within 3 seconds. | Must |
| FR-08 | IF a user selects an available book and requests a loan THEN THE Rappiteca system SHALL register the loan and update the book's availability status within 3 seconds. | Must |
| FR-09 | IF a user views the catalog or a book's details THEN THE Rappiteca system SHALL display the book's real-time availability status (available, borrowed, or reserved) within 3 seconds. | Must |
| FR-10 | IF a user selects a book from the catalog THEN THE Rappiteca system SHALL display the book's details (description, location, and copies available) within 3 seconds. | Must |
| FR-11 | IF a user selects an active loan and confirms the return THEN THE Rappiteca system SHALL register the return and update the book's availability status within 3 seconds. | Must |
| FR-12 | IF a user selects an active loan and requests a renewal THEN THE Rappiteca system SHALL extend the loan's due date within 3 seconds. | Must |
| FR-13 | IF a user accesses their loan section THEN THE Rappiteca system SHALL display the list of active loans along with their due dates within 3 seconds. | Must |
| FR-14 | IF a loan's due date is approaching THEN THE Rappiteca system SHALL send the user a reminder notification via email and/or in-app notification. | Must |
| FR-15 | IF a user selects the logout option THEN THE Rappiteca system SHALL end the user's session within 3 seconds. | Must |
| FR-16 | IF an administrator selects a book THEN THE Rappiteca system SHALL display the current borrower's information within 3 seconds. | Must |
| FR-17 | IF a user selects a book with no available copies THEN THE Rappiteca system SHOULD allow the user to place a reservation within 3 seconds. | Should |
| FR-18 | IF a user selects an active reservation and confirms cancellation THEN THE Rappiteca system SHOULD remove the reservation within 3 seconds. | Should |
| FR-19 | IF a loan's due date has passed THEN THE Rappiteca system SHOULD send the user an overdue alert via email and/or in-app notification. | Should |
| FR-20 | IF a reserved book becomes available THEN THE Rappiteca system SHOULD notify the user within 3 seconds of the status change. | Should |
| FR-21 | IF a user accesses their profile section THEN THE Rappiteca system SHOULD display the user's personal information within 3 seconds. | Should |
| FR-22 | IF a user accesses their loan history section THEN THE Rappiteca system SHOULD display the user's complete loan history within 3 seconds. | Should |
| FR-23 | IF a loan becomes overdue THEN THE Rappiteca system SHOULD automatically calculate the corresponding fine based on the number of overdue days. | Should |
| FR-24 | IF a fine has been calculated for a user THEN THE Rappiteca system SHOULD apply the fine to the user's account within 3 seconds. | Should |
| FR-25 | IF a user or administrator accesses the fines section THEN THE Rappiteca system SHOULD display the payment status of each fine within 3 seconds. | Should |
| FR-26 | IF a fine is applied to a user's account THEN THE Rappiteca system SHOULD notify the user via email and/or in-app notification. | Should |
| FR-27 | IF a user performs a catalog search THEN THE Rappiteca system SHOULD allow the user to filter and sort the results within 3 seconds. | Should |
| FR-28 | IF an administrator selects a registered user THEN THE Rappiteca system SHOULD display the user's profile information within 3 seconds. | Should |
| FR-29 | IF a user views a book's details THEN THE Rappiteca system CAN display the book's cover image, when available, within 3 seconds.  | Should |
| FR-30 | IF an administrator performs an action on the system (e.g., inventory change, fine management) THEN THE Rappiteca system CAN record the action in the audit log within 3 seconds. | Should |
| FR-31 | IF an administrator requests the most-borrowed-books report THEN THE Rappiteca system SHOULD generate and display the report within 5 seconds. | Should |
| FR-32 | IF an administrator requests the overdue rates report THEN THE Rappiteca system SHOULD generate and display the report within 5 seconds. | Should |
| FR-33 | IF an administrator requests the most-active-users report THEN THE Rappiteca system CAN generate and display the report within 5 seconds. | Could |
| FR-34 | IF an administrator modifies a user's profile information THEN THE Rappiteca system SHOULD update the user's record within 3 seconds.| Could |
| FR-35 | IF a user requests a password reset THEN THE Rappiteca system SHOULD send a password recovery link to the user's registered email within 3 seconds. | Could |
| FR-36 | IF multiple users reserve the same unavailable book THEN THE Rappiteca system CAN manage a waitlist and notify users in order of reservation. | Could |
| FR-37 | IF an administrator uploads a CSV/Excel file with book records THEN THE Rappiteca system WONT import and add the valid records to the catalog within 30 seconds. | Won't |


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

<details>

<summary>Delivery 2</summary>

# Deliverable 2: Architecture & Data

## 1. Architecture & Data

### 1.1. Deployment Diagram

<img width="1392" height="355" alt="WhatsApp Image 2026-09-01 at 9 40 42 PM" src="https://github.com/user-attachments/assets/e3f40f60-f5f6-442d-95f4-47f263950de8" />

### 1.2. Component Diagram

[Component Diagram Link](https://drive.google.com/file/d/15HtDGjzuCQ1xBI4_9xPF5Eo00sz3VBzc/view?usp=sharing)

#### Modules Description:
* accounts — Manages user and administrator registration, login, and profiles.
* catalog — Manages the book inventory: adding, editing, deleting, and searching titles.
* loans — Manages the loan lifecycle: requesting, returning, renewing, and tracking loans.
* reservations — Manages reservations for unavailable books and their waitlist.
* fines — Calculates and manages fines for overdue loans.
* reports — Generates administrative reports and system usage statistics.

<img width="1700" height="1100" alt="ComponentsDiagram drawio" src="https://github.com/user-attachments/assets/334a0673-14f6-4b2c-b6de-8e4f06544ba6" />

### 1.3. Data Model
<img width="315" height="386" alt="DataModel" src="https://github.com/user-attachments/assets/49b973e4-4ff1-489e-b7ec-97255200f0e3" />


## 2. Mockups

<img width="959" height="448" alt="mocup1 " src="https://github.com/user-attachments/assets/76ba2c7b-6ea5-4fa6-ab38-5c3340a0d3f8" />
<img width="364" height="373" alt="mocup 2" src="https://github.com/user-attachments/assets/a293e6d7-d5a7-44c4-92f8-101f9a93789a" />
<img width="235" height="353" alt="mocup 3" src="https://github.com/user-attachments/assets/83ef6195-478e-4021-94bf-a582edee93a7" />



## 3. Repository
[Repository](https://github.com/CristoRodriguez1/Rappiteca)

## 4. Video

https://youtu.be/vJh9DA-IDg4

## 5. Project management

### 5.1. Weekly Meetings
[Weeklies](Weeklies)

### 5.2. Sprint Retrospective

### 5.3. Class Assignments
[Activities](Activities)

### 5.4. Requirements
[Backlog](https://github.com/users/CristoRodriguez1/projects/1)

</details>

<details>
<summary>Delivery 3</summary>

# Deliverable 3

## 1. Architecture & Data

### 1.1. Deployment Diagram

<img width="600" alt="Despligue" src="https://github.com/user-attachments/assets/d0435ac1-d73a-44d9-9aa4-518ed95c3553" />

### 1.2. Component Diagram

#### Modules Description:
* accounts — Manages user and administrator registration, login, and profiles.
* catalog — Manages the book inventory: adding, editing, deleting, and searching titles.
* loans — Manages the loan lifecycle: requesting, returning, renewing, and tracking loans.
* reservations — Manages reservations for unavailable books and their waitlist.
* fines — Calculates and manages fines for overdue loans.
* reports — Generates administrative reports and system usage statistics.

<img width="1700" height="1100" alt="ComponentsDiagram drawio" src="https://github.com/user-attachments/assets/334a0673-14f6-4b2c-b6de-8e4f06544ba6" />

[Component Diagram Link](https://drive.google.com/file/d/15HtDGjzuCQ1xBI4_9xPF5Eo00sz3VBzc/view?usp=sharing)

### 1.3. Data Model

<img width="647" height="767" alt="WhatsApp Image 2026-10-12 at 4 54 16 PM" src="https://github.com/user-attachments/assets/ffffe1e1-3e27-480a-8f2c-aea6dfaab1de" />

## 2. Corporate Image

### 2.1. Logo

<img width="480" alt="Rappiteca logo" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/rappiteca-logo.png" />

The logo combines an **open book** (the library) with **speed lines** on its left side, which express the idea behind the name *Rappi + biblioteca*: getting library services quickly and from anywhere. The brass ribbon works as a bookmark and ties the icon to the accent color of the application. The wordmark uses **Fraunces**, the same serif typeface used for titles in the app, with "teca" highlighted in brass.

Icon version (for favicon / small sizes):

<img width="120" alt="Rappiteca icon" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/rappiteca-icon.png" />

### 2.2. Slogan

> **"Your library, one click away."**

It summarizes the value proposition of Rappiteca: checking availability, borrowing, renewing and reserving books without paper forms or waiting in line.

### 2.3. Color Palette

<img width="900" alt="Rappiteca color palette" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/rappiteca-palette.png" />

| Color | HEX | Use in the app |
|---|---|---|
| Ink | `#20262F` | Main text, titles, primary buttons |
| Ink soft | `#565F6B` | Secondary text and subtitles |
| Paper | `#F1EEE6` | Page background |
| Paper raised | `#FFFFFF` | Cards, header and tables |
| Brass | `#9A7B3C` | Accent: labels, dividers, highlights |
| Brass deep | `#7C6129` | Accent hover state |
| Line | `#D8D2C2` | Borders and separators |
| Available | `#3C6B3A` | "Available" status badge |
| Borrowed | `#9A4A32` | "Borrowed" / "Checked out" status badge |
| Reserved | `#3A4C6B` | "Reserved" status badge |

**Typography:** Fraunces (titles), Inter (body text), JetBrains Mono (labels and badges).

The palette is defined as CSS variables in `catalog/static/catalog/css/style.css`, which keeps a consistent visual structure across all pages (US-01).

### 2.4. Application Screenshots

**Catalog search with real-time availability status**

<img width="900" alt="Catalog search" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/app-home.png" />

**Book details**

<img width="900" alt="Book details" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/app-book-detail.png" />

**User loans section**

<img width="900" alt="User loans" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/app-user-loans.png" />

**Administrator loan management**

<img width="900" alt="Admin loans" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/app-admin-loans.png" />

**Fines tab in the admin panel: overdue books with the fine applied to each user's account (FR-23 / FR-24)**

<img width="900" alt="Fines tab" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery3/app-fines-tab.png" />

## 3. Repository
[Repository](https://github.com/CristoRodriguez1/Rappiteca)

[Readme](https://github.com/CristoRodriguez1/Rappiteca/blob/main/readme.md)

[Requirements](https://github.com/CristoRodriguez1/Rappiteca/blob/main/requirements.txt)


## 4. Video

https://youtu.be/w9udcKbv8D4

## 5. Project Management

### 5.1. Backlog
[Backlog](https://github.com/users/CristoRodriguez1/projects/1)

### 5.2. Weekly Meetings
[Weeklies](Weeklies)

### 5.3. Retrospective

#### What went well
* We delivered the Sprint 3 requirements (FR-17 to FR-24): waitlist, reservation cancellation, overdue alerts, availability notifications, user profile, loan history, and fine calculation and application.
* Most requirements were developed in their own branch and merged through a pull request, which kept `main` stable and made each change easy to review.
* Most new requirements were delivered with automated tests, so we could check that new features did not break existing ones.
* The visual style stayed consistent across pages thanks to the shared CSS variables.

#### What could be improved
* Communication and task assignment: in previous sprints we left coordination until the last minute, and the workload for this sprint was assigned late, which pushed most of the coding to the second half of the sprint.
* Code consistency: part of the code is still written in Spanish and part in English, and some helper functions are duplicated across apps.
* The documentation got out of sync with the code: the README and component diagram list `reservations` and `reports` modules that do not exist as separate apps yet.
* Scheduled tasks (reminders, overdue alerts, fines) depend on management commands that have to be run manually; there is no scheduler configured.

#### Action items for the next sprint
* Assign requirements in the first days of the sprint and do a short mid-sprint check-in.
* Agree on English as the only language for code (names, comments and messages).
* Update the README and diagrams when a module is added or changed, in the same pull request.
* Document how to run the periodic commands (`check_overdue_loans`, `send_loan_reminders`, `expire_reservations`, `calculate_fines`) and evaluate a scheduler.
* Implement the remaining fine requirements (FR-25 payment status and FR-26 fine notifications) on top of the new `fines` app.

## 6. Sprint Review

### 6.1 Pitch:
* Presented by — Juan Camilo Rios Rodriguez.
* Sprint 3 focused on making the reservation process more flexible and fair, and on keeping users informed. Users can now cancel a reservation they no longer want, join a waiting queue when a book has no copies, receive alerts about their loans and reservations, check their profile and loan history, and the system calculates and applies fines for overdue loans.
* Value for the final product — fewer blocked copies, a fair first-come first-served process for popular books, and less manual work for the librarian.
* Result — 8 of 8 planned requirements completed (FR-17 to FR-24).

https://youtu.be/kH-a2jAcHII

### 6.2 Demo of Functionality:
* FR-17 Reserve unavailable book and FR-18 Cancel reservation — Juan Camilo Rios Rodriguez. A user cancels a reservation before the admin checks the book out. With a book at 0 copies, users join the waiting queue and see their position. When a copy is freed, the first user in the queue receives the reservation automatically.
* FR-19 Overdue loan alert and FR-20 Reservation availability notification — Emanuell Torres Lopez. The user is notified when a loan is overdue and when a reserved book is ready for pickup.
* FR-21 User profile display and FR-22 User loan history — Cristobal Rodriguez Rojas. The user views their profile information and the list of their past loans.
* FR-23 Automatic fine calculation and FR-24 Apply fine to account — Carlos Manuel Ochoa Cifuentes. An overdue loan generates a fine that is calculated automatically and applied to the user's account.

</details>

<details>

<summary>Delivery 4</summary>

# Deliverable 4

## 1. Validation of Product Vision and Course Requirements

### 1.1. Product Vision Board Validation

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| **Vision** | A web application for educational institutions, students, faculty, and library staff that allows users to check book availability, request loans, and manage returns in real time, while giving administrators an efficient way to control inventory, due dates, and fines, eliminating slow, error-prone manual processes. | **Achieved** | The catalog shows each book's real-time status (FR-09) and users reserve, renew, and return books without paper forms (FR-08, FR-11, FR-12). Administrators manage inventory, loans, and fines from one admin panel with the tabs Loans, Inventory, Book borrowers, Fines, and Users. |
| **Target group** | **Library users:** people who need to check, request, renew, or reserve books without in-person procedures or paper forms. **Administrators:** staff who manage the inventory, record loans and returns, track due dates and fines, and generate reports. | **Achieved** | The system has two roles (`stu` and `adm`, FR-01 to FR-03). Users get a public catalog that needs no account, plus *My loans*, *Profile*, and *Notifications*. Administrators get the admin panel with role-based access control on every admin page. |
| **Needs** | **Users:** check availability in real time without visiting the library; request, renew, and reserve from any device; receive automatic notifications for due dates and reservations. **Administrators:** control inventory with up-to-date records; register loans and returns without paper; generate reports on overdue items and catalog usage. | **Mostly achieved** | Real-time availability and book details (FR-09, FR-10). Loans, renewals, reservations, and the waitlist (FR-08, FR-12, FR-17, FR-18). The responsive interface works on desktop and mobile. In-app notifications for due dates, overdue loans, available books, and fines (FR-14, FR-19, FR-20, FR-26). Inventory and loan control (FR-04 to FR-06, FR-11, FR-16). Administrative reports on the most borrowed books and overdue rates (FR-31, FR-32). **Partial:** the most-active-users report was not developed (see section 6). Email notifications only print to the console in the development environment. |
| **Product** | User registration, login, and role-based access; password recovery; profile management; search; real-time status; book details; loans, renewals, and reservations; active loans and history; reminders and alerts; inventory control; loan traceability; fine management; reports; user management. | **Mostly achieved** | 33 of the 37 requirements defined in Deliverable 1 were developed (see section 1.3). The ones not developed are password recovery, editing a user's profile by an administrator, the most-active-users report, and bulk catalog import. Bulk import was classified as *Won't* from the start. |
| **Business Goals** | Reduce operating costs by eliminating manual, paper-based processes; increase user satisfaction with an agile self-service experience; increase loan and reservation volume by removing friction; ensure scalability to implement the solution across multiple institutions. | **Partially achieved** | The full loan cycle is digital: reserve → pick up → renew → return → fine. Fines are calculated and applied automatically (FR-23, FR-24), and admin actions are recorded in an audit log (FR-30), which removes manual record-keeping. Self-service is achieved: a user can search, reserve, and renew without staff help. **Pending:** these goals have not yet been measured with real data (cost, volume, satisfaction), and multi-institution scalability is not supported yet. The system uses SQLite and serves a single institution (see section 6). |


## 1.2. Data Analytics Requirement Validation

Rappiteca incorporates descriptive data analytics over its operational data (books, loans, reservations, fines and users). Aggregated queries (`Sum`, `Count`, filters and sorting) turn this data into summaries shown to administrators and users, helping them track overdue loans, outstanding fines, book availability and user activity. Scheduled commands (`send_loan_reminders`, `check_overdue_loans`, `calculate_fines`) use the same data to trigger proactive alerts.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Admin fines panel (totals) | Fine amount, status, days overdue | Total pending vs. awaiting-confirmation fine amounts | Which payments to confirm and collect first |
| Fines summary per user | Fine amount and status per user | Pending, requested and paid totals per user | User decides what to pay; admin follows up on debtors |
| User directory with activity (FR-28) | Loans and fines per user | Active loans per user; loan and fine summary | Identify users with overdue loans or debt to contact |
| Borrowers per book (FR-16) | Loans, book copies | Who holds each title and available/total copies | Follow up on returns; decide whether to add copies |
| Catalog filters and sorting (FR-27) | Category, available copies | Which titles/categories have no copies available | Which categories to restock |
| Loan history (FR-22) | User's loans by status | Total loans vs. returned loans | User reviews borrowing habits before reserving or renewing |
| Due-date and overdue alerts | Pickup date, renewals, due date | Loans due in 7 days, 3 days, today, or overdue | Send reminders; apply fines |


### 1.3. Project Requirements

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| FR-01 | IF a new user provides valid registration information THEN THE Rappiteca system SHALL create a new user account within 3 seconds. | Yes | 1 | Emanuell Torres Lopez |
| FR-02 | IF a user enters valid credentials (email/username and password) THEN THE Rappiteca system SHALL grant access to the user's account within 3 seconds. | Yes | 1 | Emanuell Torres Lopez |
| FR-03 | IF an administrator enters valid credentials THEN THE Rappiteca system SHALL grant access to the admin dashboard within 3 seconds. | Yes | 1 | Cristobal Rodriguez Rojas |
| FR-04 | IF an administrator submits valid book information THEN THE Rappiteca system SHALL add the new book to the inventory within 3 seconds. | Yes | 1 | Cristobal Rodriguez Rojas |
| FR-05 | IF an administrator selects a book to delete THEN THE Rappiteca system SHALL remove the book from the inventory within 3 seconds. | Yes | 1 | Carlos Manuel Ochoa Cifuentes |
| FR-06 | IF an administrator modifies a book's information THEN THE Rappiteca system SHALL update the book's record within 3 seconds. | Yes | 1 | Carlos Manuel Ochoa Cifuentes |
| FR-07 | IF a user enters a search term (title, author, category, or ID) THEN THE Rappiteca system SHALL display matching book results within 3 seconds. | Yes | 1 | Juan Camilo Rios Rodriguez |
| FR-08 | IF a user selects an available book and requests a loan THEN THE Rappiteca system SHALL register the loan and update the book's availability status within 3 seconds. | Yes | 1 | Juan Camilo Rios Rodriguez |
| FR-09 | IF a user views the catalog or a book's details THEN THE Rappiteca system SHALL display the book's real-time availability status (available, borrowed, or reserved) within 3 seconds. | Yes | 2 | Cristobal Rodriguez Rojas |
| FR-10 | IF a user selects a book from the catalog THEN THE Rappiteca system SHALL display the book's details (description, location, and copies available) within 3 seconds. | Yes | 2 | Cristobal Rodriguez Rojas |
| FR-11 | IF a user selects an active loan and confirms the return THEN THE Rappiteca system SHALL register the return and update the book's availability status within 3 seconds. | Yes | 2 | Juan Camilo Rios Rodriguez |
| FR-12 | IF a user selects an active loan and requests a renewal THEN THE Rappiteca system SHALL extend the loan's due date within 3 seconds. | Yes | 2 | Juan Camilo Rios Rodriguez |
| FR-13 | IF a user accesses their loan section THEN THE Rappiteca system SHALL display the list of active loans along with their due dates within 3 seconds. | Yes | 2 | Emanuell Torres Lopez |
| FR-14 | IF a loan's due date is approaching THEN THE Rappiteca system SHALL send the user a reminder notification via email and/or in-app notification. | Yes | 2 | Emanuell Torres Lopez |
| FR-15 | IF a user selects the logout option THEN THE Rappiteca system SHALL end the user's session within 3 seconds. | Yes | 2 | Carlos Manuel Ochoa Cifuentes |
| FR-16 | IF an administrator selects a book THEN THE Rappiteca system SHALL display the current borrower's information within 3 seconds. | Yes | 2 | Carlos Manuel Ochoa Cifuentes |
| FR-17 | IF a user selects a book with no available copies THEN THE Rappiteca system SHOULD allow the user to place a reservation within 3 seconds. | Yes | 3 | Juan Camilo Rios Rodriguez |
| FR-18 | IF a user selects an active reservation and confirms cancellation THEN THE Rappiteca system SHOULD remove the reservation within 3 seconds. | Yes | 3 | Juan Camilo Rios Rodriguez |
| FR-19 | IF a loan's due date has passed THEN THE Rappiteca system SHOULD send the user an overdue alert via email and/or in-app notification. | Yes | 3 | Emanuell Torres Lopez |
| FR-20 | IF a reserved book becomes available THEN THE Rappiteca system SHOULD notify the user within 3 seconds of the status change. | Yes | 3 | Emanuell Torres Lopez |
| FR-21 | IF a user accesses their profile section THEN THE Rappiteca system SHOULD display the user's personal information within 3 seconds. | Yes | 3 | Cristobal Rodriguez Rojas |
| FR-22 | IF a user accesses their loan history section THEN THE Rappiteca system SHOULD display the user's complete loan history within 3 seconds. | Yes | 3 | Cristobal Rodriguez Rojas |
| FR-23 | IF a loan becomes overdue THEN THE Rappiteca system SHOULD automatically calculate the corresponding fine based on the number of overdue days. | Yes | 3 | Carlos Manuel Ochoa Cifuentes |
| FR-24 | IF a fine has been calculated for a user THEN THE Rappiteca system SHOULD apply the fine to the user's account within 3 seconds. | Yes | 3 | Carlos Manuel Ochoa Cifuentes |
| FR-25 | IF a user or administrator accesses the fines section THEN THE Rappiteca system SHOULD display the payment status of each fine within 3 seconds. | Yes | 4 | Emanuell Torres Lopez |
| FR-26 | IF a fine is applied to a user's account THEN THE Rappiteca system SHOULD notify the user via email and/or in-app notification. | Yes | 4 | Emanuell Torres Lopez |
| FR-27 | IF a user performs a catalog search THEN THE Rappiteca system SHOULD allow the user to filter and sort the results within 3 seconds. | Yes | 4 | Cristobal Rodriguez Rojas |
| FR-28 | IF an administrator selects a registered user THEN THE Rappiteca system SHOULD display the user's profile information within 3 seconds. | Yes | 4 | Cristobal Rodriguez Rojas |
| FR-29 | IF an administrator modifies a user's profile information THEN THE Rappiteca system SHOULD update the user's record within 3 seconds. | No | — | — |
| FR-30 | IF a user requests a password reset THEN THE Rappiteca system SHOULD send a password recovery link to the user's registered email within 3 seconds. | No | — | — |
| FR-31 | IF an administrator requests the most-borrowed-books report THEN THE Rappiteca system SHOULD generate and display the report within 5 seconds. | Yes | 4 | Carlos Manuel Ochoa Cifuentes |
| FR-32 | IF an administrator requests the overdue rates report THEN THE Rappiteca system SHOULD generate and display the report within 5 seconds. | Yes | 4 | Carlos Manuel Ochoa Cifuentes |
| FR-33 | IF an administrator requests the most-active-users report THEN THE Rappiteca system CAN generate and display the report within 5 seconds. | No | — | — |
| FR-34 | IF a user views a book's details THEN THE Rappiteca system CAN display the book's cover image, when available, within 3 seconds. *(Sprint 4 backlog: FR-29 Books Details — book pop-up with cover.)* | Yes | 4 | Juan Camilo Rios Rodriguez |
| FR-35 | IF an administrator performs an action on the system (e.g., inventory change, fine management) THEN THE Rappiteca system CAN record the action in the audit log within 3 seconds. *(Sprint 4 backlog: FR-30 Admin Log.)* | Yes | 4 | Juan Camilo Rios Rodriguez |
| FR-36 | IF multiple users reserve the same unavailable book THEN THE Rappiteca system CAN manage a waitlist and notify users in order of reservation. *(Delivered together with FR-17: FIFO waiting queue with the user's position, automatic assignment when a copy is freed, and a notification.)* | Yes | 3 | Juan Camilo Rios Rodriguez |
| FR-37 | IF an administrator uploads a CSV/Excel file with book records THEN THE Rappiteca system WONT import and add the valid records to the catalog within 30 seconds. | No (Won't) | — | — |



### 1.4. Deployment Validation

**Deployment URL:** [http://44.207.103.196](http://44.207.103.196)

**Admin panel:** [http://44.207.103.196/admin/](http://44.207.103.196/admin/)

#### Deployment summary

| Component | Detail |
|---|---|
| Cloud provider | Amazon Web Services (AWS) |
| Server | EC2 instance, Ubuntu Server 24.04 LTS |
| Public address | Elastic IP (fixed address, persists across instance restarts) |
| Containerization | Docker + Docker Compose |
| Application server | Gunicorn 23.0.0 |
| Static files | WhiteNoise 6.8.2 |
| Framework | Django 6.0.7, Python 3.13 |
| Database | SQLite |
| Network | Security Group with HTTP (port 80) and SSH (port 22) open |

The application runs inside a Docker container defined by the `Dockerfile` and `docker-compose.yml` in the repository. On every start, the container automatically applies database migrations, collects static files, and launches Gunicorn. The container is configured with `restart: unless-stopped`, so the application starts again by itself when the instance is rebooted.

#### Screenshot of the deployed application

<img width="1919" height="900" alt="image" src="https://github.com/user-attachments/assets/698f3444-7e70-4932-882d-6f3b61fcf9c0" />

#### Deployment limitations

- **No HTTPS:** the application is served over HTTP only, since there is no domain name or SSL certificate. Browsers may show a "not secure" warning.
- **SQLite database:** SQLite is simple and requires no extra setup, but it is not suited for many concurrent users. A production system would use PostgreSQL or MySQL.
- **Emails are not actually sent:** the email backend is set to the console, so notifications (due date reminders, overdue alerts, fine notices) are printed in the server logs instead of being delivered by email. In-app notifications work normally.
- **Single instance:** the application runs on one server without load balancing or automatic recovery, so a failure of the instance means downtime.
- **Simplified security configuration:** `ALLOWED_HOSTS` accepts any host and the secret key is defined in `docker-compose.yml`. This is acceptable for an academic project but should be handled with a domain, environment secrets, and stricter settings in a real deployment.
- **Media files served by Django:** uploaded book covers are served by the application itself, not by a dedicated file server or storage service such as Amazon S3.

## 2. System Design

### 2.1. Deployment View

<img width="2640" height="1860" alt="image" src="https://github.com/user-attachments/assets/05f5a406-1e28-4bc3-a44e-51c172c283c3" />


### 2.2. Implementation View

#### Modules Description:
* accounts — Manages user and administrator registration, login, and profiles.
* catalog — Manages the book inventory: adding, editing, deleting, and searching titles.
* loans — Manages the loan lifecycle: requesting, returning, renewing, and tracking loans.
* reservations — Manages reservations for unavailable books and their waitlist.
* fines — Calculates and manages fines for overdue loans.
* reports — Generates administrative reports and system usage statistics.

<img width="1631" height="1172" alt="ComponentsDiagram drawio" src="https://github.com/user-attachments/assets/62aa7820-4570-4f1b-a25d-31a816e37896" />

[Component Diagram Link](https://drive.google.com/file/d/1ioeV7F6R0a-fE_W9YN9yu-RF_2rJVZ7Z/view?usp=sharing)

### 2.3. Data Model

<img width="2640" height="2140" alt="image" src="https://github.com/user-attachments/assets/5f41030b-1eb1-4bea-8c19-45e615719131" />


## 3. Usability Analysis

Participants understood the main flows without difficulty. The main difficulty observed was for users who are not familiar with technical English. Additional minor issues were identified by the team during integration testing and code review.

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| Interface text is in English, which is harder for users without technical English | Medium | Short, plain-language labels are used (Available, Borrowed, Reserved); full Spanish translation is planned as a next step |
| Returning a book is a two-step process (user requests, administrator confirms), so users may think the return is already complete | Low | A confirmation dialog explains that the administrator will confirm the return, and the loan shows a "Return requested" badge until then |
| After reserving a book, the confirmation message does not state that the reservation must be picked up within 48 hours | Low | Book location is stored and shown to the user, and waitlist notifications state the 48-hour pickup window; adding it to the direct reservation message is planned |
| Fine amounts are shown with "$" and no currency or thousands separator, which can be hard to read | Low | Each fine shows its daily rate next to the amount (for example "$1000 / day"), so users can see how it was calculated; currency formatting is planned |
| Page addresses mix Spanish and English (for example /libro/ and /mis-prestamos/ next to English screen text) | Low | Screen text uses consistent English labels; unifying the URL language is planned together with the translation |

## 4. Repository
[Repository](https://github.com/CristoRodriguez1/Rappiteca)

[Readme](https://github.com/CristoRodriguez1/Rappiteca/blob/main/readme.md)

[Requirements](https://github.com/CristoRodriguez1/Rappiteca/blob/main/requirements.txt)

[Dockerfile](https://github.com/CristoRodriguez1/Rappiteca/blob/main/Dockerfile) · [docker-compose.yml](https://github.com/CristoRodriguez1/Rappiteca/blob/main/docker-compose.yml)

[Issues (one per requirement)](https://github.com/CristoRodriguez1/Rappiteca/issues) · [Pull requests](https://github.com/CristoRodriguez1/Rappiteca/pulls?q=is%3Apr)

#### Repository structure

| Folder | Content |
|---|---|
| `Rappiteca/` | Project settings, root URLs and WSGI entry point. |
| `accounts/` | Sign-up, login, logout, profiles, in-app notifications and the admin user list (FR-01 to FR-03, FR-15, FR-21, FR-28). |
| `catalog/` | Books, inventory, catalog search and filters, book details, availability alerts and the admin audit log (FR-04 to FR-10, FR-16, FR-27, FR-34, FR-35). |
| `loans/` | Reservations, waiting queue, pickups, returns, renewals, loan history and the reminder commands (FR-08, FR-11 to FR-14, FR-17 to FR-20, FR-22, FR-36). |
| `fines/` | Fine calculation, fines applied to the user's account and payment status and fine notifications (FR-23 to FR-26). |
| `reports/` | Admin reports: most borrowed books and overdue and fines report (FR-31, FR-32). |
| `Dockerfile`, `docker-compose.yml` | Container used for the AWS deployment (Gunicorn + WhiteNoise). |

#### Workflow

* Each requirement has a GitHub issue with its sprint label and the team member assigned.
* Each requirement is developed in its own branch (`feature/...`) and merged into `main` through a pull request.
* Each app keeps its own templates, static files and automated tests (`python manage.py test` runs them all).
* The database (`db.sqlite3`) is not versioned. Every environment creates it with `migrate`, and the example data is loaded with management commands.

#### Run the project

```bash
git clone https://github.com/CristoRodriguez1/Rappiteca.git
cd Rappiteca
docker compose up -d --build          # or: pip install -r requirements.txt && python manage.py migrate && python manage.py runserver
```

#### Load example data (for the demo)

```bash
python manage.py seed_demo            # catalog with available, reserved and borrowed books
python manage.py seed_fines_demo      # overdue loans with fines (FR-23 / FR-24)
python manage.py seed_reports_demo    # loan history for the Reports tab (FR-31 / FR-32)
```

With Docker, the same commands run inside the container: `docker compose exec web python manage.py seed_reports_demo`. All three commands can be run more than once without duplicating data.



## 5. Executive Project Infographic
The infographic summarizes the problem, the solution, the four sprints, the results (33 of 37 requirements delivered, automated tests and the AWS deployment), the technology used and the next steps.

<img width="1400" alt="Rappiteca executive project infographic" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery4/executive-infographic.png" />



## 6. Limitations and Future Work

### Technical limitations
* **SQLite database:** fine for one library, but it does not scale to heavy concurrent use.
* **Custom authentication:** it does not use `django.contrib.auth`, so features such as password reset are not built in.
* **Scheduled tasks:** reminders, overdue checks and fines only run if cron is configured on the server.
* **Development settings:** `DEBUG` is on and emails go to the console; production needs a secure configuration.

### Functional limitations
* **Payments are not processed online:** the system records the status of a fine (pending, payment requested, paid), but an administrator confirms the payment manually.
* **Notifications are mainly in-app:** email works only if SMTP is configured; there are no push or SMS notifications.
* **One library and one site:** there is no support for several branches or institutions, or for one title with copies in different locations.
* **Fixed loan rules:** the 14-day period, the maximum of 2 renewals, and the daily fine rate are the same for all users; there are no different policies per user type (student, faculty, staff).
* **Analytics limited to administrative reports:** there is no dashboard with historical trends or data export.

### Features that were planned but not completed
* **FR-29 Admin can edit a user's profile:** FR-28 (viewing the profile) was prioritized; editing requires validating email uniqueness and role changes, and did not fit in the last sprint.
* **FR-30 Password recovery:** it depends on a real SMTP server and secure tokens. Since the custom authentication does not use `django.contrib.auth`, the built-in reset flow cannot be reused.
* **FR-33 Most-active-users report:** priority *Could*; the more valuable reports (FR-31 and FR-32) were done first.
* **FR-37 Bulk catalog import (CSV/Excel):** classified as *Won't* from Deliverable 1.

### Future enhancements
* **Analytics dashboard:** charts of loans per month, overdue rates by category, most-requested books with waitlists, and data export to CSV. This would help the library decide which titles to buy and how to adjust its loan policies.
* **Online fine payments** through a payment gateway, with automatic confirmation.
* **Migration to `django.contrib.auth` and PostgreSQL**, enabling password recovery, granular permissions, and scaling to several institutions (multi-tenant).
* **Email and push notifications** with per-user preferences.
* **Barcode or QR code scanning** at pickup and return, to reduce errors at the counter.
* **Recommendations** based on loan history ("users who borrowed this book also borrowed…").
* **Configurable loan policies** per user type, without changing code.


## 7. Project Management

### 7.1. Backlog
[Backlog](https://github.com/users/CristoRodriguez1/projects/1)

### 7.2. Weekly Meetings
[Weeklies](Weeklies)

### 7.3. Retrospective
Retrospective of Sprint 4 and of the project as a whole.

#### What went well
* We delivered the Sprint 4 requirements: fine payment status and notifications (FR-25, FR-26), catalog filters (FR-27), user information for the admin (FR-28), the book pop-up with cover (FR-34), the admin audit log (FR-35) and the admin reports (FR-31, FR-32).
* The application is deployed on AWS (EC2 + Docker Compose) and the container applies migrations and collects static files on every start, so updating the server is just `git pull` and `docker compose up -d --build`.
* Over the four sprints we kept the same way of working: one issue per requirement, one branch per feature and a pull request to merge into `main`.
* The admin panel grew in a consistent way: every new feature was added as a new tab (Loans, Inventory, Book borrowers, Fines, Users, Reports) with the same visual style.
* Most features have automated tests, which let us add new apps (such as `fines` and `reports`) without breaking the existing ones.

#### What could be improved
* **Requirement numbering:** the IDs used in the Sprint 4 backlog issues (for example, *FR-29 Book pop-up*, *FR-30 Admin log*) do not match the IDs defined in Deliverable 1 (FR-29 *edit user profile*, FR-30 *password recovery*), which caused confusion when filling in the requirements table.
* **Demo data:** once `db.sqlite3` was removed from version control, the data that each member created locally no longer appeared on the server. We needed seed commands to show each feature during the presentation.
* **Planning:** the deployment and the last features were finished near the end of the sprint, which left little time for testing on the server.
* **Configuration and documentation:** the secret key is written in `docker-compose.yml`, and the README still describes a `reservations` app that is part of `loans`.
* **Scheduled tasks:** reminders, overdue alerts and fines still depend on management commands, with no scheduler on the server.

#### Lessons learned and actions for future projects
* Keep a single source of truth for requirement IDs and use the same ID in the issue, the branch, the pull request and the wiki.
* Write a seed command for every feature together with the feature itself, so it can be shown on any environment.
* Deploy early (from the first sprint) and update the server after each merged pull request, instead of at the end.
* Move secrets to environment variables and set up HTTPS and PostgreSQL before real use.
* Update the README and diagrams in the same pull request that changes a module.



## 8. Pitch
* Presented by — Carlos Manuel Ochoa Cifuentes.

**1. Problem (≈30 s).** In many schools and universities, borrowing a book still means going to the library, filling in a paper form and hoping the book is there. Staff track due dates and fines in notebooks or spreadsheets, so mistakes and lost books are common.

**2. Solution (≈45 s).** Rappiteca is a web library system. Users search the catalog, see in real time if a book is available, reserve it, renew it and follow their loans and fines from any device. If the book is taken, they join a waiting queue and are notified when it is their turn. Administrators manage the inventory, confirm pickups and returns, handle fines and every admin action is recorded in an audit log.

**3. Results (≈30 s).** In four sprints we delivered 33 of the 37 requirements defined at the start, the full loan cycle runs without paper, fines are calculated and applied automatically, and the application is deployed on AWS with Docker.

**4. Data for decisions (≈30 s).** In the last sprint we added the Reports tab: the library can see which books are borrowed the most (overall and by category) and what share of loans comes back late, together with how much of the fines has been collected. This helps decide which titles to buy more copies of and where loan policies need adjusting.

**5. Close (≈15 s).** Rappiteca turns a slow, paper-based process into a self-service experience for users and a single control panel for the library. Next steps: PostgreSQL, HTTPS, password recovery and online fine payments.

**Demo of the reports (FR-31 / FR-32)**

<img width="900" alt="Most borrowed books report" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery4/app-report-most-borrowed.png" />

<img width="900" alt="Overdue and fines report" src="https://raw.githubusercontent.com/wiki/CristoRodriguez1/Rappiteca/images/delivery4/app-report-overdue-fines.png" />



</details>