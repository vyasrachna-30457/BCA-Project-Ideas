CLASS CONNECT – STUDENT ACADEMIC HUB SYSTEM

Complete Master Development Prompt for Google Antigravity

Act as a senior full-stack PHP developer, MySQL database designer, UI/UX designer, software architect, and software testing engineer.

Your task is to develop a complete, functional, professional, secure, and responsive web application named Class Connect – Student Academic Hub System.

This is a real-life BCA Semester 6 college internship project. Follow every requirement in this document carefully.

Do not independently change the project concept, technology stack, modules, features, or restrictions.

---

1. PROJECT OBJECTIVE

Build a centralized academic management platform exclusively for registered college students, faculty members, and administrators.

The system must have three separate role-based panels:

1. Student Panel
2. Faculty Panel
3. Admin Panel

Each panel must have its own dashboard, sidebar, permissions, and functionality.

The application must use actual MySQL database records. All dashboards, reports, counts, notifications, and progress indicators must be dynamically calculated from database records.

The application must provide a centralized platform for managing academic assignments, study materials, examination schedules, academic events, subject allocations, announcements, and academic progress.

---

2. MANDATORY TECHNOLOGY STACK

Use ONLY the following technologies:

- HTML5
- CSS3
- JavaScript
- Core PHP (procedural PHP)
- MySQL
- phpMyAdmin
- XAMPP for local development

Important Technology Restrictions

- Do not use Laravel or any other PHP framework.
- Do not use Node.js.
- Do not use React.
- Do not use Firebase.
- Do not use MongoDB.
- Do not use a fake frontend-only database.
- PHP must handle actual backend operations.
- MySQL must store all application records.
- The project must run locally through XAMPP.
- Use a clean, modular procedural PHP structure.
- Use reusable header, sidebar, navigation, database connection, authentication, and common layout files.

Do not introduce additional backend technologies or frameworks.

---

3. STRICT PROJECT RESTRICTIONS

The following features are NOT allowed anywhere in the application:

1. Attendance management, attendance marking, or attendance reports.
2. Photo or image uploading.
3. Assignment file uploads or attachments.
4. Map integration.
5. OTP sharing or OTP-based workflows.
6. WhatsApp messaging.
7. AI chatbot or AI-generated study content.
8. Practical progress tracking.
9. Practical attendance.
10. Lab schedules.
11. Computer or PC allocation.
12. Personal notes organizer.
13. Focus timer or Pomodoro.
14. Unnecessary modules unrelated to academic management.

Email notifications may be used if appropriate, but the in-app notification system is mandatory.

Only registered college students, faculty members, and administrators can access the application.

Do not add restricted features even if they appear useful.

---

4. STUDENT PANEL

Create a dedicated Student Panel with its own dashboard and sidebar.

Student Sidebar

- Dashboard
- My Subjects
- Assignments
- Study Hub
- Examination
- Academic Calendar
- Academic Progress Report
- Profile
- Logout

The Practical Requirements of a subject must be accessible through that subject's details inside My Subjects. Do not create practical tracking or progress features.

4.1 Student Dashboard

Display the following sections:

- Today's Tasks
- Upcoming Assignments
- Upcoming Exams
- Assignment Progress Summary

Upcoming Assignments

This section must be prominently visible on the main dashboard.

Display:

- Assignment Title
- Subject Name
- Assigned Date
- Due Date
- Current Status

Show relevant upcoming assignments belonging only to the logged-in student.

Upcoming Exams

Display upcoming examination information only when the examination schedule has been published by authorized faculty.

Assignment Progress Summary

Display dynamically calculated assignment statistics based on actual assignment records and Faculty verification.

Do not display attendance statistics or practical statistics.

Pending assignments must be accessible through the Assignments module and its filters, not as a separate dashboard module.

All dashboard information must be dynamically retrieved from MySQL.

4.2 My Subjects

Students can view only the subjects allocated to them by Admin.

Display:

- Subject Name
- Semester
- Academic Year
- Assigned Faculty, where available

Students must not be able to access subjects that are not allocated to them.

Subject Details

When a student opens a subject, display relevant academic information and the subject's Practical Requirements, if published by Faculty.

Practical Requirements must display only:

- Subject
- Total Required Programs
- Optional Description

This is a view-only feature for students.

Do not add practical completion tracking, attendance, progress, schedules, or uploads.

4.3 Assignments

Provide the following filters:

- All Assignments
- Pending
- Completed
- Overdue
- Awaiting Verification
- Correction Required

Students can view:

- Assignment Title
- Subject
- Description/Questions
- Assigned Date
- Due Date
- Current Status
- Completion Declaration Date, where applicable
- Faculty Feedback, where applicable
- Final Approval Date, where applicable

Students must be able to declare assignment completion using a button named:

Mark as Completed

No file upload or attachment is allowed.

Assignment Status Rules

Use the following exact status logic:

Pending:
The student has not declared completion and the due date has not passed.

Overdue:
The due date has passed, the student has not declared completion, and the assignment has not been Faculty-approved.

Awaiting Verification:
The student has declared completion, but Faculty verification is still pending.

Correction Required:
Faculty has rejected the completion declaration and requested corrections. This status remains until the student submits a new completion declaration.

Completed:
Faculty has officially verified and approved the student's completion.

Status Priority

The application must follow these rules consistently:

- A student declaration changes the status to Awaiting Verification.
- A Faculty correction request changes the status to Correction Required.
- A new declaration after correction changes the status back to Awaiting Verification.
- Faculty approval changes the status to Completed.
- An assignment that is past its due date and has no completion declaration becomes Overdue.
- An assignment awaiting Faculty verification must remain Awaiting Verification, even if its due date has passed.
- An assignment requiring correction must remain Correction Required until the student submits a new declaration.
- Completed assignments must never become Overdue.

A student declaration alone must NEVER change an assignment to Completed.

Only Faculty verification can officially complete an assignment.

Assignment Progress Percentage

Calculate progress using:

Verified Completed Assignments / Total Assigned Assignments × 100

Only Faculty-approved assignments count as completed.

Do not count Pending, Overdue, Awaiting Verification, or Correction Required assignments as completed.

Prevent duplicate student completion declarations for the same assignment unless Faculty has requested a correction.

4.4 Study Hub

Create one unified Study Hub containing the following four categories:

1. Important Questions
2. Viva Questions
3. Important Notes
4. Important Topics

Students can browse and filter published materials by:

- Subject
- Semester
- Category
- Topic

Faculty manually creates and publishes study materials.

One study material record may belong to multiple categories without duplicating its content.

Students can access only published materials belonging to their allocated subjects.

Do not include file uploads or AI-generated study material.

4.5 Examination

Create the following two features:

- Exam Countdown
- Exam Timetable

Both features must use the same examination records from the database.

Display:

- Exam Name
- Subject
- Exam Date
- Start Time
- End Time

Exam Countdown

Calculate the remaining days dynamically for the next upcoming published examination.

The countdown must update based on the current date.

Only published examination records should appear.

Do not create separate duplicate examination records for the countdown.

4.6 Academic Calendar

Display:

- College Holidays
- College Events
- Assignment Deadlines
- Examination Dates
- Viva Dates

College events and holidays are maintained by Admin.

Assignment deadlines must be fetched from the original assignments table.

Examination dates must be fetched from the original exam_schedules table.

Viva dates must be fetched from the original viva_schedules table.

Do not duplicate assignment, examination, or viva information inside the academic_events table.

Display the appropriate event type and relevant details.

4.7 Academic Progress Report

Create an assignment-based academic progress report.

Display:

- Total Assigned Assignments
- Verified Completed Assignments
- Pending Assignments
- Overdue Assignments
- Awaiting Verification Assignments
- Correction Required Assignments
- Completion Percentage

Provide filters by:

- Subject
- Semester
- Academic Year

All values must be calculated from actual MySQL records.

Do not include attendance, practical progress, or an arbitrary overall academic score.

---

5. FACULTY PANEL

Create a dedicated Faculty Panel with its own dashboard and sidebar.

Faculty Sidebar

- Dashboard
- My Subjects
- Assignment Management
- Study Material Management
- Academic Schedule
- Practical Requirements
- Announcements
- Profile
- Logout

Faculty must only access subjects allocated to the logged-in faculty member by Admin.

5.1 Faculty Dashboard

Display dynamically calculated information:

- Assigned Subjects
- Students in Assigned Subjects
- Total Assignments
- Draft Assignments
- Pending Verifications
- Upcoming Examination/Viva Schedules
- Recent Announcements

All dashboard values must come from actual database records.

Do not display fake statistics.

5.2 My Subjects

Display all subjects allocated to the logged-in faculty member.

Allow Faculty to:

- View subject details
- View enrolled students
- View relevant assignments
- View subject-related academic information

Faculty must not manage or access unallocated subjects.

5.3 Assignment Management

Provide the following sections:

- Create Assignment
- Published Assignments
- Drafts
- Assignment Tracking
- Pending Verification

Assignment Fields

- Assignment Title
- Subject
- Description/Questions
- Assigned Date
- Due Date
- Publication Status

Faculty Permissions

Faculty can:

- Create assignments
- Save assignments as drafts
- Edit assignments
- Publish assignments
- Close assignments
- Track student completion
- View assignment status for each student
- Verify student completion

Faculty must be able to see which students have completed or not completed their assignments.

Assignment Publication Logic

When Faculty publishes an assignment:

- Validate that the subject is allocated to the logged-in Faculty member.
- Create appropriate student-assignment records for students allocated to that subject.
- Prevent duplicate student-assignment records.
- Make the published assignment visible to the relevant students.
- Generate appropriate Student notifications through the existing Smart Notification System.

Draft assignments must not be visible to students.

No assignment file uploads or attachments are allowed.

Assignment Completion Verification

Faculty must have a Pending Verification section.

When a student declares an assignment as completed, the request must appear in the relevant Faculty member's Pending Verification section.

Faculty must be able to inspect the student's completion declaration and manually verify it.

The detailed workflow is defined in Section 15.

5.4 Study Material Management

Create a unified study material management system.

Categories

- Important Questions
- Viva Questions
- Important Notes
- Important Topics

Faculty Permissions

Faculty can:

- Create Material
- Edit Material
- Assign Multiple Categories
- Save as Draft
- Publish
- Archive

Material Fields

- Subject
- Topic
- Title/Question
- Content
- Category
- Publication Status

One material may be linked to multiple categories without duplicating its content.

Students can only view published materials belonging to their allocated subjects.

Do not allow file uploads or AI-generated content.

5.5 Academic Schedule

Provide:

- Examination Schedule
- Viva Schedule

Examination Fields

- Exam Name
- Subject
- Exam Date
- Start Time
- End Time
- Publication Status

Viva Fields

- Subject
- Topic
- Viva Date
- Optional Time
- Publication Status

Published schedules must appear in the appropriate Student Examination and Academic Calendar sections.

Faculty can manage only their allocated subjects and schedules for which they have been authorized.

Do not assume that Faculty has college-wide scheduling permission.

Do not allow unauthorized Faculty members to edit or publish another Faculty member's schedules.

5.6 Practical Requirements

Keep this module minimal.

Faculty can specify:

- Subject
- Total Required Programs
- Optional Description

Faculty can manage Practical Requirements only for their allocated subjects.

Students can view published requirements through the relevant subject details inside My Subjects.

Do not add:

- Practical Completion Tracking
- Practical Attendance
- Practical Progress Reports
- Practical Schedules
- Practical Uploads

5.7 Announcements

Faculty can create subject-specific announcements.

Only students allocated to the relevant subject should see those announcements.

Faculty must only create announcements for their allocated subjects.

Published announcements must appear in the appropriate Student section and generate relevant Student notifications.

---

6. ADMIN PANEL

Create a dedicated Admin Panel with its own dashboard and sidebar.

Admin Sidebar

- Dashboard
- User Management
  - Students
  - Faculty
- Academic Management
  - Semesters
  - Subjects
  - Academic Years
- Subject Allocation
  - Student-Subject Allocation
  - Faculty-Subject Allocation
- Academic Records
  - Assignments
  - Assignment Progress
- Events & Announcements
  - College Events
  - Holidays
  - Announcements
- Reports
  - Student Reports
  - Faculty Reports
  - Assignment Reports
- Activity Logs
- Profile
- Logout

Important: Do not add a general Notification Bell or general notification inbox to the Admin Panel. Admin manages announcements and monitors important activities through Activity Logs.

6.1 Admin Dashboard

Display real database-driven statistics:

- Total Students
- Total Faculty
- Total Subjects
- Total Assignments
- Active Academic Year
- Recent Activities

No hardcoded or fake statistics.

6.2 User Management

Admin can:

Students

- Add Students
- Edit Students
- View Students
- Activate Students
- Deactivate Students

Faculty

- Add Faculty
- Edit Faculty
- View Faculty
- Activate Faculty
- Deactivate Faculty

Include suitable registration details and unique login credentials.

Passwords must always be securely hashed.

6.3 Academic Management

Admin can manage:

- Semesters
- Subjects
- Academic Years

Prevent duplicate records.

Validate required fields and maintain proper database relationships.

6.4 Subject Allocation

Admin controls:

- Student-Subject Allocation
- Faculty-Subject Allocation

A student can access only allocated subjects.

Faculty can manage only allocated subjects.

Prevent duplicate subject allocations.

Validate allocation records before saving.

6.5 Academic Records

Admin can view:

- Assignments
- Assignment Progress

Admin must be able to monitor assignment records, student completion declarations, and Faculty verification status.

Admin must not be able to falsely mark student assignments as Faculty-approved.

Only authorized Faculty verification can officially complete an assignment.

6.6 Events & Announcements

Admin can manage:

- College Events
- College Holidays
- College-wide Announcements

These should appear in the appropriate Student and Faculty panels.

Published college-wide announcements must generate notifications for the relevant Student and Faculty recipients.

Admin announcements must not create a general Admin notification.

6.7 Reports

Generate database-driven reports for:

- Students
- Faculty
- Assignments

Reports must use actual database records.

Do not create attendance reports or practical progress reports.

6.8 Activity Logs

Record important administrative and academic actions, including:

- Login/Logout
- User Creation and Updates
- User Activation/Deactivation
- Subject Allocation Changes
- Assignment Publication
- Assignment Verification
- Schedule Publication
- Announcement Publication
- Important Academic Management Actions

Store appropriate information:

- User ID
- Action
- Timestamp
- Relevant Details

Activity Logs must be accessible to Admin.

Do not use Activity Logs as a replacement for the Student and Faculty notification system.

---

7. SMART NOTIFICATION SYSTEM

Implement a complete, database-driven Smart Notification System for the Student and Faculty panels only.

Important: Do not create a general Notification Bell or general notification inbox in the Admin Panel.

Admin manages announcements and monitors important activities through the Admin Panel.

7.1 Notification Menu Design

Add a Notification Bell icon in the top navigation bar of:

- Student Panel
- Faculty Panel

When clicked, it must open a notification dropdown or dedicated notification page.

The notification interface must display:

- Notification Title
- Short Description
- Date and Time
- Read/Unread Status
- Relevant Module or Subject, where applicable

Use a clean, professional, responsive design.

7.2 Unread Notification Badge

Display a small red notification badge beside the Notification Bell.

The badge must show the exact number of unread notifications for the currently logged-in user.

Examples:

- 1 unread notification → red badge showing 1
- 2 unread notifications → red badge showing 2
- 5 unread notifications → red badge showing 5

The count must be dynamically calculated from the MySQL database.

When there are zero unread notifications, hide the badge completely.

For very large counts, use a readable format such as 99+.

Do not display fake or hardcoded notification counts.

7.3 Read and Unread Functionality

Each notification must have an individual read/unread status.

When a user opens or clicks an unread notification:

- Mark that notification as Read.
- Update its status in the database.
- Immediately update the unread badge count.
- Remove its unread indicator.

When all notifications have been read, hide the red badge and its number.

Also provide a "Mark All as Read" option.

Reading a notification must not delete it.

Users must only be able to view and update their own notifications.

7.4 Automatic Student Notifications

Generate Student notifications automatically for relevant academic events:

1. New assignment published for an allocated subject.
2. Assignment due date approaching.
3. New examination schedule published.
4. New viva schedule published.
5. New study material published.
6. New subject-specific announcement.
7. New college-wide announcement.
8. Assignment completion verified by Faculty.
9. Faculty requests assignment corrections.

Only notify students about subjects allocated to them.

College-wide announcements must be sent only to relevant registered Student accounts.

7.5 Automatic Faculty Notifications

Generate Faculty notifications automatically for:

1. A student declares an assignment as completed and it awaits verification.
2. A relevant academic announcement is published.
3. Relevant examination schedule updates.
4. Relevant viva schedule updates.
5. Other important academic updates related to the Faculty member's assigned subjects.

Faculty notifications must be limited to relevant assigned subjects and permitted activities.

Only the relevant Faculty member or authorized Faculty members assigned to the subject should receive assignment verification notifications.

7.6 Admin Notification Rules

Do not create:

- Admin Notification Bell
- General Admin Notification Inbox
- General Admin Unread Notification Badge
- General Admin Notification Management

Admin is responsible for managing users, academic records, allocations, events, and announcements.

Important administrative and academic actions must be recorded through Activity Logs.

When Admin publishes an announcement, relevant Student and Faculty recipients may receive notifications.

7.7 Notification Database

Create a MySQL table named:

"notifications"

Suggested fields:

- id
- user_id
- title
- message
- notification_type
- related_record_id (nullable)
- is_read (default 0)
- created_at

Requirements:

- Use a foreign key to the users table.
- Add appropriate indexes for efficient unread notification counting.
- Associate every notification with the correct recipient.
- Prevent duplicate notifications for the same event and recipient.
- Use a suitable event identifier or another reliable duplicate-prevention mechanism.
- Use transactions where appropriate.

7.8 Notification Management

Provide:

- View All Notifications
- Unread Notifications
- Read Notifications
- Mark as Read
- Mark All as Read

Notifications must be displayed in newest-first order.

Use pagination or reasonable loading limits when notification history becomes large.

Use the logged-in user's identity for all notification queries and updates.

7.9 Notification Security and Integration

- Notification count must update after reading a notification.
- Notification data must persist in MySQL.
- Do not use fake notification records.
- Do not use only frontend JavaScript to maintain read/unread status.
- Implement all permissions on the PHP backend.
- Use AJAX/fetch where appropriate for smooth badge updates without unnecessary full-page reloads.
- Prevent users from accessing or modifying another user's notifications.
- Use the existing notification system for all assignment verification notifications.
- Do not create a separate notification system for any module.

Email notifications are optional; the in-app notification system is mandatory.

Do not introduce WhatsApp messaging or OTP functionality.

Implement and test notifications across the Student and Faculty panels.

---

8. MYSQL DATABASE DESIGN

Create a MySQL database named:

"classconnect"

Use normalized relational database design.

Create the following main tables:

1. users
2. students
3. faculty
4. semesters
5. academic_years
6. subjects
7. student_subjects
8. faculty_subjects
9. assignments
10. student_assignments
11. study_materials
12. material_categories
13. study_material_category_map
14. exam_schedules
15. viva_schedules
16. practical_requirements
17. announcements
18. academic_events
19. activity_logs
20. notifications

Additional related tables may be created only when genuinely necessary for correct functionality, history, or database normalization.

Database Requirements

- Primary Keys
- Foreign Keys
- Proper Indexes
- Unique Constraints
- InnoDB Storage Engine
- utf8mb4 Character Encoding
- Appropriate Date and Time Fields
- Correct Relationships Between Tables
- Transactions Where Appropriate

Important Database Rules

1. Prevent duplicate student-subject allocations.
2. Prevent duplicate faculty-subject allocations.
3. Prevent duplicate student-assignment records.
4. Ensure every student-assignment record belongs to a valid student and assignment.
5. Maintain the relationship between assignments and their responsible Faculty member.
6. Maintain assignment completion declaration and verification details.
7. Maintain notification ownership through the users table.
8. Support multiple categories for one study material without duplicating content.
9. Store Faculty verification and correction information appropriately.
10. Use suitable indexes for frequently filtered records and notification counts.

Assignment Records

The "student_assignments" table or an appropriate related table must store:

- Student ID
- Assignment ID
- Completion Declaration Status
- Completion Declaration Date and Time
- Current Assignment Status
- Faculty Verification Status
- Verified By Faculty ID
- Verification Date and Time
- Correction Reason
- Updated At

Use proper foreign keys and indexes.

Prevent duplicate student-assignment records.

Calendar Data

Do not duplicate assignment deadlines, examination dates, or viva dates in the academic_events table.

Fetch these records from their original tables.

SQL File

Create a complete SQL file that can be imported using phpMyAdmin.

The SQL file must create the database, tables, relationships, constraints, and indexes required by the application.

---

9. AUTHENTICATION AND SECURITY

Implement secure role-based authentication.

Authentication Requirements

- Login for Student, Faculty, and Admin.
- Password hashing using "password_hash()".
- Password verification using "password_verify()".
- PHP session management.
- Session regeneration after login.
- Server-side role verification on every protected page.
- Prepared statements for database operations.
- Input validation.
- Output escaping.
- CSRF protection for important forms.
- Secure logout.
- Protection against unauthorized access.
- Prevent users from changing records outside their permissions.

Never store plain-text passwords.

Never rely only on frontend restrictions for security.

Role-Based Access

Student:

- Can access only Student Panel pages.
- Can view only allocated subjects.
- Can access only their own assignments and notifications.
- Cannot access Faculty or Admin functionality.

Faculty:

- Can access only Faculty Panel pages.
- Can manage only allocated subjects.
- Can verify only authorized assignment completion requests.
- Can access only relevant academic records and notifications.

Admin:

- Can access only authorized Admin functionality.
- Can manage users, academic management, allocations, reports, events, and announcements.
- Must not falsely approve assignment completion on behalf of Faculty.

All permissions must be enforced on the PHP backend.

---

10. UI/UX DESIGN

Create a modern, clean, professional academic dashboard.

Design Requirements

- Responsive layout
- Desktop and mobile compatibility
- Role-specific sidebars
- Clean dashboard cards
- Professional tables
- Search and filters
- Clear status badges
- Proper forms and validation messages
- Consistent typography
- Professional color palette
- Good spacing and alignment
- Useful empty states
- Confirmation before destructive actions
- Clear success and error messages

Keep Student, Faculty, and Admin interfaces visually consistent while maintaining their individual functions.

Do not use excessive animations or flashy hacker-style designs.

Every visible button, form, navigation item, filter, and action must work.

Do not create decorative buttons with no functionality.

Use appropriate loading indicators and user-friendly feedback when processing database operations.

---

11. DEVELOPMENT INSTRUCTIONS

Before coding:

1. Carefully understand all project requirements.
2. Identify any contradictions or technical limitations.
3. Follow the final status and notification rules defined in this document.
4. Do not silently remove or change any requested feature.
5. Present only essential clarification questions if something genuinely prevents implementation.
6. Do not repeat the entire planning process.
7. Do not generate a separate alternative project plan.
8. Proceed using the requirements already defined in this document.

Then develop the project in the following sequence:

PHASE 1: Project Structure and Database

- Create the organized project folder structure.
- Create the MySQL database schema.
- Create the required SQL file.
- Define all relationships, indexes, and constraints.

PHASE 2: Database Connection and Authentication

- Configure the database connection.
- Implement secure login.
- Implement session management.
- Implement role-based access.
- Create reusable PHP components.

PHASE 3: Admin Panel

Implement:

- Admin Dashboard
- User Management
- Academic Management
- Subject Allocation
- Academic Records
- Events and Announcements
- Reports
- Activity Logs

PHASE 4: Faculty Panel

Implement:

- Faculty Dashboard
- My Subjects
- Assignment Management
- Pending Verification
- Study Material Management
- Academic Schedule
- Practical Requirements
- Announcements
- Faculty Notifications

PHASE 5: Student Panel

Implement:

- Student Dashboard
- My Subjects
- Assignments
- Study Hub
- Examination
- Academic Calendar
- Academic Progress Report
- Student Notifications
- Assignment Completion Declaration

PHASE 6: Integration and Permissions

Integrate:

- All three panels
- Database relationships
- Assignment publication
- Student assignment records
- Completion declaration
- Faculty verification
- Correction and re-submission
- Smart Notification System
- Academic Calendar
- Assignment Progress Report

Verify that all permissions work correctly.

PHASE 7: Testing and Final Improvements

- Test all three roles.
- Test all important workflows.
- Fix PHP and SQL errors.
- Improve responsive UI.
- Verify database consistency.
- Prepare setup documentation.

Do not stop after creating only the frontend design.

Implement actual PHP backend operations and MySQL database integration.

---

12. TESTING REQUIREMENTS

Test all three roles using actual database records.

Verify the following:

Authentication and Permissions

- Student cannot access Admin pages.
- Student cannot access Faculty pages.
- Faculty cannot access unallocated subjects.
- Students cannot access unallocated subjects.
- Users cannot access another user's private records.
- Unauthorized users cannot modify protected records.

Assignment Functionality

- Faculty can create and publish assignments.
- Published assignments appear for allocated students.
- Draft assignments are not visible to students.
- Student assignment records are created correctly.
- Duplicate assignment records are prevented.
- Assignment status changes correctly.
- Completion declaration works.
- Faculty verification works.
- Correction requests work.
- Student re-submission works.
- Final approval works.
- Progress percentage is calculated correctly.

Study Hub

- Faculty can create and publish materials.
- Multiple categories can be assigned to one material.
- Students see only published materials for allocated subjects.

Examination and Calendar

- Examination countdown works correctly.
- Published examination schedules appear correctly.
- Published viva schedules appear correctly.
- Academic Calendar displays correct records.
- Assignment deadlines are fetched from assignments.
- Exam dates are fetched from exam_schedules.
- Viva dates are fetched from viva_schedules.
- No duplicate calendar records are created.

Notifications

- Student receives relevant notifications.
- Faculty receives relevant notifications.
- Admin does not receive a general Notification Bell.
- Unread notification count is correct.
- Mark as Read works.
- Mark All as Read works.
- Badge disappears when unread count reaches zero.
- Notifications persist in MySQL.
- Duplicate notifications are prevented.
- Users cannot access another user's notifications.

Admin Functionality

- Admin allocations work correctly.
- User management works correctly.
- Academic management prevents duplicates.
- Reports use actual database records.
- Activity Logs record important actions.

General Application Testing

- Database relationships work correctly.
- Forms validate correctly.
- CSRF protection works.
- No major PHP or SQL errors remain.
- Responsive layout works.
- All visible buttons and links perform their intended actions.

Do not claim a feature is tested unless it has actually been tested.

---

13. FINAL DELIVERABLES

Provide:

1. Complete working PHP source code.
2. Complete MySQL SQL database file.
3. Organized project folder structure.
4. Secure login system.
5. Fully functional Student Panel.
6. Fully functional Faculty Panel.
7. Fully functional Admin Panel.
8. Working Smart Notification System for Student and Faculty.
9. Working Assignment Completion Declaration and Faculty Verification Workflow.
10. XAMPP setup instructions.
11. phpMyAdmin database import instructions.
12. Testing checklist.
13. Sample test accounts or a secure initial Admin setup procedure.

The application must be easy to run locally on a college lab computer using XAMPP.

Provide clear instructions for starting Apache and MySQL, importing the SQL file, configuring the database connection, and opening the application in a browser.

---

14. IMPORTANT IMPLEMENTATION RULES

1. Preserve the exact Class Connect project concept.
2. Preserve the Core PHP + MySQL technology stack.
3. Do not introduce restricted features.
4. Do not create fake data or fake statistics.
5. Do not create nonfunctional buttons or decorative features.
6. Do not bypass backend security using frontend-only restrictions.
7. Do not create duplicate records unnecessarily.
8. Do not create a general Admin Notification Bell.
9. Do not allow a student declaration to count as Faculty-approved completion.
10. Do not count unverified assignments as completed.
11. Keep the application modular, maintainable, and easy to understand.
12. Implement features with actual database integration.

If any requirement appears to conflict with another, follow the more specific and final rules in this document. Do not silently choose a different implementation.

---

15. ASSIGNMENT COMPLETION DECLARATION & FACULTY VERIFICATION WORKFLOW

Implement a complete Assignment Completion Declaration and Faculty Verification System in the Class Connect application.

This module must work together with:

- Student Assignments
- Faculty Assignment Management
- Pending Verification
- Academic Progress Report
- Smart Notification System

IMPORTANT: Students are NOT allowed to upload assignment files, PDFs, Word documents, photos, or any other attachments.

The system must use a completion declaration and manual Faculty verification process.

15.1 Student Assignment Completion

When a student completes an assigned academic task, provide a button named:

Mark as Completed

When the student clicks this button, display a confirmation dialog:

"Are you sure you have completed this assignment?"

Provide two options:

- Yes, I Have Completed
- Cancel

If the student confirms:

1. Save the completion declaration in the MySQL database.
2. Record the student's ID.
3. Record the declaration date and time.
4. Change the assignment status to Awaiting Verification.
5. Automatically notify the relevant Faculty member.
6. Display the updated status in the Student Assignment section.

Prevent duplicate completion declarations for the same assignment.

Allow a new declaration only when Faculty has requested a correction.

15.2 Faculty Completion Notification

When a student declares an assignment as completed, automatically create an in-app notification for the Faculty member responsible for that subject.

The notification must contain:

- Student Name
- Assignment Title
- Subject Name
- Completion Declaration Date and Time

Example notification:

"Rahul Patel has marked the assignment 'Normalization' as completed for Database Management System. Verification is required."

The notification must appear in the Faculty Notification Bell with the unread notification count.

Only the relevant Faculty member or authorized Faculty members assigned to that subject should receive this notification.

Prevent duplicate notifications for the same completion declaration event.

15.3 Faculty Assignment Verification

Create a Pending Verification section inside Faculty Assignment Management.

When Faculty opens a completion request, display:

- Student Name
- Student ID
- Assignment Title
- Subject Name
- Assigned Date
- Due Date
- Student Completion Declaration Date

Faculty must be able to verify completion manually.

The Faculty member may check the student's physical notebook or handwritten assignment in person, or ask the student relevant questions orally.

No digital assignment upload or attachment is required.

Provide two actions:

1. Verify & Approve
2. Reject / Request Correction

Only authorized Faculty members responsible for the relevant subject can perform verification.

15.4 Verify & Approve

When Faculty clicks Verify & Approve:

1. Update the student's assignment status to Completed.
2. Record the Faculty member who verified it.
3. Record verification date and time.
4. Update assignment progress calculations.
5. Automatically generate a notification for the student.

Student notification example:

"Your assignment 'Normalization' has been verified and approved by Faculty."

The assignment must now appear under Completed Assignments.

Only this Faculty approval action can officially complete an assignment.

15.5 Reject / Request Correction

When Faculty clicks Reject / Request Correction:

1. Display a form asking for a correction reason.
2. Require Faculty to enter a short explanation.
3. Save the correction reason in the database.
4. Change the assignment status to Correction Required.
5. Automatically notify the student.

Student notification example:

"Your assignment 'Normalization' requires correction. Please check the Faculty's feedback and complete the required corrections."

Display the Faculty's correction reason to the student.

Allow the student to review the feedback and declare completion again after making corrections.

When the student submits a new completion declaration:

- Update the declaration date and time.
- Change the status back to Awaiting Verification.
- Notify the relevant Faculty member again.
- Keep the previous verification and correction history.

Do not erase previous verification history when a new declaration is made.

15.6 Exact Assignment Status Rules

Use these exact status rules throughout the application:

Pending: Student has not declared completion and the due date has not passed.

Overdue: Due date has passed, student has not declared completion, and Faculty has not approved the assignment.

Awaiting Verification: Student has declared completion, but Faculty has not verified it.

Completed: Faculty has approved the student's completion.

Correction Required: Faculty has rejected the completion and requested corrections.

Status Priority and Transitions

Implement the following status transitions:

- Pending → Awaiting Verification
- Pending → Overdue, when the due date passes without a completion declaration
- Overdue → Awaiting Verification, when the student declares completion
- Awaiting Verification → Completed, when Faculty approves
- Awaiting Verification → Correction Required, when Faculty requests correction
- Correction Required → Awaiting Verification, when the student declares completion again after correction
- Awaiting Verification → Completed, after final Faculty approval

Important:

- Awaiting Verification must remain Awaiting Verification even if the due date has passed.
- Correction Required must remain Correction Required until the student makes a new declaration.
- Completed must never become Overdue.
- A student declaration alone must NEVER change an assignment to Completed.
- Only Faculty approval can make an assignment officially Completed.

The same status rules must be used in Student Assignments, Faculty Assignment Tracking, Admin Academic Records, and Academic Progress Reports.

15.7 Student Assignment History

Allow students to view:

- Assignment Title
- Current Status
- Completion Declaration Date
- Faculty Verification Status
- Faculty Feedback, if correction is required
- Final Approval Date, if completed

Students must be able to understand why an assignment requires correction and what action is expected.

15.8 Faculty Verification History

Allow Faculty to view the verification history for each student's assignment.

Display:

- Student Name
- Assignment Title
- Declaration Date and Time
- Verification Status
- Verified By
- Verification Date and Time
- Correction Reason, if applicable
- Previous and latest verification actions

Maintain the history of corrections and re-submissions.

15.9 Database Requirements

Update the existing "student_assignments" table or create an appropriate related table if required.

Store relevant information, including:

- Student ID
- Assignment ID
- Completion Declaration Status
- Completion Declaration Date and Time
- Current Assignment Status
- Faculty Verification Status
- Verified By Faculty ID
- Verification Date and Time
- Correction Reason
- Updated At

Use proper foreign keys, indexes, and database constraints.

Maintain the relationship between the student, assignment, and responsible Faculty member.

Do not create duplicate student-assignment records.

If a separate verification history table is required, create it with appropriate foreign keys and relationships.

15.10 Integration with Smart Notification System

Integrate this workflow with the existing "notifications" table and notification functionality.

Automatically generate notifications for:

1. Faculty when a student declares an assignment completed.
2. Student when Faculty approves the assignment.
3. Student when Faculty requests corrections.
4. Faculty when a student re-submits an assignment after correction.

Each notification must have an individual Read/Unread status.

Update the unread notification badge count dynamically.

Do not create a separate notification system for assignment verification.

Use database transactions where appropriate to maintain consistency between assignment status updates and notification creation.

15.11 Assignment Progress Calculation

Assignment progress must be calculated using Faculty-approved assignments only.

Formula:

Verified Completed Assignments / Total Assigned Assignments × 100

Assignments in the following states must NOT be counted as completed:

- Pending
- Overdue
- Awaiting Verification
- Correction Required

Update the Student Dashboard and Academic Progress Report using the correct database status.

Ensure that assignment progress is recalculated correctly after:

- Student completion declaration
- Faculty approval
- Faculty correction request
- Student re-submission

15.12 Important Restrictions

- No assignment file uploads.
- No PDF or Word attachments.
- No photo uploads.
- No digital document submission.
- No WhatsApp communication.
- No OTP sharing.
- No fake completion records.
- No automatic Faculty approval.
- No completion status without Faculty verification.
- No duplicate completion declarations except after a correction request.
- No unauthorized Faculty verification.

15.13 Final Implementation Instruction

This workflow must be fully integrated with the existing:

- Student Panel
- Faculty Panel
- Admin Academic Records
- Assignment Management
- Pending Verification
- Academic Progress Report
- Smart Notification System

Preserve the existing project architecture and Core PHP + MySQL technology stack.

This section provides the detailed and final implementation rules for assignment completion, verification, correction, and re-submission. If any earlier assignment completion rule conflicts with this section, follow this section.

Implement the complete workflow with actual PHP backend operations and MySQL database integration.

Test the entire process from student completion declaration to Faculty verification, rejection, correction, re-submission, and final approval.

Do not claim successful verification unless the Faculty has actually approved the assignment.

---

FINAL INSTRUCTION

This project must remain a Core PHP + MySQL academic management web application.

Follow the complete requirements, features, restrictions, database rules, and workflows defined in this document.

Do not replace requested features with unrelated alternatives.

Do not remove any required functionality.

Do not introduce prohibited features.

Do not create fake data, fake statistics, or nonfunctional buttons.

Build the actual working application, not merely a UI prototype.

First confirm your understanding of the complete requirements and identify any essential conflicts or technical limitations. Do not ask unnecessary questions about requirements that are already clearly defined.

Then proceed directly with implementation in the specified development phases.

Develop the project carefully, maintain proper database relationships, enforce server-side permissions, and test each module before considering it complete.

The final result must be a complete, functional, secure, responsive, and maintainable Class Connect – Student Academic Hub System.
