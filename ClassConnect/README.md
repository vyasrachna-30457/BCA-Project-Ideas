CLASS CONNECT – STUDENT ACADEMIC HUB SYSTEM

Complete Master Development Prompt for Google Antigravity

Act as a senior full-stack PHP developer, MySQL database designer, UI/UX designer, and software testing engineer.

Your task is to develop a complete, functional, professional, responsive web application named Class Connect – Student Academic Hub System.

This is a real-life BCA Semester 6 college internship project. Follow every requirement below carefully. Do not independently change the project concept, technology stack, modules, or restrictions.

---

1. PROJECT OBJECTIVE

Build a centralized academic management platform exclusively for college students, faculty members, and administrators.

The system must have three separate role-based panels:

1. Student Panel
2. Faculty Panel
3. Admin Panel

Each panel must have its own dashboard, sidebar, permissions, and functionality.

The application must use real MySQL database records. All dashboards, reports, counts, and progress indicators must be dynamically calculated from database records.

2. MANDATORY TECHNOLOGY STACK

Use ONLY:

- HTML5
- CSS3
- JavaScript
- Core PHP (procedural PHP)
- MySQL
- phpMyAdmin
- XAMPP for local development

Important:

- Do not use Laravel or other PHP frameworks.
- Do not use Node.js or React.
- Do not use Firebase.
- Do not use MongoDB.
- Do not use a fake frontend-only database.
- PHP must handle actual backend operations.
- MySQL must store all application records.
- The project must run locally through XAMPP.

Use a clean, modular procedural PHP structure with reusable header, sidebar, navigation, database connection, and authentication files.

3. STRICT PROJECT RESTRICTIONS

The following features are NOT allowed:

- Attendance management, attendance marking, or attendance reports.
- Photo or image uploading.
- Assignment file uploads or attachments.
- Map integration.
- OTP sharing or OTP-based workflows.
- WhatsApp messaging.
- AI chatbot or AI-generated study content.
- Practical progress tracking or practical attendance.
- Lab schedules or computer/PC allocation.
- Personal notes organizer.
- Focus timer or Pomodoro.
- Unnecessary modules unrelated to academic management.

Email notifications may be used if appropriate.

Only registered college students, faculty, and administrators can access the system.

Do not add restricted features even if they seem useful.

4. STUDENT PANEL

Create a dedicated Student Dashboard with the following sidebar:

1. Dashboard
2. My Subjects
3. Assignments
4. Study Hub
5. Examination
6. Academic Calendar
7. Academic Progress Report
8. Profile
9. Logout

4.1 Student Dashboard

Display:

- Today's Tasks
- Upcoming Assignments
- Upcoming Exams
- Assignment Progress Summary

Upcoming Assignments must be prominently visible and show:

- Assignment Title
- Subject
- Assigned Date
- Due Date
- Current Status

Upcoming Exams should only appear when published by authorized faculty/admin.

Do not display attendance or practical statistics.

Pending assignments must be accessible through the Assignments module, not as a separate dashboard module.

All dashboard information must be dynamically retrieved from MySQL.

4.2 My Subjects

Students can view only the subjects assigned to them by Admin.

Display subject name, semester, academic year, and assigned faculty where available.

Students must not access subjects that are not allocated to them.

4.3 Assignments

Provide these filters:

- All Assignments
- Pending
- Completed
- Overdue
- Awaiting Verification

Students can view:

- Assignment title
- Subject
- Description/questions
- Assigned date
- Due date
- Status

Students can mark an assignment as submitted/completed without uploading any file.

Faculty must verify student completion.

Status rules:

- Pending: Not verified and due date has not passed.
- Awaiting Verification: Student has marked it complete, but faculty has not verified it.
- Completed: Faculty has verified it.
- Overdue: Due date has passed and faculty has not verified completion.

Only faculty verification makes an assignment officially Completed.

Assignment progress percentage:

Verified Completed Assignments / Total Assigned Assignments × 100.

Prevent duplicate completion submissions.

4.4 Study Hub

Create one unified Study Hub with four categories:

1. Important Questions
2. Viva Questions
3. Important Notes
4. Important Topics

Students can browse and filter published material by:

- Subject
- Semester
- Category
- Topic

Faculty manually creates and publishes study materials.

One material may belong to multiple categories without duplicating the content.

Students can access only materials belonging to their allocated subjects.

No file upload or AI-generated material.

4.5 Examination

Create:

- Exam Countdown
- Exam Timetable

Both features must use the same examination records.

Display exam name, subject, exam date, start time, and end time.

Countdown must calculate the remaining days dynamically for the next upcoming examination.

Only published exam records should appear.

4.6 Academic Calendar

Display:

- College holidays
- College events
- Assignment deadlines
- Examination dates
- Viva dates

College events and holidays are maintained by Admin.

Assignment deadlines, exam dates, and viva dates must be fetched from their original database records.

Do not duplicate assignment, exam, or viva information inside the events table.

4.7 Academic Progress Report

Display assignment-based academic progress only:

- Total Assigned Assignments
- Verified Completed Assignments
- Pending Assignments
- Overdue Assignments
- Completion Percentage

Provide filters by subject, semester, and academic year.

Do not include attendance, practical progress, or an arbitrary overall academic score.

5. FACULTY PANEL

Create the following sidebar:

1. Dashboard
2. My Subjects
3. Assignment Management
4. Study Material Management
5. Academic Schedule
6. Practical Requirements
7. Announcements
8. Profile
9. Logout

5.1 Faculty Dashboard

Display dynamically calculated information:

- Assigned Subjects
- Students in Assigned Subjects
- Total Assignments
- Draft Assignments
- Pending Verifications
- Upcoming Examination/Viva Schedules
- Recent Announcements

Faculty must only access subjects assigned by Admin.

5.2 My Subjects

Display all subjects allocated to the logged-in faculty member.

Allow viewing subject details and enrolled students.

Do not allow faculty to manage unallocated subjects.

5.3 Assignment Management

Provide:

- Create Assignment
- Published Assignments
- Drafts
- Assignment Tracking
- Pending Verification

Assignment fields:

- Assignment Title
- Subject
- Description/Questions
- Assigned Date
- Due Date
- Publication Status

Faculty can:

- Create assignments
- Save drafts
- Edit assignments
- Publish assignments
- Close assignments
- Track student completion
- Verify student completion

Faculty must be able to see which students have completed or not completed their assignments.

No assignment file uploads or attachments.

5.4 Study Material Management

Create a unified study material management system.

Categories:

- Important Questions
- Viva Questions
- Important Notes
- Important Topics

Faculty can:

- Create material
- Edit material
- Assign multiple categories
- Save as Draft
- Publish
- Archive

Fields:

- Subject
- Topic
- Title/Question
- Content
- Category
- Publication Status

Students can only see published materials for their allocated subjects.

5.5 Academic Schedule

Provide:

- Examination Schedule
- Viva Schedule

Examination fields:

- Exam Name
- Subject
- Exam Date
- Start Time
- End Time
- Publication Status

Viva fields:

- Subject
- Topic
- Viva Date
- Optional Time
- Publication Status

Published schedules must appear in the appropriate Student Examination and Academic Calendar sections.

Faculty can manage only their allocated subjects and authorized schedules.

Do not assume faculty has college-wide scheduling permission.

5.6 Practical Requirements

Keep this module minimal.

Faculty can specify:

- Subject
- Total Required Programs
- Optional Description

Students can view these requirements.

Do not add practical completion tracking, attendance, progress, schedules, or uploads.

5.7 Announcements

Faculty can create subject-specific announcements.

Only students allocated to the relevant subject should see them.

6. ADMIN PANEL

Create the following sidebar:

1. Dashboard
2. User Management
   - Students
   - Faculty
3. Academic Management
   - Semesters
   - Subjects
   - Academic Years
4. Subject Allocation
   - Student-Subject Allocation
   - Faculty-Subject Allocation
5. Academic Records
   - Assignments
   - Assignment Progress
6. Events & Announcements
   - College Events
   - Holidays
   - Announcements
7. Reports
   - Student Reports
   - Faculty Reports
   - Assignment Reports
8. Activity Logs
9. Profile
10. Logout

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

- Add Students
- Edit Students
- View Students
- Activate/Deactivate Students
- Add Faculty
- Edit Faculty
- View Faculty
- Activate/Deactivate Faculty

Include suitable registration details and unique login credentials.

6.3 Academic Management

Admin can manage:

- Semesters
- Subjects
- Academic Years

Prevent duplicate records.

6.4 Subject Allocation

Admin controls:

- Student-Subject Allocation
- Faculty-Subject Allocation

A student can access only allocated subjects.

Faculty can manage only allocated subjects.

Prevent duplicate subject allocations.

6.5 Academic Records

Admin can view:

- Assignments
- Assignment Progress

Admin must be able to monitor assignment records and their verification status.

6.6 Events & Announcements

Admin can manage:

- College Events
- College Holidays
- College-wide Announcements

These should be displayed in the appropriate Student and Faculty panels.

6.7 Reports

Generate database-driven reports for:

- Students
- Faculty
- Assignments

Do not create attendance reports.

6.8 Activity Logs

Record important administrative and academic actions, including:

- Login/logout
- User creation and updates
- Subject allocation changes
- Assignment publication
- Assignment verification
- Schedule publication

Store appropriate user, action, timestamp, and relevant details.

7. MYSQL DATABASE DESIGN

Create a database named:

"classconnect"

Use normalized relational database design.

Create the following tables:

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

Database requirements:

- Primary keys
- Foreign keys
- Proper indexes
- Unique constraints
- InnoDB storage engine
- utf8mb4 character encoding
- Appropriate date and time fields
- Correct relationships between all tables

Use transactions where appropriate.

Do not duplicate assignment, examination, or viva dates in academic_events.

Create a complete SQL file that can be imported using phpMyAdmin.

8. AUTHENTICATION AND SECURITY

Implement secure role-based authentication.

Requirements:

- Login for Student, Faculty, and Admin.
- Password hashing using password_hash().
- Password verification using password_verify().
- PHP session management.
- Session regeneration after login.
- Server-side role verification on every protected page.
- Prepared statements for database operations.
- Input validation and output escaping.
- CSRF protection for important forms.
- Secure logout.
- Protection against unauthorized access.
- Prevent users from changing records outside their permissions.

Never store plain-text passwords.

Never rely only on frontend restrictions for security.

9. UI/UX DESIGN

Create a modern, clean, professional academic dashboard.

Design requirements:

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

Keep the Student, Faculty, and Admin interfaces visually consistent while maintaining their individual functions.

Do not use excessive animations or flashy hacker-style designs.

Every visible button, form, navigation item, filter, and action must work.

Do not create decorative buttons with no functionality.

10. DEVELOPMENT INSTRUCTIONS

Before coding:

1. Carefully understand all project requirements.
2. Identify any contradictions or technical limitations.
3. Do not silently remove or change any requested feature.
4. Present only essential clarification questions if something genuinely prevents implementation.
5. Do not repeat the entire planning process or generate a separate alternative project plan.
6. Proceed using the requirements already defined in this document.

Then develop the project in the following sequence:

PHASE 1: Project folder structure and MySQL database schema.

PHASE 2: Database connection and secure authentication.

PHASE 3: Admin Panel and its complete functionality.

PHASE 4: Faculty Panel and its complete functionality.

PHASE 5: Student Panel and its complete functionality.

PHASE 6: Integration, permissions, validation, and testing.

PHASE 7: Final UI improvements and setup documentation.

Do not stop after creating only the frontend design.

Implement actual PHP backend operations and MySQL database integration.

11. TESTING REQUIREMENTS

Test all three roles.

Verify:

- Student cannot access Admin pages.
- Student cannot access Faculty pages.
- Faculty cannot manage unallocated subjects.
- Students cannot access unallocated subjects.
- Assignment status changes correctly.
- Faculty verification works correctly.
- Progress percentage is calculated correctly.
- Published study material appears correctly.
- Examination countdown works correctly.
- Academic Calendar displays the correct records.
- Admin allocations work correctly.
- Database relationships work correctly.
- Forms validate correctly.
- No major PHP or SQL errors remain.

Do not claim a feature is tested unless it has actually been tested.

12. FINAL DELIVERABLES

Provide:

1. Complete working PHP source code.
2. Complete MySQL SQL database file.
3. Organized project folder structure.
4. Secure login system.
5. Fully functional Student Panel.
6. Fully functional Faculty Panel.
7. Fully functional Admin Panel.
8. Setup instructions for XAMPP.
9. phpMyAdmin database import instructions.
10. Testing checklist.
11. Sample test accounts or a secure initial Admin setup procedure.

The application must be easy to run locally on a college lab computer using XAMPP.

FINAL INSTRUCTION

This project must remain a Core PHP + MySQL academic management web application.

Follow the exact requirements and restrictions in this document.

Do not replace requested features with unrelated alternatives.

Do not create fake data, fake statistics, or nonfunctional buttons.

Build the actual working application, not merely a UI prototype.

First confirm your understanding of the requirements and identify any essential conflicts. Then proceed directly with implementation in the specified development phases.

The final result must be a complete, functional, secure, and maintainable Class Connect Student Academic Hub System.

13. SMART NOTIFICATION SYSTEM

Implement a complete, database-driven Smart Notification System in all three panels: Student, Faculty, and Admin.

13.1 Notification Menu Design

Add a Notification Bell icon in the top navigation bar of all three panels.

When clicked, it must open a notification dropdown or dedicated notification page.

The notification interface must display:

- Notification title
- Short description
- Date and time
- Read/Unread status
- Relevant module or subject where applicable

Use a clean, professional, responsive design.

13.2 Unread Notification Badge

Display a small red notification badge beside the Notification Bell.

The badge must show the exact number of unread notifications for the currently logged-in user.

Examples:

- 1 unread notification → red badge showing 1
- 2 unread notifications → red badge showing 2
- 5 unread notifications → red badge showing 5

The count must be dynamically calculated from the MySQL database.

When there are zero unread notifications, hide the badge completely.

Do not display fake or hardcoded notification counts.

For very large counts, use a readable format such as 99+.

13.3 Read and Unread Functionality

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

13.4 Automatic Notifications

Generate notifications automatically when relevant academic events occur.

Student notifications:

- New assignment published for an allocated subject.
- Assignment due date approaching.
- New examination schedule published.
- New viva schedule published.
- New study material published.
- New subject-specific announcement.
- New college-wide announcement.
- Assignment completion verified by Faculty.

Faculty notifications:

- Student marks an assignment as completed and it awaits verification.
- New relevant academic announcement.
- Relevant academic schedule updates.

Admin notifications:

- Important system activities.
- Relevant academic management updates.
- Important user or administrative events.

Avoid sending irrelevant notifications to users.

Only notify students about subjects allocated to them.

Faculty notifications must be limited to relevant assigned subjects and permitted activities.

13.5 Notification Database

Create a new MySQL table named "notifications".

Suggested fields:

- id
- user_id
- title
- message
- notification_type
- related_record_id (nullable)
- is_read (default 0)
- created_at

Use a foreign key to the users table and appropriate indexes for efficient unread notification counting.

Ensure notifications are associated with the correct user.

Prevent duplicate notifications for the same event and recipient.

Use appropriate database transactions where necessary.

13.6 Notification Management

Provide:

- View All Notifications
- Unread Notifications
- Read Notifications
- Mark as Read
- Mark All as Read

Notifications should be displayed in newest-first order.

Use pagination or reasonable loading limits when notification history becomes large.

13.7 Important Rules

- Notification count must update after reading a notification.
- Notification data must persist in MySQL.
- Do not use fake notification records.
- Do not use only frontend JavaScript to maintain read/unread status.
- Implement all permissions on the PHP backend.
- Use AJAX/fetch where appropriate for smooth badge updates without unnecessary full-page reloads.
- Email notifications are optional; the in-app notification system is mandatory.
- Do not introduce WhatsApp messaging or OTP functionality.

Implement and test the notification system across all three panels.
