# Meeting Minutes Log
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
    * [VA Many & SOT Mouychheng，TENG Sreyon] to draft the User Table Database Schema in the Wiki, develop the basic `/start` command handler in Python, and submit the first Pull Request (PR).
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

