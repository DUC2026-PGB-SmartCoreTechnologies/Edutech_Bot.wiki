
## Last Update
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
      - 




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















