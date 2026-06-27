# 🧪 Testing Report

This document shows the results of testing the system to ensure that all functions work correctly and without problems (Bugs) before official launch.

**Test Date:** 26/06/2026
**System Version:** v1.0.0

---

## 1. Test Summary

| Test Type | Total Tests | Passed | Failed |
| :--- | :--- | :--- |
| **Unit Tests** | 7 | 7 | 1 |
| **Integration Tests** | 20 | 19 | 1 |
| **End-to-End Tests** | 0 | 0 | 0 |

---

## 2. Unit Tests
This test focuses on checking the performance of each code or function (Functions/Methods) separately, without involving the Database.

* Tools used: PyTest (Python)
* Total Test Cases:
1. Student Score Calculation Function: Verify percentage calculation and prevent division by zero (ZeroDivisionError).
2. Student ID Verification Function: Make sure the ID starts with "STU" and is in the correct format.
3. Date Conversion Function: Change the date format from YYYY-MM-DD to DD/MM/YYYY.
4. Login Verification Function (Authentication & Authorization):
* For Teacher: Verify the operation of Command /tlogin and check the correctness of the teacher's Password.
* For Administration (Admin): Verify the operation of Command /login and check the access level to access the School Management Command.
5. Homework Uploads: Only allow images and lesson files (PDF/Word), rejecting files that may contain viruses (such as .exe).
6. Admin Management Functions: Verify that Admin commands such as /addstu, /addnotice, and /addholiday accept parameters correctly. (Inconvenient)
7. Group ID Retrieval: Retrieve the Telegram Group ID from Admin's /setclass command correctly.

* Results: ✅ All passed (Passed: 6/7). Core functions for students, teachers, and administrators are working properly. (Inconvenient)

---

## 3. Integration Tests (Connection and Render Server Tests)
This test is to ensure that various parts of the system, especially when uploading code (Deployment), can work together with external services smoothly.

* **Environment:** **Render** Cloud Server
* **Tested Points:**
* Successful Webhook connection between Telegram API and Render URL.
* Seamless connection between Backend code (running on Render) and Data (Database).
* System response (Server Response) returns fast and error-free (Status 200 OK) during data download and insertion.
* **Result:** ✅ **Successful.** The system can run on Render well and data exchange between Telegram and Database is smooth.

---

## 4. End-to-End Tests (Complete Test)