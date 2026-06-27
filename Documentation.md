###  SmartCoreTechnologies - Edu-Tech Telegram Bot Project Dashboard
Welcome to the official project documentation for the Edu-Tech Bot solution. This automated Telegram workflow system was developed as part of the Software Development Project (2026) course.

##  Home (ទំព័រដើម):
## Quick Links
* **Live Bot:** [t.me/Edu123_bot](http://t.me/Edu123_bot)
* **Project Board:** [Link to GitHub Project](https://github.com/orgs/DUC2026-PGB-SmartCoreTechnologies/projects/1)
* **Team Organization:** [Link to GitHub Org](https://github.com/DUC2026-PGB-SmartCoreTechnologies)

## Project Summary
* **Selected Scenario:** SmartCoreTechnologies
* **Mission:** To solve the lack of real-time academic updates and homework tracking for schools and educational centers using automated Telegram workflows.
* **Tech Stack:** Python + XAMPP + PythonAnywhere

##  The Team
| Name | Role | Primary Responsibility |
| :--- | :--- | :--- |
| POV Ratha | Project Manager | Planning, Wiki, and Issues |
| VA Many, SOT Mouychheng | Lead Developer | Bot Logic and API Integration |
| TPROM Sopheak | QA / Tester | Bug Hunting and User Feedback |
| TENG Sreyon | Documentation.


##   Project Charter (Revised Week 5)
## 1. Problem Statement
Small English language centers face difficulties managing frequent inquiries from parents regarding homework lists and holiday schedules. Using a Telegram Bot is superior to a website or app because parents already have Telegram accounts, ensuring ease of use and providing instant 24/7 responses.

## 2. Project Objectives (SMART)
* **Specific:** Develop a Telegram Bot to automatically provide homework lists and academic schedules to students and parents.
* **Measurable:** The bot must handle at least 10 concurrent users and provide accurate automated responses.
* **Achievable:** The team of 5 developers will complete the project within the remaining 7 weeks using Git/GitHub for collaboration.
* **Relevant:** It reduces teacher workload and improves parental engagement.
* **Time-bound:** Completion of core features and final testing by **Week 12**.

## 3. Scope Boundaries
### In-Scope (Features we WILL build)
* User Registration for students and parents.
* Homework Catalog categorized by class levels.
* Automated Schedule & Holiday Notifications.
* Admin Dashboard for teachers to manage content.

### Out-of-Scope (Features we will NOT build)
* Online payment gateway integration for tuition.
* Advanced AI/Natural Language Processing (primarily button-based).
* Multi-language support (focused on Khmer and basic English).

## 4. Technical Constraints
* **Budget:** Low budget (under $50 for hosting and testing).
* **Platform:** Telegram Bot API.
* **Database:** MySQL (via XAMPP) for data persistence.
## Stakeholder Analysis

| Stakeholder | Power (H/L) | Interest (H/L) | Role/Engagement |
| :--- | :--- | :--- | :--- |
| SME Owner | High | High | Primary Sponsor - Approves logic. |
| End User | Low | High | Uses the bot for daily tasks. |
| Instructor | High | Low | Audits technical quality and Git flow. |
| Telegram API | High | Low | External technical dependency. |

## Management Strategy
* **SME Owner:** Weekly updates via GitHub Project board.
* **End User:** Focus on UI/UX simplicity and quick response times.
* **Instructor:** Ensure a clean Git history, adhere strictly to coding standards, and provide high-level milestone summaries to facilitate smooth technical audits.
* **Telegram API:** Monitor official developer documentation for API updates, strictly implement rate-limiting protocols, and build robust error handling.

## Last Update User stories
 - Date Update:6/6/2026
 - Status: Sprint 4 Baseline (Verified & Approved)
* ** Principal Persona
   ** Core System Objectives
​​      - School Overview Data: Track high-level metrics across the institution, including student enrollment totals (broken down by gender), teacher counts, active departments, and specific academic majors per department.
      - Academic Performance Analytics: Review class average trends, historical examination data (monthly/semester), and compile lists of outstanding students alongside those requiring immediate academic intervention.
      - School Management & Discipline: Monitor daily teacher attendance, evaluate instructional effectiveness, track student discipline records, and review active behavioral corrective actions.
   ** User Stories & Acceptance Criteria
    * Monitoring Teacher Academic Activity
      - As a School Principal,
      - I want to access a centralized overview dashboard of all assigned homework across every class and grade level,
      - So that I can monitor and evaluate the consistency of the faculty's academic requirements.
      - Acceptance Criteria:
         + The system must display a high-level summary showing if teachers across all subjects are assigning homework regularly.
         + The dashboard must flag specific grade levels or classes where homework is missing or unassigned.
         + The system must calculate and display a live Homework Submission Rate per grade level.
    * Tracking Parental App Engagement
      - As a School Principal,
      - I want to view analytical graphs showing parent app installation rates, notification reaches, and student profile access history,
      - So that I can gauge parental involvement to strategically schedule parent-teacher association (PTA) meetings.
      - Acceptance Criteria:
        + The interface must show a percentage (%) of guardians who have downloaded, installed, and actively use the school application.
        + The analytics tool must track how often parents access their children's daily attendance records and transcripts.
        + When an official school announcement is published, the principal's dashboard must instantly display a reach-count tracking how many parents received the notification.
* **  Parent Persona
   ** Core System Objectives
      - Daily Safety & Attendance: Stay instantly informed about daily school arrival times, late entries, and unexpected unexcused absences.
      - Academic Transparency: Access homework requirements, digital file attachments (PDFs/Images), submission deadlines, grade histories, and skill-specific scheduling.
   ** User Stories & Acceptance Criteria
     * Homework Trackers & Alerts
      - As a Parent,
      - I want to receive instant notifications on my phone whenever a new assignment is posted and review its completion progress,
      - So that I can guide and remind my child to complete their work before deadlines.
      - Acceptance Criteria:
        + Instant Notification: The system must push an immediate alert containing the subject line, detailed task instructions, and due date when homework is assigned.
        + Status Monitoring: The parent app interface must clearly display the real-time status of each assignment as either Not Started, Submitted, or Overdue.
        + Feedback Accessibility: Parents must be able to view grades and individual textual feedback directly beneath the assignment entry once graded by the instructor.
     * Real-Time Attendance Alerts & Online Leave Submission
       - As a Parent,
       - I want to receive immediate push alerts for absences and have the option to submit digital leave forms directly via the app,
       - So that I can ensure my child's safety and handle school communications without paper notes.
       - Acceptance Criteria:
         + Absence Alerts: The system must send a real-time notification if a child is marked late or completely absent from class, separating totals clearly into Excused and Unexcused Absences.
         + Digital Leave Forms: Parents must have access to an in-app form to request sick or personal leave, which routes instantly to the teacher's dashboard for pending approval.
     * Read Receipts & Digital Acknowledgements
       - As a Parent,
       - I want my read actions to be transmitted to the faculty and to have access to digital validation buttons for official documents,
       - So that I can instantly confirm receipt of important school administrative notices.
       - Acceptance Criteria:
         + Opening a notice or homework assignment must automatically trigger a Seen status indicator on the teacher and principal dashboards.
         + For critical documents (e.g., field trips, authorization forms, report cards), an explicit "Acknowledge / Approve" button must be present to act as an un-editable digital signature.
* ** Teacher Persona
  ** Core System Objectives
     - Classroom Management: Review comprehensive student profiles, log daily behavioral or disciplinary events, grade submissions, and track parent interaction histories.
     - Automated Record Keeping: Utilize digital registers that instantly link daily entries (attendance, grades, handouts) back to parental notification systems.
    * Digital Homework Management
     - As a Teacher,
     - I want to create assignments with attached reference materials targeted to specific classes, and grade submissions within a dedicated interface,
     - So that I can track student comprehension and deliver structured feedback.
     - Acceptance Criteria:
       + Assignment Creation: Teachers must be able to publish assignments filtered by class/subject, set maximum points, establish clear deadlines, and attach files (Images, PDFs, or Video links).
       + Grading Pipeline: The system must generate organized lists separating students who have submitted their work from those who have not, providing a submission panel to log grades and direct feedback.
    * Attendance Recording and Parental Alerts
      - As a Teacher,
      - I want to mark daily roll calls digitally and have the system handle the immediate dissemination of attendance summaries to parents,
      - So that classroom administration is minimized and parents are loop-notified instantly.
      - Acceptance Criteria:
        + The roll-call interface must allow teachers to select Present, Late, Excused Absence, or Unexcused Absence for each student.
        + Submitting the roll call must automatically trigger the instant push notifications defined in User Story 2.2 without further teacher action.
    * Verification Dashboards and Communication Channels
      - As a Teacher,
      - I want to monitor which parents have read my messages, use direct messaging for private matters, and view digital signatures on critical updates,
      - So that I have structural proof of communication in case a student falls behind or skips class.
      - Acceptance Criteria:
        + Read Status Tracking: The teacher's message history must show an explicit summary chart breaking down parent views into Seen vs. Unseen.
        + Direct Chat Engine: The application must host a private chat utility allowing teachers to initiate communications directly with individual guardians regarding specific academic, behavior, or attendance matters.
        + Acknowledgement Verification: The dashboard must display a checklist showing which parents have clicked "Acknowledge" on mandatory policy or field trip notices.



## User Story 
 - Date: 23/5/2026
* ** principal
   1. Staff 1: 
     + Students
       - Total number of students
       - Number of male and female students
       - Attendance and absence rates
     + Academic Performance
       - Class average score
       - Outstanding students and students needing extra support
       - Monthly or semester exam results
     + Teachers
       - Name of the homeroom teacher / teacher in charge
       - Subjects taught
       - Discipline and teaching effectiveness
     + Student Discipline
       - Compliance with school regulations
       - Disciplinary issues that arise
       - Corrective actions / solutions
   2. Staff 2:
       - Total number of students, teacher and student absences
       - Scores for all subjects by semester, by year
   3. Staff 3:
      + Data
       - Total Students - Total Teachers
       - Total Departments
       - Total Majors per Department
       - Total Teachers by Department and Major
     + School Management System
       - Discipline Enforcement
       - Teacher Attendance
       - Outstanding Student Rankings
       - Teaching Performance
       - Student Class Attendance

* ** Parent
   1. Staff 1:
      - Are your children coming back every day, are there any absences, if any, for what reason
      - Holidays, student assignments
   2. Staff 2:
      a. Homework Tracking
        - Instant Alerts: Parents get immediate notifications with subject details, assignment instructions, and due dates as soon as homework is assigned.
        - Status Monitoring: Parents can track progress (Not Started, Submitted, Overdue) and view teacher grades and feedback.
      b. . Attendance Monitoring
        - Absence Alerts: Parents receive instant notifications if their child is late or absent to ensure safety and school attendance.
        - Online Leave Requests: Parents can submit digital sick leave or personal absence requests directly through the app for teacher approval.

   3. Staff 3:
      a. Attendance / Absence
        - Total Excused Absences (Absences with permission)
        - Total Unexcused Absences (Absences without permission)
      b. Child's Academic Performance (or Academic Results)
        - Transcript / Grade History
        - Ranking / Class Standing
        - Schoolwork Activities / Homework Engagement
      c. Schedule / Timetable
        - School Days and Majors/Skills
        - Subjects to be Taught/Learned on that Day
        - Holidays / Days Off

* ** Teacters
   1. Staff 1:  
      - Student Information
      - Academic Ability
      - Attendance
      - Behavior and Discipline
      - Lesson Plans
      - Assessments
   2. Staff 2:
      - Check absence
      - Alert message to users when teacher posts information
      - Answer all questions asked by students in the group
   3. Staff 3:
​​​​      a. Homework Management
        - Assign Homework: Create assignments by class/subject, set deadlines, assign points, and attach reference files (images, PDFs, videos).
        - Grading & Feedback: Track student submissions, grade their work, and provide individual feedback for improvement.
      b. Attendance & Engagement Monitoring
        - Parent Engagement: Monitor whether parents attend meetings or check their child's academic progress via the app.
        - Student Attendance: Record daily attendance (Present, Late, Excused/Unexcused Absence), which automatically sends instant push notifications to parents.
      c. Parent Communication & Verification
       - Notifications & Read Receipts: Alerts are sent to parents for announcements or homework. Teachers can track who has viewed (Seen) or not viewed (Unseen) the messages.
       - Direct Chat: Teachers can text parents directly regarding a student's academic, behavioral, or attendance issues.
       - Parent Acknowledgement: For critical updates (field trips, exam results), parents must click "Acknowledge" or "Approve" as digital proof of receipt.

## Sumaries User Stories
* ** principal 
   * Monitoring Teacher Activity
     1. I want to view an overview dashboard of homework assignments across all classes,
     2. So that I can monitor and evaluate the consistency of teachers' academic activities.
     3. You can see an overview report that shows whether teachers in all subjects have assigned homework to students regularly, which grades teachers are not assigning homework to, and the Homework Submission Rate for each grade.
     4. Check the level of parental attention to the school.
     5. Show statistics in graphs (Analytics) that show what percentage (%) of guardians have installed and used the school app? To what extent do they have access to their children's attendance and grades? To make it easier to convene meetings or encourage more participation.
     6. When a school announces an official announcement, the principal can immediately see how many parents' phones the announcement has actually reached.
* ** Parent 
   * Homework Tracking
     1. Instant Notification: Every time a teacher assigns homework, the system will immediately send a notice to the parent's phone, indicating the subject, what needs to be done, and the due date.
     2. Submission Status: Parents can check whether their child has completed their work (status: not yet done, submitted, or overdue), as well as see scores and feedback from teachers.
   * Real-time Attendance
     1. Instantly know if your child is absent or late to school, parents will know immediately through the app without having to worry about their child skipping school.
     2. Online Leave Request: If your child is sick or has an emergency, parents can easily fill out a leave request form via the app and send it directly to the teacher.
   * Read Receipts
     1. When parents click to view a notice or homework, the system will send a sign to the teacher and principal that they have read it (Seen).
     2. Acknowledgement Button: For official letters or important announcements, parents simply click the "I acknowledge/agree" button in the app, without having to sign on paper like before.
* ** Teacher
   * Homework Management
     1. Assign Homework: * Create and post homework by grade and subject.
       - Set a due date and score for each assignment.
       - Attach a reference (image, PDF or video link).
     2. Grading & Feedback
       - Check the list of students who have submitted and not yet submitted assignments.
       - Grade and write feedback to each student.
     3. Attendance & Engagement Check
       - Check on parents (Check on parental involvement/Engagement):
       - Track whether guardians have attended meetings or checked on student progress (via the App).
       - Record student attendance and the system will immediately send a Push Notification to the parent's phone.
   * Parent Communication & Verification
     1. Notification & Read Receipts
       - Every time a teacher posts news, urgent news, or homework, the system will send a notification to the guardian's phone.
       - Teachers have a Dashboard to check "Read Status": can see which guardians have opened the book (Seen) and which have not yet opened it (Unseen).
     2. irect Messaging/Chat
       - Teachers can contact parents directly in case of student problems or excessive absences.
     3. Parent Acknowledgement/Approval
       - For important information (such as internship registration or exam results), there should be a button for parents to click "Acknowledge/Agree" to prove they have read it.

## 🗄️Data Design & Bot Persistence (ERD)
 1.Relationship One-to-One
-- Table: Students
CREATE TABLE sample_students (
    student_id VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

-- Student table: Account Telegram (One-to-One)
CREATE TABLE sample_telegram_accounts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    telegram_id BIGINT NOT NULL UNIQUE,
    student_id VARCHAR(20) NOT NULL UNIQUE,
    
    CONSTRAINT fk_one_to_one_student 
    FOREIGN KEY (student_id) REFERENCES sample_students(student_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);


2.Relationship One-to-Many
-- Student table: Submitting assignments
CREATE TABLE sample_student_submissions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id VARCHAR(20) NOT NULL,
    submitted_file VARCHAR(255) NOT NULL,
    submitted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_one_to_many_student 
    FOREIGN KEY (student_id) REFERENCES sample_students(student_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);


3.Relationship Many-to-Many
-- Table: Subjects/Courses
CREATE TABLE sample_courses (
    course_id INT AUTO_INCREMENT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);

-- Pivot Table: Enrollment
CREATE TABLE sample_course_enrollments (
    student_id VARCHAR(20) NOT NULL,
    course_id INT NOT NULL,
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    -- Set a Composite Primary Key to prevent a student from registering for the same course twice.
    PRIMARY KEY (student_id, course_id),
    
    -- Relationship Line 1 goes to the student table.
    CONSTRAINT fk_many_to_many_student 
    FOREIGN KEY (student_id) REFERENCES sample_students(student_id)
    ON DELETE CASCADE ON UPDATE CASCADE,
    
    -- Relationship Line 2 goes to the subject table
    CONSTRAINT fk_many_to_many_course 
    FOREIGN KEY (course_id) REFERENCES sample_courses(course_id)
    ON DELETE CASCADE ON UPDATE CASCADE
);

#  User Interface Layout (Edu-Tech Bot)

### Main Menu Structure (មេនុយចម្បង)
យើងរៀបចំប៊ូតុងជា ២ ជួរ ដើម្បីឱ្យមានទំហំធំងាយស្រួលចុចលើទូរស័ព្ទ៖
| កិច្ចការផ្ទះ (Homework) |  កាលវិភាគសិក្សា (Schedule) |
| :--- | :--- |
|  ថ្ងៃឈប់សម្រាក (Holidays) |  ទំនាក់ទំនងគ្រូ (Contact) |

###  Homework Detail Layout
នៅពេលមាតាបិតាចុចលើ " កិច្ចការផ្ទះ"៖
- **Header:**  **Homework List - [កាលបរិច្ឆេទ]**
- **Content:**
  -  មុខវិជ្ជា៖ English Grammar
  -  កិច្ចការ៖ ធ្វើលំហាត់ទំព័រទី ១២ ក្នុងសៀវភៅការងារ
  -  ឈប់ទទួល៖ ថ្ងៃសុក្រ ម៉ោង ៥ ល្ងាច
- **Buttons:** [ ទាញយក PDF] [ បញ្ជូនកិច្ចការ]

###  Holiday & Schedule Layout
នៅពេលមាតាបិតាសួរថា "តើពេលណាឈប់សម្រាក?"៖
- **Response:** បង្ហាញជាបញ្ជីថ្ងៃឈប់សម្រាកបន្ទាប់ (Next 3 Holidays)។
- **Layout:** ប្រើ Inline Buttons ដើម្បីឱ្យពួកគាត់អាចមើល "កាលវិភាគពេញមួយឆ្នាំ" បាន។

### Logic Flow (Mermaid Diagram)
```mermaid
graph TD
    User((Parent/Student)) --> Start[/start]
    Start --> Menu{Main Menu}
    Menu --> HW[ Homework List]
    Menu --> Sch[ Next Schedule/Holiday]
    Menu --> Contact[ Contact Teacher]
    
    HW --> HW_Detail[Display Class-based Homework]
    Sch --> Hol_List[Display Upcoming Holidays]

##  Meeting Minutes Log

## Week 12: 27/6/2026 - Enterprise Software Evaluation & Project Closeout
* **Attending:** POV Ratha, VA Many, SOT Mouychheng, TENG Sreyon, PROM Sopheak
* **Status:** Final Milestone Audit & Project Handover (Live Evaluation Block)

    * The 4-Stage Audit Protocol
      - The Virtual Company will defend its production application architecture during an intensive 15-minute live technical inspection with the Instructor across four distinct stages:

    * Stage 1: Documentation & Board Review (3 Minutes)
      - Presentation Lead: [POV Ratha] to present the GitHub Wiki single source of truth.
      - Audit Criteria: Verification of the Project Charter, INVEST User Stories, Physical ERD, and Conversation Flowcharts. 
      - Constraint: The GitHub Project Board must display all milestone cards entirely in the "Done" column, establishing complete traceability from feature inception to absolute completion.

    * Stage 2: Repository & Code Inspection (4 Minutes)
      - Presentation Lead: [VA Many & SOT Mouychheng] to open the repository source code for review.
      - Audit Criteria: Inspection of root directory for active `.gitignore` and secure `.env.example` configurations.
      - Architectural Rule: Strict verification that business logic rules are completely isolated inside `/src/services` and remain entirely independent of the `/src/handlers` messaging entry points (zero leaked secrets in Git logs).

    * Stage 3: Live System Defacement & E2E Validation (6 Minutes)
      - Presentation Lead: [PROM Sopheak & TENG Sreyon] to manage the live database panel and provide the live production Telegram bot handle link.
      - Flow Validation: Demonstrate a clean, successful interaction path from initialization to task completion using purely custom Inline Keyboards (no typed inputs, zero hanging loading spinners).
      - The Attack Phase: The instructor will attempt to break the application interface using out-of-order commands, rapid-fire clicking to trigger race conditions, or injecting symbols/scripts into numeric payloads. The bot must process or reject these seamlessly without experiencing unhandled exceptions or runtime server drops.

    * Stage 4: Grading & Sign-off (2 Minutes)
      - Action: Apply immediate code adjustments or deployment variable corrections if minor stability issues surface.
      - Expected Outcome: Formal presentation of the Enterprise Evaluation Scorecard across 4 key criteria (Architectural Traceability, Code Maintainability, UI/UX Integration, Stability & Defacement) to receive the final project performance score and sign-off.

    * Final Pre-Audit Checklist Verification
      - [x] Production Link Presence: Live bot handle link clearly displayed at the top of the repository `README.md`.
      - [x] Zero Open Code Artifacts: All development branches peer-reviewed and merged into the main branch; zero pending PRs or open issues.
      - [x] The Witness Log: Week 11 deployment and internal testing records fully compiled and signed off.
      - [x] Database State Integrity: Live database panel opened and cleared of testing debris, ready to capture production inputs in real-time.

## Week 11: 20/6/2026 - Production Hardening & Final Test Readiness
* **Attending:** POV Ratha, VA Many, SOT Mouychheng, TENG Sreyon, PROM Sopheak
* **Status:** Final Preparation Audit & Sprint Completion

    * Technical Checkpoint Deliverables
      - To pass this final preparation audit, the Virtual Company must publish and verify these validated updates to the GitHub Organization before the lab ends:

    * GitHub Wiki - Test Matrix Page
      - Rule: Publish a comprehensive, structured verification log on a dedicated Wiki page.
      - Requirement: Must document at least 15 distinct test cases explicitly covering input boundaries, negative error-handling scenarios, and expected happy paths for the bot scenario.

    * Zero-Crash Demonstration
      - Testing Protocol: The instructor will directly interact with the staging bot to execute edge-case stress tests (e.g., sending randomized text inputs, rapid multi-click actions, or inserting anomalous string arguments).
      - Expected Outcome: The bot backend must seamlessly catch, handle, or reject all anomalous input patterns safely without triggering a master server execution crash.

    * Production Staging Link
      - Rule: Ensure public transparency and immediate accessibility of the final build.
      - Constraint: The live, active production bot handle link must be clearly published and maintained within the primary repository README.md file.

    * Final Pull Request Merges & Agile Closure
      - Rule: Close out all outstanding engineering tasks ahead of the final evaluation cycle.
      - Constraint: The GitHub Project Board must show all remaining items moved entirely to the "Done" column. No open pull requests or unresolved developer branches are permitted heading into Week 12.

## Week 10: 13/6/2026 - Advanced UI Audit & User Guide Initialization
* **Attending:** POV Ratha, VA Many, SOT Mouychheng, TENG Sreyon, PROM Sopheak
* **Status:** Sprint 5 Execution & Technical Audit Review

    * Technical Checkpoint Deliverables
      - To pass this week's technical audit, the Virtual Company must publish and verify the following updates to the GitHub Organization assets before departing the lab session:

    * GitHub Wiki - User Guide Initialization
      - Rule: Create a dedicated "User Guide" page inside the repository Wiki.
      - Requirement: The guide must detail exactly how a human interacts with the bot, incorporating clear screenshots or explicit textual layout maps of the interactive UI buttons.

    * Elimination of Typed Arguments
      - Rule: Demonstrate to the Instructor that a user can fully navigate the core workflow without manual text input.
      - Behavior: Users must be able to browse the scenario inventory, add items to a list, and initiate the checkout process entirely through button presses—without typing a single variable manually.

    * Graceful Spinner Resolution
      - Rule: Prove that all interactive callbacks resolve properly in the interface.
      - Expected Outcome: Every single inline click must execute flawlessly, leaving zero Telegram loading spinners hanging on the button interface (requiring proper implementation of query response methods).

    * Agile Progress Verification
      - Rule: The GitHub Project Board must demonstrate active card management.
      - Constraint: All active tasks must be tracked across active Sprint 5 columns. All advanced UI integrations must link directly back to verified developer assignments.


## Week 9: 6/6/2026 - Live Integrations & Architectural Verification
* ** Attending: POV Ratha, VA Many, SOT Mouychheng, TENG Sreyon, PROM Sopheak

* ** Status: Sprint 4 Execution & Live Milestone Review
    * Technical Checkpoint Deliverables
      - To pass this week's technical checkpoint, the Virtual Company must publish and verify the     following updates to the GitHub Organization assets before departing the lab session:

    * Repository Structure Verification
      - Rule: Demonstrate a clean, working separation of concerns matching established architectural constraints.
      - Constraint: Files located in /src/handlers must remain strictly focused on chat messages.
      - Constraint: All core calculations or network integration code must live entirely inside /src/services.

     * Live Third-Party Mockup Integration
       - Rule: Demonstrate the bot executing an asynchronous connection out to an external web API endpoint during a live session.
       - Behavior: The bot must fetch dynamic real-time data—such as currency conversion rates, weather telemetry, or external mock payment state arrays—and process it cleanly on the fly.

      * Exception Verification
       - Rule: Prove that the backend handles unexpected network connectivity drops gracefully.
       - Testing Protocol: The instructor will input an invalid validation parameter or simulate a failed server reply during review.
       - Expected Outcome: The bot must successfully notify the user of the error without crashing the master server execution process.

      * Agile Progress Verification
       - Rule: The GitHub Project Board must demonstrate active card management.
       - Constraint: All active tasks must be actively tracked across Sprint 4 columns. All core integration tasks are required to link directly back to verified developer assignments.



## Week 8: 30/5/2026 - Data Design & Bot Persistence (ERD)
* **Attending: POV Ratha, VA Many, SOT Mouychheng, TENG Sreyon, PROM Sopheak

* **Status: Phase 3 Initiation & ERD Mapping

    * Decisions Made:

    - Approved the structural blueprint for bot data storage focusing on User IDs, session states, and interaction logs.

    - Selected the core entities for the database schema to properly track bot transaction history and user preferences.

    - Finalized the Entity-Relationship Diagram (ERD) framework to transition from the Week 7 FSM configurations into formal persistence.

   * Action Items:

    1. [POV Ratha] to document the Week 8 meeting results, create relevant issues on the Project Board, and update the GitHub Wiki with the theoretical framework of bot data storage.

    2. [VA Many & SOT Mouychheng, TENG Sreyon] to design and draw the database Entity-Relationship Diagram (ERD) tailored for bot transaction history and user preferences.

    3. [PROM Sopheak] to review the ERD blueprint for logical data flow integrity and prepare the validation checklist ahead of the Week 9 Database Normalization sprint.



## Week 7: 23/5/2026 - State Management & Architecture Baseline
* **Attending: POV Ratha, VA Many, SOT Mouychheng, TENG Sreyon, PROM Sopheak

* **Status: Week 7 Milestone & Evaluation

* **Decisions Made:

    1. Locked down the Finite State Machine (FSM) data schema design configurations.

    2. Defined clear agile story boundaries for the upcoming development phases.

    3. Aligned the active presentation logic maps to current code modifications to fulfill the Evaluation Desk deadline criteria.

* **Action Items:

    * [POV Ratha] to document the FSM data schema configurations and finalize the agile story boundaries on the GitHub Project Board.

    * [VA Many & SOT Mouychheng, TENG Sreyon] to map presentation logic cleanly to code modifications before the sprint boundary evaluation deadline          closes.

    * [PROM Sopheak] to prepare for the formal software performance evaluation alignment required by the Academic Forum Anchor.



## Week 6: 16/5/2026 - Sprint 1 Planning & Core Setup
* **Attending:** POV Ratha, VA Many, SOT Mouychheng, TENG Srengon, PROM Sopheak
* **Status:** Sprint 1 Initiation
* **Decisions Made:**
    1. Initialized Sprint 1 and selected 3 technical core tasks to move into the "To-Do" column on the Project Board.
    2. Approved the initial Database Schema for the User table to be documented in the GitHub Wiki.
    3. Defined the rule for the first functional Pull Request (PR) targeting the basic `/start` and `/help` commands.
* **Action Items:**
    * [POV Ratha] to setup and structure the Sprint 1 Backlog on the GitHub Project Board, and document the final meeting results.
    * [VA Many & SOT Mouychheng] to draft the User Table Database Schema in the Wiki, develop the basic `/start` command handler in Python, and submit the first Pull Request (PR).
    * [PROM Sopheak] to review the code in the PR, approve the merge to the main branch, and prepare test scenarios for the newly implemented commands.
    * [ TENG Sreyon] to review  and documentation.

## Week 5:8/5/2026 - Project Realignment
* **Attending:** POV Ratha, VA Many, SOT Mouychheng, TENG Srengon, PROM Sopheak
* **Status:** Phase 2 Audit
* **Decisions Made:**
    1. Selected the SmartCoreTechnologies mockup.
    2. Reset the repository to remove leaked API keys and securing credentials.
    3. Finalized Python as the backend language.
* **Action Items:**
    * [VA Many & SOT Mouychheng] to finish the Design System and Layout setup in GitHub Wiki by Wednesday.
    * [POV Ratha] to create and link the first 3 Issues (User Auth, Search API, Filter Logic) to the Project Board.

---



