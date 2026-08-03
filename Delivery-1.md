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

## 1.3 User characteristics

## 1.4 Limitations