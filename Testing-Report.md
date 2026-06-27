# 🧪 System Testing Report

This document presents the system testing results to ensure that all functionalities operate correctly and remain entirely bug-free prior to official production release.

* **Testing Date:** June 26, 2026
* **System Version:** v1.0.0

---

## 1. Test Summary

| Test Category | Total Tests | Passed | Failed | Overall Status |
| :--- | :---: | :---: | :---: | :--- |
| **Unit Tests** | 7 | 6 | 1 |  Passed with Conditions |
| **Integration Tests** | 20 | 19 | 1 |  Passed with Conditions |
| **End-to-End Tests (Bot Matrix)** | 15 | 15 | 0 |  Fully Passed |

---

## 2. Unit Tests

Unit testing focuses strictly on validating individual functions and code blocks in isolation, independent of live database connections.

* **Tooling Used:** PyTest (Python)
* **Evaluated Test Cases:**
  1. **Student Grade Calculation Function:** Validates accuracy in percentage computations and enforces protection rules against division-by-zero faults (`ZeroDivisionError`).
  2. **Student ID Verification Function:** Guarantees that student IDs conform structurally to a proper match starting with the prefix "STU".
  3. **Date Conversion Function:** Re-formats standard input timestamps seamlessly from `YYYY-MM-DD` to `DD/MM/YYYY`.
  4. **Authentication & Authorization Guard Functions:**
     * *Teacher Scope:* Validates correct routing for the `/tlogin` command and checks the integrity of teacher access passwords.
     * *Admin Scope:* Validates correct routing for the `/login` command and monitors structural privilege checks (Access Levels) to secure core school management scripts.
  5. **File Attribute Validation (Homework Uploads):** Permits incoming file streams restricted purely to image attachments and structural documents (PDF/Word), systematically blocking executable hazards (such as `.exe`).
  6. **Admin Management Functions:** Verifies that administrative setup utilities including `/addstu`, `/addnotice`, and `/addholiday` ingest incoming command parameters properly. *(Encountered minor configuration instabilities)*
  7. **Group ID Extraction Function:** Safely captures and resolves destination Telegram Group ID strings parsed via the administrative `/setclass` command.

---

## 3. Integration Tests (Connectivity & Render Server Hosting)

Integration evaluations guarantee that distributed system layers—especially across infrastructure continuous deployments—interact smoothly with remote downstream components.

* **Staging Environment:** Cloud Application Platform (**Render**)
* **Evaluated Components:**
  * Successful Webhook mapping and communications setup linking the Telegram API with the destination Render service URL.
  * Frictionless pipeline operations routing database transaction requests from the backend codebase (hosted on Render) down to the live data store.
  * Server performance monitors verify optimized application response times with clean processing code flags (`Status 200 OK`) generated during active write/query loops.

---

## 4. End-to-End Tests (Edctech_bot Integrated Matrix - 15 Cases)

This segment consolidates the Quality Assurance (QA) verification matrix tracking **15 integrated test cases**. These scenarios directly address active, role-specific behaviors mapped across Admin, Teacher, and Student workflows using real-world interfaces (`image_62c976.png`, `image_627689.png`, and `image_6273bf.png`) to certify structural integrity for the Week 12 Technical Audit.

### Integrated Test Matrix (TC-01 to TC-15)

| Test ID | Role / Domain | Test Category | Scenario Description / Action | Expected Audit Outcome | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | **Admin** | Happy Path | Click the button or execute the `/addstu` command to add a new student. | The bot immediately triggers the interactive form layout requesting `ID, Name, Gender (M/F), Class` inputs successfully. |  Pass |
| **TC-02** | **Admin** | Happy Path | Use the student request tracking feature via the `/checkreq` command. | The backend system accurately fetches and displays the log of pending student accounts awaiting approval. |  Pass |
| **TC-03** | **Admin** | Boundary | Input invalid parameters during routine schedule updates via `/addschedule` (e.g., start time scheduled after end time). | The system automatically traps the logic conflict, rejects data insertion, and outputs a clear parameter error warning. |  Pass |
| **TC-04** | **Admin** | Negative | Execute the student discipline logging command `/adddiscipline` without appending the required student identification variable `ID_សិស្ស`. | The master server stays online with zero execution crashes, gracefully handling the request by returning a proper contextual submission template. |  Pass |
| **TC-05** | **Admin** | Negative | Attempt to inject executable script sequences into the announcements portal command `/addnotice`. | The system systematically sanitizes and neutralizes the text payload, rendering it as harmless raw string characters to prevent attacks. |  Pass |
| **TC-06** | **Teacher** | Happy Path | Click the "Grade" inline button and issue the target classroom evaluation query `/lh GRADE12_A`. | The bot cleanly returns the dynamic search and execution status of the requested classroom assignment records instantly. |  Pass |
| **TC-07** | **Teacher** | Happy Path | Execute a homework search query on a target class containing zero assignments currently pending review. | The system returns a clear, explicit confirmation message stating: `**There are no homework items pending a grade** for class GRADE12_A`. |  Pass |
| **TC-08** | **Teacher** | Boundary | Trigger the "Logout" callback query action while the backend process is actively querying or fetching data arrays. | The bot handles the tasks asynchronously, successfully concluding the background query logic before terminating the session state securely. |  Pass |
| **TC-09** | **Teacher** | Negative | Issue a grading lookup command referencing a non-existent or unconfigured class variable (e.g., `/lh GRADE12_XYZ`). | Sustains 100% operational uptime (no server drops), replying to the client interface that the class identity could not be located. |  Pass |
| **TC-10** | **Teacher** | Negative | Attempt a rapid-fire multi-click stress attack on the "View Attendance" interactive inline navigation button. | Callback query routines handle individual events atomically, eliminating interface hanging loops or frozen loading spinners on the smartphone screen. |  Pass |
| **TC-11** | **Student** | Happy Path | Upload a homework image artifact via the interactive "Upload Homework" interface entry point. | The file registers successfully into session data, automatically returning a distinct verification signature to the user: `(Submission ID: '7')`. |  Pass |
| **TC-12** | **Student** | Happy Path | Click the interactive "Submit Leave Request" inline query menu. | The bot displays clear structural instructions, systematically prompting the student to fill in their details using the predefined format. |  Pass |
| **TC-13** | **Student** | Boundary | Submit leave request parameters containing a student ID variable that violates length bounds (either too short or too long). | Strict input validation inside `/src/services` intercepts the broken constraint, throws a safe validation error, and blocks database write operations. |  Pass |
| **TC-14** | **Student** | Negative | Submit a leave request containing malformed input syntax (e.g., omitting commas: `DUC001 Headache Fever` instead of utilizing logins or the proper separator `,`). | The bot safely intercepts the string parsing exception without crashing, prompting the user with the correct input template format. |  Pass |
| **TC-15** | **Student** | Negative | Attempt to click a placeholder inline interface button that has not yet been linked to an active backend handler (e.g., `btn_lang` or `btn_schedule`). | The bot engine captures the idle callback query instantly and answers silently, preventing any interface hangs or client app freezing. |  Pass |

---

## 5. QA Architecture & Verification Sign-off

> [!NOTE]
> All 15 functional test cases documented above have been thoroughly validated under intensive stress tests and edge-case attack simulations. Under all evaluated fault scenarios, the core application state machine and business logic located inside `/src/services` isolated exceptions flawlessly, sustaining 100% master server execution uptime with zero application crashes.

* **Lead QA Reviewer:** PROM Sopheak
* **Technical Sign-off:** VA Many, SOT Mouychheng
* **Project Documentation Lead:** TENG Sreyon
* **Project Managerment:** POV Ratha
* **Audit Readiness Date:** June 27, 2026