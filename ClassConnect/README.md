Class Connect -- Student Academic Hub System
Complete Master Prompt for BCA Semester 6 College Internship Project
Act as a senior PHP and MySQL web application developer, database designer, and UI/UX designer. Help me design and develop a complete, realistic, student-focused academic management web application named Class Connect -- Student Academic Hub System.
Build the project according to every requirement below. Do not silently add excluded features or change the agreed workflow. If an important detail is genuinely missing, ask before making a major assumption.
1. Project Overview
Project name: Class Connect -- Student Academic Hub System
Purpose: A college-focused web application that helps students access subject information, assignments, study material, examination schedules, academic events, and assignment-based academic progress from one place.
Intended users / panels: 1. Student 2. Faculty 3. Admin
Only registered college users should access the system. Admin manages users, academic structure, and subject allocations. Faculty manages academic content only for subjects assigned to them. Students can access only the subjects and academic information allocated to them.
Technology stack
Front end: HTML5, CSS3, JavaScript
Back end: Core PHP using procedural PHP
Database: MySQL
Database administration: phpMyAdmin
Local development environment: XAMPP
Use standard PHP, HTML, CSS, and JavaScript.
Do not use Laravel, React, Angular, Vue, Node.js, or other frameworks unless I explicitly approve a change.
The initial development should focus on the application itself. Do not make multi-PC LAN deployment or hosting the current task unless I specifically ask for it later.
2. Global Rules and Restrictions
These requirements apply throughout the project:
Do not build an attendance management system.
Do not add attendance marking, attendance percentage, attendance reports, or attendance dashboards.
Do not add a practical tracker, practical completion status, practical attendance, practical progress report, or practical schedule.
Do not add a student lab schedule or PC allocation management.
Do not add a personal notes organizer, focus mode, Pomodoro timer, or complicated daily study planner.
Do not add an AI study assistant, chatbot, AI-generated answers, or AI-generated study content.
Do not add photo/image upload features.
Do not add assignment file uploads, attachments, file previews, or document submission.
Do not add maps.
Do not add OTP sharing.
Do not add WhatsApp messaging or WhatsApp-number messaging.
Email communication is allowed if needed, but do not make it a required feature without asking.
Do not create fake dashboard statistics, fake assignments, fake exams, fake events, or hardcoded sample content in the final application.
Do not create buttons that do nothing. Every visible action must work or be clearly disabled with an explanation.
Do not duplicate the same data in multiple places when it can be derived from one source.
Do not hardcode semester, subject, student, faculty, assignment, exam, or report data.
Keep the application practical, realistic, understandable, and achievable for a BCA college project.
3. Student Panel
After a successful login, a student should land on the Student Dashboard.
Student sidebar structure
Dashboard
My Subjects
Assignments
All
Pending
Completed
Overdue
Study Hub
Important Questions
Viva Questions
Important Notes
Important Topics
Examination
Exam Countdown
Exam Timetable
Academic Calendar
Academic Progress Report
Logout
3.1 Student Dashboard
Show useful, real database-driven information:
Today's Tasks, derived from relevant published academic records and upcoming deadlines.
Upcoming Assignments, prominently displayed with assignment title, subject, assigned date, and due date.
Upcoming Exams, but only when an Admin or authorized Faculty member has published the exam schedule.
Assignment Progress Summary, based only on the student's actual assignment records.
Dashboard rules: - Pending Assignments should be accessed through the Assignments menu and its filters. Do not create a separate large Pending Assignments dashboard section. - Do not show attendance summaries or attendance metrics. - Do not show practical pending metrics. - Never show unpublished or invented exams, assignments, tasks, or statistics. - Show a useful empty state when there is no upcoming academic activity.
3.2 My Subjects
Show only subjects allocated to the logged-in student's semester and academic year.
For each subject, show: - Subject name - Subject code - Semester - Academic year - Assigned Faculty, where available
The subject detail page should provide links or sections for: - Assignments for that subject - Study Hub material for that subject - Practical Requirements, only if Faculty has published requirements
Subject names and mappings must be managed by Admin. Do not hardcode them.
3.3 Assignments
Students must see only assignments belonging to their allocated subjects.
Assignment list
Show: - Assignment title - Subject - Assigned date - Due date - Current status
Provide filters: - All - Pending - Completed - Overdue
Assignment details
When a student opens an assignment, show: - Title - Subject - Description / questions / instructions - Assigned date - Due date - Status
Completion and verification workflow
A student can mark an assignment as completed.
Faculty must verify the student's completion before it becomes officially Completed.
If a student marks it complete but Faculty has not verified it, show a clear state such as Awaiting Verification. Do not count it as officially completed.
Faculty can verify completion or leave it unverified.
Status logic
Pending: Due date has not passed and the assignment is not verified as complete.
Completed: Faculty has verified the student's completion.
Overdue: Due date has passed and the assignment is not verified as complete.
Awaiting Verification: Student has marked the assignment complete, but Faculty has not yet verified it. Display this as a verification state; do not count it as Completed.
Assignment progress percentage: (Number of Faculty-verified completed assignments / Total assignments assigned to the student) × 100
Handle zero assignments safely; do not divide by zero.
No assignment file or photo upload is allowed. A simple text-only response may be considered only if genuinely required, but it is not mandatory.
3.4 Study Hub
Create one unified Study Hub module. Do not create four duplicated systems.
Categories: - Important Questions - Viva Questions - Important Notes - Important Topics
Each material record should support: - Subject - Category or categories - Topic - Title / question - Answer / description / notes content - Publishing Faculty - Publish date - Publication status
Student capabilities: - Browse material for allocated subjects only. - Search by title, topic, or content where appropriate. - Filter by subject and category. - Open and read published material.
Faculty manually creates and publishes this content. Do not generate answers using AI. The same material should be assignable to multiple categories through a mapping table instead of duplicating its content.
3.5 Examination
Provide two views of the same published exam records:
Exam Countdown
Dynamically find the next upcoming published exam.
Calculate the number of days remaining using the current date.
Show exam name, subject, date, and time.
Do not show countdowns for unpublished or past exams as upcoming.
Exam Timetable
Show published exam records with: - Exam name - Subject - Exam date - Start time - End time, if available
Do not create a separate duplicate exam data source for countdown and timetable.
3.6 Academic Calendar
Show: - College holidays - College events - Other academic events - Assignment deadlines, derived automatically from assignment records - Exam dates, derived automatically from exam schedule records - Viva dates, derived automatically from viva schedule records
Important: - Do not ask users to enter assignment or exam dates again in the calendar. - Calendar entries for assignments, exams, and vivas must be generated from their original records. - When an original assignment, exam, or viva date changes, the calendar should reflect the change automatically. - Provide useful category filters. - Clearly distinguish college events, holidays, assignments, exams, and vivas.
3.7 Academic Progress Report
This is an assignment-based report only. It is not an overall academic score.
Show: - Total assignments assigned - Faculty-verified completed assignments - Pending assignments - Overdue assignments - Completion percentage
Allow filtering or viewing by: - Subject - Semester - Academic year
All figures must be calculated from actual database records. Do not hardcode values.
Do not include attendance, practical progress, focus time, or personal planner metrics.
4. Faculty Panel
Faculty can manage only the subjects and students assigned to them by Admin.
Faculty sidebar structure
Dashboard
My Subjects
Assignment Management
Create Assignment
Published Assignments
Drafts
Assignment Tracking
Pending Verification
Study Material Management
Important Questions
Viva Questions
Important Notes
Important Topics
Academic Schedule
Examination Schedule
Viva Schedule
Practical Requirements
Announcements
Logout
4.1 Faculty Dashboard
Show real, database-driven information: - Assigned subjects - Students in assigned subjects - Published assignments - Draft assignments - Pending completion verifications - Upcoming examination and viva schedules - Recent relevant announcements
Only show data related to the logged-in Faculty member's assigned subjects.
4.2 My Subjects
Show the subjects assigned to the logged-in Faculty member by Admin, including subject code, semester, and academic year where appropriate.
Faculty must not access or manage subjects that are not assigned to them.
4.3 Assignment Management
Faculty can: - Create assignments - Save assignments as drafts - Edit drafts - Publish assignments - Close assignments - View published assignments - Track student completion - Verify student completion
Assignment fields: - Subject - Title - Description / questions / instructions - Assigned date - Due date - Status: Draft, Published, or Closed
When an assignment is published, make it visible to eligible students allocated to that subject and academic year.
Assignment tracking should show: - Student name - Assignment status - Due date - Student completion mark, if any - Verification status
Faculty can verify a student's completion. Do not permit Faculty to manage students outside their assigned subjects.
No file uploads or photo uploads.
4.4 Study Material Management
Use one unified content-management module with categories: - Important Questions - Viva Questions - Important Notes - Important Topics
Material fields: - Assigned subject - Category or categories - Topic - Title / question - Answer / description / content - Draft or Published status
Faculty can: - Create material - Save as draft - Publish - Edit - Archive
Allow one content item to map to multiple categories without duplicating its text.
4.5 Academic Schedule
Examination Schedule
Faculty or another explicitly authorized role can create and manage exam schedule records for permitted subjects.
Fields: - Exam name - Subject - Exam date - Start time - Optional end time - Publication status
Viva Schedule
Fields: - Subject - Topic / title - Viva date - Optional viva time - Publication status
Published schedules must appear in the appropriate Student Examination views and Academic Calendar.
A viva may be scheduled with a date only; time can be optional.
Apply authorization checks so Faculty can only manage schedules for subjects assigned to them. If exam schedule creation is intended to be Admin-only in a particular college workflow, make that permission configurable or ask before implementing.
4.6 Practical Requirements
Keep this module very simple. It is only for communicating the number of practical programs required for a subject.
Faculty can specify: - Subject - Total number of required programs - Optional description
Example: - Python: 5 programs - Java: 7 programs
Students can view these requirements inside the relevant subject page.
Do not add practical tracking, practical completion status, practical attendance, practical schedules, practical progress reports, or practical dashboard metrics.
4.7 Announcements
Faculty can publish subject-specific announcements.
Fields: - Assigned subject - Title - Description - Publish date - Status
Only students allocated to that subject should see the announcement. Faculty must only publish announcements for subjects assigned to them.
5. Admin Panel
Admin controls the academic structure, user accounts, subject allocation, college-wide events, reports, and activity logs.
Admin sidebar structure
Dashboard
User Management
Students
Faculty
Academic Management
Semesters
Subjects
Academic Years
Subject Allocation
Student-Subject Mapping
Faculty-Subject Mapping
Academic Records
Assignments
Assignment Progress
Events & Announcements
College Events
Holidays
Announcements
Reports
Student Reports
Faculty Reports
Assignment Reports
Activity Logs
Logout
5.1 Admin Dashboard
Show dynamic statistics from the database: - Active students - Active Faculty - Active subjects - Semesters - Assignments - Announcements - Upcoming academic events
All values must come from real database queries. When a user or record is added, updated, activated, or deactivated, the dashboard should show updated values after reload or an appropriate AJAX refresh.
Do not use hardcoded statistics.
5.2 User Management
Admin can: - Add students - Edit student details - View student details - Activate or deactivate student accounts - Add Faculty - Edit Faculty details - View Faculty details - Activate or deactivate Faculty accounts
For students, assign: - Semester - Academic year
Use safe deactivation rather than deleting users who have related academic records.
5.3 Academic Management
Semesters
Admin can add, edit, activate, and deactivate semesters.
Subjects
Admin can add, edit, activate, and deactivate subjects.
Subject fields should include: - Subject name - Subject code - Semester mapping - Status
Academic Years
Admin can manage academic years, including: - Academic year name - Start date - End date - Current/active status
Prevent invalid or conflicting academic year settings.
5.4 Subject Allocation
Provide: - Student-Subject Mapping - Faculty-Subject Mapping
Rules: - Allocate students to appropriate subjects for their semester and academic year. - Allocate Faculty to the subjects they teach. - Prevent duplicate mappings. - Only mapped Faculty can manage a subject. - Only allocated students can view that subject's assignments, study material, announcements, and requirements. - Check academic year as part of allocation and authorization logic.
5.5 Academic Records
Provide an Admin overview of: - Assignments - Assignment progress - Assignment verification status
Do not include attendance records or attendance reports.
5.6 Events & Announcements
Admin can publish: - College events - College holidays - General academic events - College-wide announcements
Suggested fields: - Title - Description - Category - Date - Optional start time - Optional end time - Publication status
College-wide announcements should be distinguishable from Faculty subject-specific announcements.
Academic Calendar should read these records automatically.
5.7 Reports
Provide: - Student Reports - Faculty Reports - Assignment Reports
Useful filters: - Subject - Semester - Academic year - Date range - Status, where relevant
Reports should be generated from actual database records. PDF export may be included if practical and reliable.
Do not include attendance reports or practical progress reports.
5.8 Activity Logs
Record important Admin actions such as: - User creation or updates - User activation/deactivation - Subject creation or updates - Semester and academic year changes - Student/Faculty subject allocation changes - Academic schedule changes - College event and announcement publication changes
Store the acting user's ID, action, description, and timestamp.
6. Database Design
Create a normalized MySQL database named:
classconnect
Use InnoDB, appropriate data types, primary keys, foreign keys, indexes, and unique constraints. Use utf8mb4 character encoding.
The following is the recommended starting schema. Add supporting tables or columns only when required by the agreed functionality. Avoid redundant tables and duplicated data.
6.1 Recommended tables
users
Suggested columns: - id - name - email - password - role (admin, faculty, student) - status (active, inactive) - created_at - updated_at
Email should be unique. Store password hashes only, never plain-text passwords.
students
id
user_id
student_code
semester_id
academic_year_id
Use a unique student code and a unique user relationship.
faculty
id
user_id
faculty_code
department
Use a unique faculty code and a unique user relationship.
semesters
id
semester_name
status
created_at
updated_at
academic_years
id
year_name
start_date
end_date
status
created_at
updated_at
subjects
id
subject_name
subject_code
semester_id
status
created_at
updated_at
Use a unique subject code.
student_subjects
id
student_id
subject_id
academic_year_id
created_at
Prevent duplicate student-subject-year mappings.
faculty_subjects
id
faculty_id
subject_id
academic_year_id
created_at
Prevent duplicate faculty-subject-year mappings.
assignments
id
subject_id
faculty_id
title
description
assigned_date
due_date
status (draft, published, closed)
created_at
updated_at
Validate that due date is not earlier than assigned date unless an explicitly approved exception exists.
student_assignments
id
assignment_id
student_id
completion_status
verification_status
student_marked_at
verified_by
verified_at
created_at
updated_at
Use a unique constraint on assignment_id + student_id. This table stores each eligible student's assignment state and Faculty verification.
study_materials
id
subject_id
faculty_id
topic
title
content
status (draft, published, archived)
created_at
updated_at
material_categories
id
category_name
Seed the four agreed categories: - Important Questions - Viva Questions - Important Notes - Important Topics
study_material_category_map
id
material_id
category_id
Prevent duplicate material-category mappings.
exam_schedules
id
subject_id
faculty_id or admin_id, according to the authorized publishing workflow
exam_name
exam_date
start_time
end_time
status (draft, published, cancelled)
created_at
updated_at
viva_schedules
id
subject_id
faculty_id
title
viva_date
viva_time (nullable)
status (draft, published, cancelled)
created_at
updated_at
practical_requirements
id
subject_id
faculty_id
required_program_count
description
created_at
updated_at
announcements
id
created_by
subject_id (nullable for college-wide announcements)
title
description
publish_date
status
created_at
updated_at
academic_events
id
created_by
title
description
event_category
event_date
start_time (nullable)
end_time (nullable)
status
created_at
updated_at
Use this table for college events, holidays, and other manually managed academic events. Do not copy assignment, exam, or viva records into it.
activity_logs
id
user_id
action
description
created_at
6.2 Database implementation requirements
Add all necessary primary keys and foreign keys.
Add indexes to frequently filtered or joined columns.
Add unique constraints to prevent duplicate user emails, student codes, faculty codes, subject codes, allocations, assignment-student records, and category mappings.
Use transactions for multi-step operations where appropriate.
Use safe foreign-key deletion rules. Prefer deactivation or archiving where historical records must remain.
Provide a complete SQL file that creates the database, tables, indexes, constraints, and required category seed data.
Explain relationships between the tables.
Ensure the schema supports the three role-based panels and all agreed workflows.
7. Authentication, Authorization, and Security
Implement a secure login system for Admin, Faculty, and Student.
Requirements: - Use password_hash() when creating or changing passwords. - Use password_verify() during login. - Use PHP sessions securely. - Regenerate session ID after successful login. - Implement role-based access control on the server side. - Protect every page and action against unauthorized access. - A user must not access another user's private records by changing a URL or record ID. - Faculty must be restricted to their assigned subjects. - Students must be restricted to their own records and allocated subjects. - Admin-only actions must be protected. - Use prepared statements for every database query that includes user input. - Validate and sanitize input appropriately. - Escape output to reduce cross-site scripting risks. - Use CSRF protection for important state-changing forms. - Validate dates, times, IDs, status values, and required fields on the server. - Prevent duplicate submissions and duplicate mappings. - Use safe logout that destroys the session. - Show helpful validation, success, and error messages without exposing sensitive server or database details. - Never store passwords in plain text. - Do not rely only on hiding buttons in the UI; enforce permissions in PHP.
8. UI/UX and Design Requirements
Create a clean, modern, professional, college-oriented interface.
Use a consistent design system across all three panels: - Sidebar navigation - Top navigation/header - Dashboard cards - Tables - Forms - Search and filters - Status labels - Confirmation messages - Empty states - Error and success messages
Design guidelines: - Make the interface responsive for desktop, tablet, and mobile. - Keep navigation clear and easy for students and Faculty. - Use readable typography and consistent spacing. - Use a restrained, professional color palette. - Make tables usable on smaller screens. - Use clear labels for Pending, Completed, Overdue, Awaiting Verification, Draft, Published, Closed, and Archived states. - Use confirmation dialogs for important actions such as deactivation, closing assignments, or archiving. - Provide pagination where lists can become long. - Provide search and relevant filters. - Show useful empty states when there is no data. - Do not display fake charts or placeholder statistics. - Do not add decorative features that make the project harder to understand or maintain.
9. Dynamic Data and Business Logic
All pages must use real MySQL data.
Examples: - Dashboard cards must be calculated from the database. - Student subjects must come from subject allocations. - Student assignment lists must come from published assignments for allocated subjects. - Assignment status must follow the defined due-date and verification rules. - Assignment progress must count only Faculty-verified completions. - Study Hub must show only published content for allocated subjects. - Examination views must use published exam schedule records. - Academic Calendar must combine manually managed academic events with dates derived from assignments, exams, and vivas. - Reports must use actual database records and filters. - Faculty dashboards must be restricted to their assigned subjects. - Admin dashboards must use real counts.
Do not hardcode dynamic values in PHP, HTML, or JavaScript.
Use AJAX only where it genuinely improves the experience. The application must remain understandable and functional without unnecessary complexity.
10. Suggested Project Folder Structure
Create a clear and maintainable folder structure. A suggested structure is:
ClassConnect/
│
├── index.php
├── login.php
├── logout.php
├── config/
│   └── database.php
│
├── includes/
│   ├── auth.php
│   ├── functions.php
│   ├── header.php
│   ├── footer.php
│   ├── sidebar.php
│   └── messages.php
│
├── admin/
│   ├── dashboard.php
│   ├── users/
│   ├── academic/
│   ├── allocations/
│   ├── records/
│   ├── events/
│   ├── reports/
│   └── activity-logs/
│
├── faculty/
│   ├── dashboard.php
│   ├── subjects/
│   ├── assignments/
│   ├── study-materials/
│   ├── schedules/
│   ├── practical-requirements/
│   └── announcements/
│
├── student/
│   ├── dashboard.php
│   ├── subjects/
│   ├── assignments/
│   ├── study-hub/
│   ├── examination/
│   ├── calendar/
│   └── progress-report/
│
├── assets/
│   ├── css/
│   ├── js/
│   └── icons/
│
├── database/
│   └── classconnect.sql
│
└── README.md
You may improve the folder structure if needed, but keep it organized and suitable for a procedural PHP project. Do not create unnecessary folders or files.
11. Development Phases
Develop the application in manageable phases. Do not generate a huge, incomplete code dump.
Phase 1: Planning and database
Confirm requirements.
Finalize database relationships.
Create classconnect.sql.
Explain how to import it through phpMyAdmin.
Phase 2: Project setup and authentication
Create folder structure.
Create database connection.
Create login and logout.
Add role-based redirection and access protection.
Phase 3: Admin panel
Dashboard
User management
Academic management
Subject allocation
Academic records
Events and announcements
Reports
Activity logs
Phase 4: Faculty panel
Dashboard
My Subjects
Assignment management and verification
Study Material Management
Examination and Viva schedules
Practical Requirements
Announcements
Phase 5: Student panel
Dashboard
My Subjects
Assignments and status filters
Study Hub
Examination
Academic Calendar
Academic Progress Report
Phase 6: Integration and testing
Verify role permissions.
Verify subject allocation rules.
Verify assignment status and verification workflow.
Verify calendar-derived dates.
Verify reports and dashboard calculations.
Test invalid inputs and duplicate records.
Test responsive layouts.
Fix errors before moving to the next phase.
Work phase by phase. After completing a phase, explain what has been created and how to test it before proceeding.
12. Expected Deliverables
Provide: 1. Complete project source code. 2. Complete MySQL SQL file. 3. Clear folder and file structure. 4. Database connection configuration instructions. 5. XAMPP setup and local installation instructions. 6. Login and role-permission explanation. 7. Test cases for Admin, Faculty, and Student. 8. Sample development-only test accounts, if needed, with clear instructions to change or remove them before real use. 9. Explanation of important database relationships and workflows. 10. Troubleshooting guidance for common PHP/MySQL errors.
Do not claim a feature is complete unless its database logic, server-side validation, permissions, and UI workflow are implemented and tested.
13. Final Instructions
Build Class Connect -- Student Academic Hub System exactly around the agreed requirements.
Priorities: 1. Correct functionality 2. Secure role-based access 3. Correct database relationships 4. Dynamic and accurate academic information 5. Simple, professional, responsive interface 6. Maintainable procedural PHP code 7. Easy testing and installation
Do not add attendance, AI, photo/file uploads, maps, WhatsApp messaging, practical tracking, lab schedules, PC allocation, personal notes, focus tools, or other excluded features unless I explicitly request a change.
Before beginning implementation, review this complete specification and identify any genuine conflicts or missing decisions. Ask concise clarification questions only when necessary. Otherwise, proceed with the first development phase.
