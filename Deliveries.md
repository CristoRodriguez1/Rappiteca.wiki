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

Requirements are written using EARS syntax (Easy Approach to Requirements Syntax): each statement follows a fixed pattern (THE system SHALL..., IF... THEN THE system SHALL..., WHILE... THE system SHALL..., AFTER... THE system SHALL...) so that every requirement is unambiguous, singular, and verifiable, per the characteristics defined for this specification.

Priority follows MoSCoW: Must, Should, Could, Won't (this iteration).

## 2.1. Functions

## 2.2. Usability requirements

## 2.3. Logical database requirements

# 3. Video
</details>