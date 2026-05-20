Extracting the PDF text from `/tmp/playground-uploads/temp_1779276776511_TODO-BRD.pdf` and converting it into clean, structured Markdown.
# BRD: Personal Todo Application  
**Business Requirement Document (Functional Requirement Specification)**

## Client
Internal Productivity Team

## Prepared By
Product & Engineering

---

## Table of Contents
1. Introduction  
2. Background  
3. Functional Requirement Development  
4. Non-Functional Requirements  
5. Data Model  
6. Proposed Solution Architecture  
7. Acceptance Criteria  
8. Risks and Mitigations  
9. Time Schedule  
10. Prototype  
11. Out of Scope  
12. Business Requirements Document (BRD) Sign-Off  

---

## 1. Introduction

### 1.1 Purpose
The purpose of this Functional Requirement Specification (FRS) document is to present a detailed description of the functional and non-functional requirements for a Personal Todo Application. The application allows individual users to create, complete, and delete personal todo items secured by username and password authentication.

The document explains the intended capabilities, appearance, and interactions of the system in sufficient detail for software developers, designers, testers, and reviewing stakeholders to estimate, build, test, and approve the system. This document also serves as the contractual reference for scope sign-off between the Product Owner and the delivery team.

Anything outside the requirements explicitly enumerated in Sections 3 and 4 is considered out of scope for this release.

### 1.2 Definitions
| Abbreviation | Meaning |
|---|---|
| BRD | Business Requirement Document |
| FRS | Functional Requirement Specification |
| UI | User Interface |
| UX | User Experience |
| DB | Database |
| CRUD | Create, Read, Update, Delete |
| PII | Personally Identifiable Information |
| TLS | Transport Layer Security |
| SLA | Service Level Agreement |
| SLO | Service Level Objective |
| RBAC | Role-Based Access Control (not applied here; single-role system) |
| A11y | Accessibility |
| WCAG | Web Content Accessibility Guidelines |
| HTTP | Hypertext Transfer Protocol |
| JSON | JavaScript Object Notation |
| JWT | JSON Web Token (one possible session mechanism) |
| ORM | Object-Relational Mapping |
| QA | Quality Assurance |
| UAT | User Acceptance Testing |
| PO | Product Owner |
| TL | Tech Lead |

### 1.3 Application Details
- **Department Name:** Internal Productivity Team  
- **System Name:** Personal Todo Application  
- **Working Title:** “Todo” (internal)  
- **Access:** Web-based, authenticated single-user sessions  
- **Deployment Target:** Internal deployment environment  
- **Owners:** Product Owner (functional), Tech Lead (technical)

### 1.4 Document Conventions
1. The word **“must”** denotes a mandatory requirement that the system has to satisfy in order to be considered complete.
2. The word **“should”** denotes a recommended behavior. Deviation requires explicit approval from the Product Owner.
3. The word **“may”** denotes an optional behavior.
4. UI labels are presented in double quotes (e.g., “Todo”, “Completed”).
5. Database column names and identifiers are presented in `lower_snake_case`.
6. The terms **“todo item”** and **“item”** are used interchangeably. The terms **“todo list”** and **“list”** are used interchangeably.

### 1.5 Intended Audience
This document is intended for:
1. Software developers responsible for implementing the application.
2. UI/UX designers responsible for producing the screen mockups.
3. Quality assurance engineers responsible for verifying behavior.
4. The Product Owner and Engineering Manager responsible for scope and approval.
5. Future maintainers responsible for ongoing enhancements.

### 1.6 References
1. Meeting transcript: “Personal Todo Application Kickoff” (kickoff meeting capturing verbal confirmation of scope from all stakeholders).
2. Internal security guidelines for credential storage and session management.
3. WCAG 2.1 Level AA for accessibility expectations.

---

## 2. Background

### 2.1 Background
End users currently rely on sticky notes, scattered spreadsheets, ad-hoc notes apps, and direct messages to themselves to track their personal tasks. There is no consistent, persistent, and authenticated place for an individual to manage their own list of todos. This fragmentation leads to lost items, duplicated work, poor end-of-day visibility into what was completed, and an inability to look back at what was accomplished over a given period.

A simple, authenticated, personal todo application solves this by giving each user a private, persisted list of items they can add, mark complete, and delete. The application does not attempt to be a collaboration tool, a project management system, or a complete personal information manager. Its purpose is narrow and deliberate: a private, persistent, easy-to-use checklist per user.

### 2.2 Scope of Assignment
The following are the scope of the assignment:
1. Development of a web-based Personal Todo Application.
2. Implementation of username and password authentication with hashed password storage.
3. Persistence of each user's todo lists and todo items in a database.
4. A minimal three-screen user interface: login, homepage with todo list cards, and a per-list page with separate “Todo” and “Completed” sections.
5. Production deployment in the standard internal environment.
6. Quality assurance verification of all stated functional and non-functional requirements.

### 2.3 Objectives of Assignment
The objectives of the assignment are:
1. Provide users with a private, persisted personal todo list.
2. Provide a simple authentication mechanism so that each user's todos are isolated from every other user's todos.
3. Provide a clear visual separation between pending and completed items.
4. Provide a fast, low-friction interaction model: creating, completing, and deleting items should each be achievable in a single primary action.
5. Provide credible credential security through password hashing and session-based access control.

### 2.4 Current State
Users track todos in disparate, non-authenticated, non-persisted tools such as physical sticky notes, browser-based notes apps, personal spreadsheets, and self-directed instant messages. There is no central, secure, per-user todo store. Items are easily lost; there is no record of completed work; users cannot retrieve their todos from another device; and there is no separation between pending and completed items.

### 2.5 Desired Future State
A web application where:
1. The first screen any visitor sees is a login screen.
2. After successful login, the user lands on a personal homepage that displays their todo lists as cards.
3. Clicking a card opens that list's page, showing two clearly separated sections: “Todo” for pending items and “Completed” for finished items.
4. The user can add new items, mark items complete (moving them to the Completed section), and delete items from either section.
5. All data is persisted per user in a database. The user can log out and log back in from any device and see the same data.
6. Passwords are never stored as plaintext anywhere in the system.

### 2.6 Assumptions
1. Users have a modern web browser with JavaScript enabled.
2. Users have basic familiarity with web applications (entering credentials, clicking buttons, navigating between pages).
3. The application is deployed behind HTTPS so that credentials and session cookies are transmitted encrypted.
4. The database used is a standard relational database (e.g., PostgreSQL, MySQL, or SQLite for development). The choice does not change requirements.
5. Each user account is used by exactly one individual; account sharing is not designed for.

### 2.7 Constraints
1. The application is web-only for this release. No native mobile application is included.
2. Authentication is limited to username and password. No social login, no single sign-on, no multi-factor authentication is part of this release.
3. Lists and items are private to the owning user. No sharing mechanism exists in this release.
4. Passwords must be stored hashed; plaintext storage is forbidden anywhere in the system, including logs, error reports, and backups.

### 2.8 Dependencies
1. A relational database instance must be available in the development, staging, and production environments.
2. A password hashing library appropriate for the chosen backend stack (such as bcrypt or argon2) must be available.
3. A TLS certificate must be provisioned for the production deployment domain.
4. Standard application hosting (web server, application runtime) must be available.

### 2.9 Stakeholders
| Role | Responsibility |
|---|---|
| Product Owner | Owns requirements, prioritization, scope changes, and final acceptance. |
| Engineering Manager | Owns delivery capacity and engineering quality. |
| Tech Lead | Owns technical design and implementation oversight. |
| Lead Designer | Owns UI mockups and interaction patterns. |
| QA Lead | Owns test plan, verification, and sign-off on quality. |
| End Users | Internal team members who use the application to track personal todos. |

### 2.10 User Personas
1. **Persona A — “The Daily Checklist User”**: Logs in once per day, has one main list, adds items as they come up, marks items complete throughout the day, occasionally deletes items that became irrelevant. Cares about speed and clarity.
2. **Persona B — “The Multiple Context User”**: Maintains more than one list for different areas of life or work. Switches between lists. Cares about clear separation between lists on the homepage.
3. **Persona C — “The Catch-up User”**: Logs in occasionally from different devices, expects to see whatever state was last saved. Cares about persistence and reliable login.

All personas share a common need: a private, simple, fast checklist they can trust.

---

## 3. Functional Requirement Development

To achieve the objectives, the application must implement the following functional requirements.

### 3.1 User Registration

#### 3.1.1 General Description
A first-time user must be able to register an account. Registration establishes a unique username and an associated password. The password is hashed before storage. After successful registration, the user is taken to the login screen (or, optionally, signed in automatically; this is a UX decision left to the design phase but does not change the functional requirement that registration creates an account capable of subsequently logging in).

**Functional requirements:**
1. The system must allow a new visitor to register a new account using a username and a password.
2. The username must be unique across all users in the system.
3. The password must satisfy a minimum length policy (defined in 4.2 Security).
4. The password must be hashed using an industry-standard adaptive hash function before being persisted. The plaintext password must not be retained beyond the hashing operation itself.
5. On successful registration, the system must create exactly one user record.

#### 3.1.2 Process Steps
**Pre-condition:**  
1. The visitor is unauthenticated.

**Steps:**
1. The visitor selects the “Register” option from the login screen.
2. The visitor enters a desired username and a password.
3. The system validates the inputs (mandatory fields, length, uniqueness).
4. The system hashes the password and writes the user record.
5. The system either redirects the new user to the login screen with a success message or establishes a session and redirects to the homepage.

#### 3.1.3 Input Form
| Field Name | Input Type | Validation | Remark |
|---|---|---|---|
| Username | Text | Required; Unique across all users; Used as the login | Trimmed; Length between configured minimum and maximum |
| Password | Password | Required; Minimum length enforced | Stored hashed only |
| Password Repeat | Password | Required; Must match Password Confirmation field |  |

#### 3.1.4 Business Logic
**Category: Trigger Form Entry:** Registration form is initiated by an unauthenticated visitor from the login screen.

**Validation:**
1. Mandatory Fields: Username, password, and password repeat must be present.
2. Username Trim: Leading and trailing whitespace are removed before validation.
3. Username Uniqueness: The system queries the user table for a matching username (case-insensitive comparison) and rejects on conflict.
4. Password Length: The password is rejected if shorter than the configured minimum length.
5. Password Match: The Password and Password Repeat fields must be identical.

**Error Handling:**
1. Missing Required Fields: Display an inline error against the offending field and prevent submission.
2. Duplicate Username: Display a clear error indicating the username is already taken. Do not reveal any other information about the conflicting account.
3. Password Too Short: Display a clear error stating the minimum length.
4. Password Mismatch: Display a clear error indicating the two password fields differ.
5. Confirmation Message: On success, display a confirmation message and either redirect to the login screen or to the homepage.

---

### 3.2 User Authentication (Login)

#### 3.2.1 General Description
A returning user must be able to log in with their username and password. The system verifies the submitted credentials against the stored user record by hashing the submitted password and comparing it to the stored hash. Only authenticated users can access the homepage and any todo list pages.

**Functional requirements:**
1. The system must allow a registered user to log in by submitting their username and password.
2. The system must verify the credentials by hashing the submitted password and comparing against the stored hash.
3. On successful authentication, the system must establish a session for the user (see 3.3).
4. On failed authentication, the system must return a generic error message that does not reveal which field was incorrect.

#### 3.2.2 Process Steps
**Pre-condition:**
1. The visitor is unauthenticated.
2. A user record exists matching the submitted username.

**Steps:**
1. The visitor submits a username and password through the login form.
2. The system locates the user record by username.
3. The system computes the hash of the submitted password using the same algorithm and parameters as during registration.
4. The system compares the computed hash to the stored hash.
5. On match, the system establishes a session and redirects to the homepage.
6. On mismatch (or if no matching user record exists), the system returns the user to the login screen with a generic error.

#### 3.2.3 Input Form
| Field Name | Input Type | Validation | Remark |
|---|---|---|---|
| Username | Text | Required | Identifier of the account |
| Password | Password | Required | Verified against stored hash |

#### 3.2.4 Business Logic
**Category: Trigger Form Entry:** Login form submitted by an unauthenticated visitor.

**Validation:**
1. Mandatory Fields: Both username and password must be provided.
2. Credential Check: Submitted password is hashed and compared against the stored hash for the matching username.

**Error Handling:**
1. Missing Required Fields: Display an inline error and prevent submission.
2. Invalid Credentials: Display a single generic error message (“invalid username or password”) regardless of whether the username existed or the password was wrong.
3. Throttling: Repeated failed attempts may be subject to throttling (see 4.2 Security).

---

### 3.3 Session Management and Logout

#### 3.3.1 General Description
After successful login, the system maintains an authenticated session for the user. The session is used to authorize all subsequent requests until the user logs out or the session expires.

**Functional requirements:**
1. The system must establish a server-trusted session on successful login. The session identifier must be opaque to the client and must not encode user-modifiable data without integrity protection.
2. The session must be transmitted only over encrypted channels (HTTPS) in production.
3. The system must provide a logout control that terminates the current session.
4. After logout, the user must be redirected to the login screen.
5. After session expiry, subsequent requests must be treated as unauthenticated and the user must be redirected to the login screen on the next navigation.

---

### 3.4 Login Screen

#### 3.4.1 General Description
At the beginning of every visit the user is presented with a login screen. The login screen is the unauthenticated entry point of the application.

**Functional requirements:**
1. The system must display a login screen as the first screen when an unauthenticated user accesses any URL within the application. Direct navigation to an authenticated URL while unauthenticated must result in a redirect to the login screen.
2. The login screen must provide a username field, a password field, and a submit button.
3. The login screen must provide an option to navigate to the registration flow for new users.
4. On successful login, the user must be redirected to the homepage.
5. On failed login, the user must remain on the login screen with an inline error message.
6. The login screen must not display any content that requires authentication.
7. The login screen must be reachable directly via a stable URL.

#### 3.4.2 Input Form
| Field Name | Input Type | Validation | Remark |
|---|---|---|---|
| Username | Text | Required | Identifier of the account |
| Password | Password | Required | Verified against stored hash |

---

### 3.5 Homepage with Todo List Cards

#### 3.5.1 General Description
After login, the user lands on a simple homepage. The homepage displays the user's todo lists as cards. Clicking a card opens that list's page.

**Functional requirements:**
1. The homepage must be accessible only to authenticated users. Unauthenticated requests must be redirected to the login screen.
2. The homepage must display each of the current user's todo lists as a separate card.
3. Each card must display the list name.
4. Each card should display a summary count of pending items in the list, so that the user can at a glance see where attention is needed.
5. Clicking (or activating via keyboard) a card must navigate the user to the corresponding todo list page (see 3.6).
6. The homepage must include a logout control.
7. The homepage must not display lists that belong to any other user.
8. If the user has no lists, the homepage must show an empty state with a clear path to creating a first list (creation flow detail is left to design but the empty state must be present).

#### 3.5.2 Business Logic
**Trigger:** Authenticated user navigates to the homepage URL.

**Validation:**
1. Session: The user's session must be valid. An invalid or missing session results in a redirect to the login screen.
2. Ownership: Only lists belonging to the current user are queried and displayed.

**Error Handling:**
1. Session Expired: Redirect to login with a notice.
2. Database Error: Display a friendly error and a retry option.

---

### 3.6 Todo List Page

#### 3.6.1 General Description
The todo list page shows the contents of a single list. It has two clearly separated sections: one for pending (todo) items, and one for completed items.

**Functional requirements:**
1. The page must display the list name.
2. The page must display two distinct sections: “Todo” and “Completed”.
3. The “Todo” section must list all incomplete items belonging to this list and this user.
4. The “Completed” section must list all completed items belonging to this list and this user.
5. The page must provide a control to add a new todo item to the list (see 3.7).
6. Each item in the “Todo” section must provide controls to mark complete (see 3.8) and to delete (see 3.9).
7. Each item in the “Completed” section must provide a control to delete (see 3.9).
8. The page must provide navigation back to the homepage.
9. The page must not display items belonging to any list other than the requested list, and must not display the requested list unless it belongs to the current user.
10. If the list contains no pending items, the “Todo” section must show an empty state. Likewise for the “Completed” section.

#### 3.6.2 Business Logic
**Trigger:** Authenticated user navigates to a list URL.

**Validation:**
1. Session: The user's session must be valid.
2. Ownership: The requested list must belong to the current user. A list belonging to another user must result in a not-found or forbidden response (the response choice is a design decision in 4.2 Security; defaults to returning the same not-found response in both cases to avoid leaking existence).

**Error Handling:**
1. Session Expired: Redirect to login.
2. List Not Found / Not Owned: Show a not-found view.
3. Database Error: Show a friendly error.

---

### 3.7 Create Todo Item

#### 3.7.1 General Description
The user can add a new todo item to a list. New items default to the incomplete state and appear in the “Todo” section immediately upon creation.

#### 3.7.2 Input Form
| Field Name | Input Type | Validation | Remark |
|---|---|---|---|
| Title | Text | Required; Non-empty after trim; Maximum length enforced | Visible label of the item |

#### 3.7.3 Business Logic
**Trigger:** Authenticated user submits a new item from the list page.

**Validation:**
1. Mandatory Field: Title must not be empty after trimming whitespace.
2. Length: Title must not exceed the configured maximum length.
3. Ownership: The target list must belong to the current user.
4. Default State: Item is created with completion state `false`.

**Error Handling:**
1. Empty Title: Display an inline error and prevent submission.
2. Title Too Long: Display an inline error with the maximum length.
3. List Not Owned: Reject the request with a not-found response.
4. Confirmation: On success, the new item appears immediately in the “Todo” section and is persisted to the database.

---

### 3.8 Mark Todo Item Complete

#### 3.8.1 General Description
The user can mark any pending todo item as complete. The item then moves from the “Todo” section to the “Completed” section.

**Functional requirements:**
1. Each item in the “Todo” section must have a control to mark it complete. The control must be reachable in a single primary action (click or keyboard equivalent), not buried under a sub-menu.
2. On marking complete, the item's completion state must be updated to `true` and persisted to the database.
3. The UI must move the item from the “Todo” section to the “Completed” section immediately, reflecting the new state.
4. Only the owner of the item may mark it complete. Any request from a non-owner must be rejected.
5. Marking an already-completed item complete must be either a no-op or rejected; in either case it must not corrupt the state.

#### 3.8.2 Business Logic
**Trigger:** Authenticated user activates the complete control on a pending item.

**Validation:**
1. Session: Valid session required.
2. Ownership: The item's list must belong to the current user.

**Error Handling:**
1. Session Expired: Redirect to login.
2. Not Owned: Reject with not-found.
3. Database Error: Show an error and leave the UI state unchanged.

---

### 3.9 Delete Todo Item

#### 3.9.1 General Description
The user can delete any item, whether pending or completed. Deletion removes the item from the list permanently.

**Functional requirements:**
1. Each item, whether in the “Todo” or “Completed” section, must have a control to delete it. The control must be reachable in a single primary action.
2. The system should present a lightweight confirmation prompt before deletion to prevent accidental deletes. The prompt must not interrupt keyboard flow.
3. On delete, the item must be removed from the user's todo list and from the database.
4. Only the owner of the item may delete it. Any request from a non-owner must be rejected.
5. After deletion, the item must no longer appear in either section.

#### 3.9.2 Business Logic
**Trigger:** Authenticated user confirms deletion of an item.

**Validation:**
1. Session: Valid session required.
2. Ownership: The item's list must belong to the current user.

**Error Handling:**
1. Session Expired: Redirect to login.
2. Not Owned: Reject with not-found.
3. Database Error: Show an error and leave the UI state unchanged.

---

### 3.10 Data Persistence

#### 3.10.1 General Description
All users, todo lists, and todo items must be persisted in a database. User data must be scoped per user so that one user cannot read or modify another user's data (see 3.11).

**Functional requirements:**
1. Each user record must include a unique username and a hashed password.
2. Each todo list must be associated with exactly one user.
3. Each todo item must be associated with exactly one todo list (and therefore one user) and must record its title and its completion state.
4. All create, update (mark complete), and delete operations must be persisted immediately and durably; closing the browser or logging out must not lose data.
5. Database schema constraints must enforce non-nullability where required (e.g., username, hashed password, list owner, item list, item title).

---

### 3.11 Data Isolation

#### 3.11.1 General Description
Each user can only see and modify their own data. This is a load-bearing requirement of the application: a violation here is a privacy bug, not merely a feature bug.

**Functional requirements:**
1. Every backend endpoint that reads or modifies a list or item must verify that the target resource belongs to the currently authenticated user before responding.
2. URL guessing must not allow user A to read or modify user B's data. A request from user A for a resource owned by user B must respond identically to a request for a resource that does not exist.
3. The data model must enforce this relationship at the schema level (foreign keys from list to user, item to list).
4. Tests must explicitly cover the case of one user attempting to access another user's resources by ID.

---

## 4. Non-Functional Requirements

### 4.1 Performance
1. Page loads (login, homepage, list page) must complete within **1.5 seconds** on a typical broadband connection under normal load.
2. Interactive operations (create item, complete item, delete item) must reflect their result in the UI within **300 ms** under normal load.
3. The system must support at least the expected internal user base concurrently without noticeable degradation.

### 4.2 Security
1. Passwords must be hashed using an industry-standard adaptive hash function (such as bcrypt or argon2) with parameters appropriate to current guidance.
2. Plaintext passwords must never be written to the database, logs, error reports, crash dumps, or backups.
3. All HTTP traffic in production must be served over HTTPS with a valid TLS certificate.
4. Session identifiers must be opaque, cryptographically random, and transmitted via secure, HTTP-only cookies (or an equivalent mechanism with at least equal security properties).
5. Login failure messages must be generic and must not reveal whether the username exists.
6. Repeated failed login attempts may be throttled to mitigate brute-force attacks.
7. The system must defend against standard web application risks: cross-site scripting, cross-site request forgery on state-changing requests, SQL injection, and open redirects. Standard framework defenses (parameterized queries, CSRF tokens, output escaping) are required.
8. Authorization checks must be performed server-side on every endpoint; client-side checks are advisory only.

### 4.3 Usability and Accessibility
1. The application should target **WCAG 2.1 Level AA** conformance.
2. All interactive controls (login form fields, submit buttons, add-item input, complete and delete controls on items, list cards, logout) must be operable via keyboard alone.
3. Form fields must have associated labels.
4. Color must not be the sole indicator of state; completed items must be visually distinguishable by means in addition to color (e.g., placement in the Completed section, strikethrough text).
5. The application must be usable at **200% browser zoom**.

### 4.4 Browser and Device Support
1. The application must function correctly on the latest two major versions of common evergreen browsers (Chrome, Firefox, Safari, Edge).
2. The application must be responsive: it must remain usable on a mobile browser at common phone viewport widths without horizontal scrolling.
3. A native mobile application is not in scope.

### 4.5 Availability
1. The application should be available during normal working hours of the internal team. A formal availability SLA is not contractually committed for this release, but unplanned downtime should be rare.
2. Planned maintenance should be communicated in advance where possible.

### 4.6 Maintainability
1. Code must be organized so that adding a new field to an item (e.g., due date in a future release) does not require changes across the entire codebase.
2. Configuration values (such as session timeout, minimum password length, maximum title length) must be configurable without code change.
3. Automated tests must cover the critical paths: registration, login, item lifecycle, data isolation.

### 4.7 Auditability
1. Authentication events (successful login, failed login, logout) should be logged to a server log with timestamps and the relevant username. Logs must not include passwords.
2. Application errors must be logged with sufficient detail for debugging, while excluding sensitive fields.

---

## 5. Data Model

The conceptual data model contains three entities. The exact column types are an implementation detail.

### Entity: user
| Field | Type | Constraints |
|---|---|---|
| id | identifier | Primary key |
| username | text | Unique, not null, indexed |
| password_hash | text | Not null |
| created_at | timestamp | Not null, default current time |

### Entity: todo_list
| Field | Type | Constraints |
|---|---|---|
| id | identifier | Primary key |
| user_id | foreign key | Not null, references `user(id)` |
| name | text | Not null |
| created_at | timestamp | Not null, default current time |

### Entity: todo_item
| Field | Type | Constraints |
|---|---|---|
| id | identifier | Primary key |
| list_id | foreign key | Not null, references `todo_list(id)` |
| title | text | Not null |
| is_completed | boolean | Not null, default false |
| created_at | timestamp | Not null, default current time |
| completed_at | timestamp | Nullable; set when `is_completed` transitions to true |

### Relationships
1. A user has zero or more todo_lists.
2. A todo_list has zero or more todo_items.
3. Every todo_item belongs to exactly one todo_list, and through that, to exactly one user.

### Cascade Behavior
1. Deleting a todo_list deletes its todo_items (cascade).
2. Deleting a user deletes their todo_lists and, transitively, their todo_items.
3. Deleting a todo_item does not affect the parent todo_list.

---

## 6. Proposed Solution Architecture

The proposed architecture is a standard web-based client-server model.

### Client Layer (Front-End)
- A web UI accessed through a browser.
- Renders: the login screen, the registration form, the homepage with list cards, and the list page with “Todo” and “Completed” sections.
- Communicates with the backend over HTTPS using either standard form submissions or a JSON API, depending on the chosen stack.
- Handles client-side validation as a usability aid; server-side validation remains authoritative.

### Server Layer (Back-End)
- Handles authentication (registration, login, session establishment, logout), session verification on every authenticated request, authorization checks (ownership of lists and items), and CRUD operations for todo lists and items.
- Hashes passwords on registration and verifies hashes on login.
- Enforces input validation on all writes.
- Logs authentication events and application errors.

### Data Layer
- A relational database stores the three entities described in Section 5.
- Foreign keys enforce referential integrity.
- The database is the system of record; the application server is stateless with respect to user data (other than session storage, which may itself be backed by the database or by an equivalent store).

### Infrastructure Layer
- Hosted in the standard internal deployment environment.
- A TLS-terminating load balancer or proxy sits in front of the application server.
- The database is provisioned, backed up, and monitored as a standard managed instance.

### Cross-cutting Concerns
1. **Logging:** Authentication and application logs are collected centrally.
2. **Configuration:** Sensitive values (database credentials, session secret) are provided via the environment, not committed to source control.
3. **Monitoring:** Standard up/down monitoring and basic error rate alerting.

---

## 7. Acceptance Criteria

The system is accepted when all of the following are demonstrably true:

### Authentication and Sessions
1. A new visitor can register an account with a unique username and a password meeting the minimum length policy.
2. Attempting to register with an already-taken username is rejected with a clear error.
3. A registered user can log in with the correct credentials and is redirected to the homepage.
4. A registered user attempting to log in with an incorrect password is shown a generic error and remains on the login screen.
5. A user attempting to log in with a non-existent username is shown the same generic error.
6. An authenticated user can log out, after which they are redirected to the login screen and any subsequent navigation to authenticated URLs redirects back to login.
7. The password column in the database contains only hashed values for all rows; no plaintext is present.

### Homepage and Navigation
8. After login, the user lands on a homepage that shows their own lists as cards.
9. Clicking a card opens the corresponding list page.
10. The homepage does not display lists belonging to any other user.
11. The homepage shows an empty state when the user has no lists.

### List Page and Item Lifecycle
12. The list page shows two clearly separated sections: “Todo” and “Completed”.
13. The user can add a new item; it appears immediately in the “Todo” section and is persisted across reloads.
14. The user can mark a pending item complete; it moves to the “Completed” section and remains there across reloads.
15. The user can delete an item from the “Todo” section; it disappears and is removed from the database.
16. The user can delete an item from the “Completed” section; it disappears and is removed from the database.
17. Attempting to submit an empty item title is rejected with an inline error.

### Data Isolation
18. User A cannot view, complete, or delete user B's items even when constructing URLs or API requests by hand.
19. Requests for resources owned by another user return the same response as requests for resources that do not exist.

### Non-Functional
20. Pages load within the performance targets stated in 4.1 under normal conditions.
21. The application is operable via keyboard only end-to-end (registration through item deletion).
22. The application is served exclusively over HTTPS in production.

---

## 8. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---:|---:|---|
| Data-isolation bug allows one user to read or modify another user's data. | Low | High | Mandatory authorization checks on every endpoint; dedicated test cases per endpoint; code review focus on the ownership pattern. |
| Password hashing misconfigured (weak parameters, missing salt, etc.). | Low | High | Use a well-known library and its recommended defaults; do not roll a custom hashing scheme. |
| UI confusion between “Todo” and “Completed” sections. | Medium | Medium | Visual treatment uses placement, typography, and strikethrough — not only color. |
| Accidental deletion of an item. | Medium | Low | Lightweight confirmation prompt before delete. |
| Forgot-password flow is out of scope, but a user will eventually need it. | Medium | Low | Document admin-assisted password reset; capture as v2. |
| Session fixation / hijacking. | Low | High | Use framework-provided session handling with secure cookies; rotate session ID on login. |
| Scope creep during build. | Medium | Medium | This document explicitly enumerates scope and out-of-scope items; PO approval required for any change. |

---

## 9. Time Schedule

| Phase | Activity | Duration |
|---:|---|---:|
| 1 | Planning requirements finalization and BRD sign-off | 1 week |
| 2 | Design UI mockups for login, registration, homepage with cards, list page with Todo / Completed sections; design review and approval | 1 week |
| 3 | Development: Backend (DB schema, auth: registration, login, hashing, sessions, logout; list CRUD, item CRUD: create, complete, delete; data-isolation checks) and Frontend (login, registration, homepage, list page wiring) | 2 weeks |
| 4 | Testing: unit tests, integration tests, data-isolation tests, accessibility pass, UAT | 1 week |
| 5 | Deployment: production deployment, smoke test | 1 week |
| 6 | Prototype | (not explicitly stated) |

---

## 10. Prototype

A wireframe set of three screens will be produced during the Design phase:

1. Login screen (with link to register; registration form may be a separate screen or a tab/modal of the same screen — design decision).
2. Homepage with list cards.
3. List page with “Todo” and “Completed” sections, including the add-item input and per-item complete and delete controls.

The wireframes will be reviewed and signed off by the Product Owner and Engineering Manager before development begins on the corresponding screens.

---

## 11. Out of Scope

The following are explicitly out of scope for this release. They are listed here so that stakeholders share a clear understanding of what the system will not do. Any of these may be considered for a future release through the normal change process.

1. Shared lists, multi-user lists, collaboration, comments on items.
2. Due dates, reminders, recurring items.
3. Priorities, tags, labels, categories.
4. Search, filtering, sorting beyond the implicit Todo / Completed split.
5. Drag-and-drop reordering of items or lists.
6. File attachments on items.
7. Native mobile applications (iOS, Android).
8. OAuth / social login (Google, Microsoft, etc.).
9. Single sign-on or multi-factor authentication.
10. Self-service password reset via email; for this release, password reset is admin-assisted.
11. Email verification on registration.
12. In-place editing of an item's title (workflow: delete and re-add).
13. Dark mode toggle.
14. Internationalization and localization.
15. Push notifications, browser notifications, email notifications.
16. Undo on delete.
17. Activity history, audit log visible to users.
18. Export / import of lists.
19. Admin dashboard or user management UI (other than direct database actions by an administrator).

---

## 12. Business Requirements Document (BRD) Sign-Off

**Date:** [Date]  
**Project Name:** Personal Todo Application

### Document Overview
This BRD describes a minimal personal todo application with username and password authentication (hashed password storage), a login screen as the entry point, a homepage of todo list cards, and per-list pages with separate “Todo” and “Completed” sections supporting create, complete, and delete operations on items. All data is persisted per user in a database with strict data isolation between users. The scope is intentionally narrow.

Anything not explicitly enumerated in Sections 3 and 4 of this document is out of scope for this release.

### Stakeholder Review and Approval
Please review the Business Requirements Document and provide your approval by signing below. Your signature confirms that you agree with the documented requirements and authorize the project to proceed based on these specifications.

| Stakeholder Name | Role | Signature | Date | Comments |
|---|---|---|---|---|
| [Name] | Product Owner | [Signature] | [MM/DD/YYYY] | [Comments] |
| [Name] | Engineering Manager | [Signature] | [MM/DD/YYYY] | [Comments] |
| [Name] | Tech Lead | [Signature] | [MM/DD/YYYY] |  |
| [Name] | Lead Designer | [Signature] | [MM/DD/YYYY] |  |
| [Name] | QA Lead | [Signature] | [MM/DD/YYYY] |  |

### Additional Notes
1. Any additional comments or considerations can be noted here.
2. Include a section for addressing any unresolved issues or action items raised during review.

**Notes:** [Additional notes or comments]

### Final Approval
The undersigned hereby approve the Business Requirements Document and agree to proceed with the project as specified.

| Name | Role | Signature | Date |
|---|---|---|---|
| [Name] | Product Owner | [Signature] | [MM/DD/YYYY] |
| [Name] | Engineering Manager | [Signature] | [MM/DD/YYYY] |
| [Name] | Tech Lead | [Signature] | [MM/DD/YYYY] |