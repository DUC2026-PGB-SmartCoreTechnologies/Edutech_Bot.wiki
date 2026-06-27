# Meeting Minutes Log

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

*(Add new entries at the top of this page every week)*

