# ClassConnect – Smart Student Academic Hub

**An AI-Assisted Academic Management & Student Productivity Platform**

> **Project concept:** ClassConnect is a college-based academic platform that brings academic updates, assignments, deadlines, study planning, notes organization, practical and viva preparation, and study assistance together in one place.

## 1. Project Overview

**ClassConnect – Everything a Student Needs for Academic Life, in One Place.**

ClassConnect is designed for college students who need one organized place to manage their academic work. After logging in, a student can view their semester, subjects, assignments, practical work, viva preparation, examinations, study tasks, and college announcements.

For example, a student may have a PHP assignment due on Monday, a Python practical on Wednesday, a project review on Friday, and an examination the following week. Instead of searching through messages or remembering each task separately, the student can use the ClassConnect dashboard to view upcoming work and identify urgent tasks.

The initial target is a college group of approximately **80 or more students**. Student accounts can be created in advance by the Admin. Public self-registration is not required, so only students added by the Admin can access the system.

## 2. Main Objectives

- Provide students with one place to view academic information and updates.
- Help students organize assignments, practicals, viva preparation, and examinations.
- Help students plan study time and track their progress.
- Allow Faculty to share assignments, schedules, announcements, and study material.
- Allow the Admin to manage student accounts, faculty accounts, subjects, semesters, and academic events.
- Provide smart study support through rule-based features, with optional AI API integration where permitted.

## 3. User Modules

### A. Student Module

Students can use the following features after login:

| Feature | Purpose |
|---|---|
| Dashboard | View today's tasks and upcoming deadlines. |
| My Subjects | View subjects organized by semester. |
| Assignments | View assignment details, status, and due dates. |
| Practical Tracker | Track practical completion. |
| Viva Preparation | Practice subject-wise viva questions. |
| Study Planner | Organize daily study tasks. |
| Exam Countdown | See how much time remains before an examination. |
| Notes Organizer | Organize text-based notes by subject. |
| Academic Calendar | View important academic dates. |
| Progress Tracker | Review academic and study progress. |
| Study Assistant | Get study explanations and suggestions. |
| Focus Mode | Use a study-session timer. |

### B. Faculty Module

Faculty members can:

- Create and update assignments.
- Add assignment deadlines.
- Publish subject-wise announcements.
- Add practical and viva schedules.
- Add examination schedules.
- Share text-based study material, where file uploads are not allowed.
- View student task or submission status, if submission tracking is included.

### C. Admin Module

The Admin manages the overall system and can:

- Add students and faculty members.
- Create semesters and subjects.
- Assign subjects to students.
- Manage student and faculty accounts.
- Activate or deactivate accounts.
- Manage academic events and announcements.
- View dashboard statistics.

Student accounts are created by the Admin in advance. The system does not need public registration for outside users.

## 4. Smart and Distinctive Features

### Feature 1 – Smart Study Planner

The Study Planner suggests a study schedule using information such as:

- Pending assignments and their deadlines.
- Examination dates.
- Subject difficulty.
- The student's available study time.

**Example academic situation:**

- PHP Assignment – due in 2 days.
- Python Practical – due in 3 days.
- Cyber Security Exam – in 7 days.
- Available study time – 2 hours per day.

**Example suggested plan:**

| Day | Suggested Study Plan |
|---|---|
| Day 1 | PHP Assignment – 60 minutes; Cyber Security – 60 minutes. |
| Day 2 | Complete PHP Assignment – 60 minutes; Python – 60 minutes. |
| Day 3 | Python Practical Preparation – 90 minutes; Cyber Security – 30 minutes. |
| Day 4 | Cyber Security Revision – 120 minutes. |

**Planning logic:** Tasks with nearer deadlines receive higher priority. This feature can be implemented using a scheduling algorithm without an AI service. An AI service may optionally provide more personalized suggestions.

### Feature 2 – Text-Based Study Assistant

Students can enter a topic or question and request help in simple language.

Possible functions include:

- Explain a topic.
- Write a short summary.
- Provide viva questions.
- Explain difficult terms.
- Create multiple-choice questions.
- Provide quick revision points.
- Compare two topics.

**Example request:** “Explain DBMS Normalization in simple words and give 5 viva questions.”

An AI API may be connected if the college permits external API use. Any API key must be stored on the backend, not exposed in the browser. If an AI API is not available or permitted, the feature can use a topic-based question bank, templates, and rule-based responses. In that case, it should be described as a **Smart Study Assistant** or **Rule-Based Study Assistant**, not as a fully AI-powered assistant.

### Feature 3 – Viva Practice

Students select a subject and topic, then practise questions.

**Example:** Subject – Python; Topic – Inheritance.

Sample questions:

1. What is inheritance in Python?
2. What is the difference between a parent class and a child class?
3. What are the different types of inheritance?
4. What is multiple inheritance?
5. What is the purpose of the `super()` function?

For a basic version, students type an answer and the system compares it with expected keywords or model points. It can show a basic score and identify missing points. This is automated answer checking, not full AI evaluation. An AI API could optionally evaluate meaning and correctness in a more advanced version.

### Feature 4 – Smart Quiz Generator

Students choose a subject, topic, quiz type, number of questions, and time limit.

**Example quiz settings:**

- Subject: Cyber Security.
- Topic: Network Security.
- Quiz Type: MCQ.
- Questions: 10.
- Time: 10 minutes.

After the quiz, the system can show:

- Score and percentage.
- Correct and incorrect answers.
- Topics where the student needs more practice.
- An option to retry the quiz.

A question bank can power the basic version. An AI API may optionally generate new questions from a topic. Repeatedly incorrect topics can be listed as **Weak Topics**.

### Feature 5 – Deadline Risk Alert

The system categorizes academic tasks according to their due dates and completion status.

| Task | Example deadline | Status |
|---|---|---|
| PHP Assignment | Tomorrow | High Risk |
| Python Practical | In 3 days | Medium Risk |
| Project Documentation | In 10 days | Low Risk |

Suggested status logic:

- **Overdue:** The deadline has passed and the task is not completed.
- **High Risk:** The deadline is very close.
- **Medium Risk:** The deadline is approaching.
- **Upcoming:** There is sufficient time remaining.
- **Completed:** The task has been marked complete.

The dashboard should show the most urgent tasks first. This feature can be built using date and priority rules without AI.

### Feature 6 – Focus Mode / Study Timer

Students select a task and use a timer for a focused study session.

A possible Pomodoro-style cycle is 25 minutes of study followed by a 5-minute break.

Possible controls and reports:

- Start, pause, resume, and stop.
- Study-session history.
- Daily focus time.
- Weekly focus time.

Study sessions can be stored so students can review how much time they spent studying.

### Feature 7 – Academic Doubt Board

Students can post academic questions and help one another.

Possible functions:

- Create a question using text.
- Select a subject.
- Post answers and replies.
- Mark an answer as helpful.
- Search questions.
- Sort by latest or unanswered.

This can reduce repeated questions when another student has already posted a useful answer.

### Feature 8 – Personal Academic Progress

The dashboard can summarize a student's academic activity and progress.

**Example progress summary:**

| Category | Example progress |
|---|---:|
| Assignments | 80% |
| Practicals | 75% |
| Viva Practice | 60% |
| Study Sessions | 90% |

Students can review this week versus last week, completed and pending tasks, focus hours, and quiz scores. Charts can be used to display progress over time. The percentages above are illustrative examples, not actual student results.

## 5. Suggested Dashboard Layout

The Student Dashboard can include:

- Welcome message with the student's name.
- Today's Tasks.
- Upcoming Deadlines.
- Exam Countdown.
- Study Progress.
- Urgent task alerts.
- Shortcuts to subjects, assignments, notes, and study tools.

## 6. Recommended Core Features for the First Version

To keep the project achievable, the first version can prioritize:

1. Student, Faculty, and Admin login with role-based access.
2. Admin-managed student and faculty accounts.
3. Semester and subject management.
4. Assignments, deadlines, and announcements.
5. Student dashboard and deadline alerts.
6. Basic study planner.
7. Viva question bank and MCQ quiz.
8. Focus timer and progress summary.

The Study Assistant can be added with an AI API only if permitted; otherwise, use rule-based or template-based responses and label it accurately.

## 7. Feature Complexity (Approximate)

| Feature | Approach | Estimated difficulty |
|---|---|---|
| Smart Study Planner | Priority and scheduling algorithm | Easy–Medium |
| Study Assistant | AI API optional; rule-based alternative | Medium |
| Viva Practice | Question bank and keyword checking; AI optional | Medium |
| Deadline Risk Alert | Date and priority rules | Easy |
| Smart Quiz and Weak Topics | Question bank and score tracking; AI optional | Medium |
| Focus Mode | Timer and session records | Easy–Medium |
| Academic Doubt Board | Questions, replies, and search | Medium |
| Academic Progress | Statistics and charts | Medium |

## 8. Project Summary

**ClassConnect – Smart Academic & Study Assistant for College Students** is a student-focused academic management and productivity platform. It brings college announcements, assignments, deadlines, practical and viva preparation, study planning, quizzes, notes, and progress tracking into one system.

Its main purpose is to help students organize academic responsibilities, prepare consistently, and understand their study progress. Smart features can be implemented using algorithms and predefined question banks, while AI API integration remains optional and depends on college permission.

## 9. Image References and Screenshots

Add approved dashboard and feature screenshots to an `images` folder in this repository. Once uploaded, images can be displayed in this document using relative paths, for example:

```markdown
![ClassConnect Student Dashboard](images/student-dashboard.png)
![ClassConnect Study Planner](images/study-planner.png)
![ClassConnect Quiz Screen](images/quiz-screen.png)
```

Use image files that you have permission to use. External inspiration links can be listed separately as references, but uploading the actual image files to this repository is more reliable than depending on temporary image URLs.
