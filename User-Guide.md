# 📖 User Guide - Edctech_bot

Welcome to DUC School Management System! This document will guide you on how to start using the official school assistant Bot on Telegram according to each role.

---

## 1. Getting Started & Login

### 👤 A. For Students (Student Guide)
* **Login Method:** You don't need to type any commands! Just type your **Student ID** and click Send to the Bot immediately.
> *Example:* `STU001`
* **New Registration:** If you don't have an ID yet, type `/register` to request registration.

### 👑 B. For Management or Administration (Admin Guide)
* **Login Method:** Type `/login`, then remove the space and type the school's master password.
> *Valid example:* `/login DUC_Admin@2026`

### 👩‍🏫 C. For Teachers (Teacher Guide)
* **Login Method:** Type `/tlogin`, then remove the space and enter the teacher's password.
> *Correct Example:* `/tlogin TCH_Password@2026`

---

## 2. Initial Setup

* **Language Selection:** When you first log in, the system will display a menu for you to select the language you want to use (Language Selection) before starting to process other functions.

---

## 3. Core Features after Login (Core Features)

After you have successfully logged in, the Bot will display a keyboard menu at the bottom of your message box. The following is an explanation of the functions of each button:

* **📤 Upload Homework:** Allows students to easily submit homework, documents, or projects to their teachers.
* **📝 Submit Leave Request:** Used to fill out a leave request form from school, specifying the reason and duration.
* **📅 View Schedule (btn_schedule):** Used to check the weekly study schedule or teaching hours.
* **🌐 Change Language (btn_lang):** Used to change the display language of the Bot (for example: change from Khmer to English or vice versa).
* **🚪 Log Out (btn_logout):** Used to disconnect your account from the Bot (Logout) for security reasons or when you want to log in with a different ID.

---

## 4. Admin/Teacher Dashboard

After the teacher or administrator has successfully logged in to the system, the system will display a special control menu according to their respective roles:

### A. Teacher Keyboard
For teachers, the button panel will display 4 main functions such as:
* **📚 Add Homework (Add HW):** For teachers to create new homework or research tasks for students to do.
* **📊 View Student Attendance:** For checking the attendance and absence list of students in the classroom.
* **✍️ Grade:** To provide grades and feedback on assignments submitted by students.
* **🔙 Logout:** To log out of the teacher account to maintain the security of personal data.

### B. Admin Keyboard Menu
For the administration section, the button panel has a wide range of management functions, such as:
* **📊 School Statistics:** To view school statistics and general reports.
* **📈 Assignment Submission Rate:** To track student homework submission statistics.
* **🔍 View New Enrolled Students:** To check the list of students who have requested new enrollment (`/checkreq`).
* **🟢 Approve Students:** To approve new students to access the Bot (`/approve ID_Telegram`).
* **👤 Add New Students:** To enter new student data into the system (`/addstu ID, name, gender, class`).
* **⚖️ Record Discipline:** For recording disciplinary issues that occur and corrective actions for students (`/adddiscipline...`).
* **📢 Add Announcement:** For creating and publishing new notices to students (`/addnotice...`).
* **➕ Create New Teacher Account:** For the administration to create new accounts for teachers.

### C. Advanced Management Functions (Used via Commands)
For detailed configuration functions, you can type the following commands:
* **📅 Set a study schedule:** `/addschedule class, subject, teacher ID, school day, start time, end time`
* **🌴 Set a holiday:** `/addholiday Khmer name, English name, year-month-day`
* **🏢 Add a Department:** `/adddept teacher ID, department name`
* **🎓 Add a Major:** `/addmajor teacher ID, department name, major name`
* **🔗 Automatically connect to a class group:** Go to the class's Telegram Group and type `/setclass class name`.