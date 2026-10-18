# PlanPilot Android Mobile Application Project Outline
### Prepared by Devon Moore
### Course: Mobile Application Development COM-437-OL01
### Instructor: Dr. Marwan Omar
### Date: October 18, 2026

# PlanPilot — Android Mobile Application

## Project Overview

Welcome to the PlanPilot project Wiki!

PlanPilot is an Android mobile application designed to help students organize their academic responsibilities, manage assignments, and stay informed about upcoming deadlines.

This Wiki documents the application's purpose, technical design, planned functionality, and user interface wireframes.

---

## 1. Project Description

PlanPilot is a student productivity application that provides a centralized location for managing courses, assignments, and academic deadlines.

The application is designed for high school and college students who need a convenient way to stay organized throughout the school year.

### Project Objectives

- Create a simple, user-friendly Android application.

- Allow students to organize assignments by course.

- Help users prioritize assignments based on deadlines.

- Provide a dashboard displaying upcoming work.

- Allow students to track completed assignments.

- Support reminders for approaching deadlines.

### Development Platform

- Operating System: Android

- Development Environment: Android Studio

- Programming Language: Kotlin

- User Interface: XML layouts

- Database: Room (SQLite)

- Version Control: Git and GitHub

The overall goal is to provide students with an easy-to-use academic planning tool.

---

## 2. Problem Addressing

### The Problem

Students often struggle to manage assignments and deadlines because academic information is spread across multiple platforms.

Assignments may be announced through online learning systems, emails, classroom discussions, and course syllabi.

Managing information from several sources can lead to:

- Forgotten assignments

- Missed deadlines

- Poor time management

- Difficulty prioritizing coursework

- Increased academic stress

### The Proposed Solution

PlanPilot addresses these challenges by providing one application where students can organize their academic responsibilities.

Students will be able to enter assignments, assign due dates, select priority levels, and monitor their progress.

The dashboard will display upcoming deadlines, helping students identify which assignments require immediate attention.

The application is intended to reduce the time spent searching for assignment information and make academic planning more manageable.

---

## 3. Front/Back End Support

### Front-End Development

The front end represents the portion of PlanPilot that students will interact with.

The application is planned to be developed using Kotlin and XML layouts within Android Studio.

The interface will include the following screens:

1. Dashboard — Displays upcoming assignments and deadlines.

2. Courses — Allows students to organize their classes.

3. Assignments — Displays active and completed assignments.

4. Add/Edit Assignment — Allows users to enter or update assignment information.

5. Assignment Details — Displays information about an individual assignment.

The interface will emphasize simple navigation, readable text, organized layouts, and clearly labeled buttons.

### Back-End Development

The back end will manage the application's stored information.

PlanPilot is designed to use a local Room database to store course and assignment records.

### Course Information

- Course ID

- Course Name

- Instructor

- Color Label

### Assignment Information

- Assignment ID

- Course ID

- Assignment Title

- Due Date

- Priority Level

- Notes

- Completion Status

The Room database will allow users to save and retrieve information without requiring an internet connection.

Android notification services are also planned to provide assignment reminders.

Future enhancements may include cloud synchronization, online backups, and user account functionality.

---

## 4. Functionality

PlanPilot is designed to provide the following features.

### Course Management

Students will be able to:

- Add new courses.

- Edit existing course information.

- Delete courses that are no longer needed.

- View assignments associated with each course.

### Assignment Management

Students will be able to:

- Create new assignments.

- Enter assignment titles and due dates.

- Select the associated course.

- Assign low, medium, or high priority.

- Add optional notes.

- Edit or delete existing assignments.

### Deadline Tracking

The application will provide:

- A dashboard displaying upcoming assignments.

- Assignment lists organized by due date.

- Indicators for overdue assignments.

- Priority labels to identify important work.

### Completion Tracking

Students will be able to mark assignments as completed.

Completed assignments will be visually separated from assignments that still require attention.

### Data Storage and Validation

PlanPilot will save assignment information locally so it remains available when the application is closed.

Required-field validation will help prevent users from saving incomplete assignment records.

### Notifications

Reminder notifications are planned to alert students about approaching deadlines.

These features represent the intended application functionality and remain subject to implementation and testing.

---

## 5. Design (Wireframes)

PlanPilot's interface is designed to be simple, organized, and easy to navigate.

The following wireframes illustrate the proposed layout of the application's main screens.

### Wireframe 1 — Dashboard

The dashboard will provide an overview of upcoming assignments and their priority levels.

```text

+--------------------------------+

|           PLANPILOT            |

+--------------------------------+

| Today | Upcoming | Completed   |

|                                |

| UPCOMING ASSIGNMENTS           |

|                                |

| Database Quiz                  |

| Due: Sep 3        HIGH         |

|                                |

| Web Design Project             |

| Due: Sep 5        MEDIUM       |

|                                |

| Android Outline                |

| Due: Sep 7        LOW          |

|                                |

|     [+ ADD ASSIGNMENT]         |

|                                |

| Home    Courses    Assignments |

+--------------------------------+

```

### Wireframe 2 — Add Assignment

This screen will allow students to create assignments and enter the required information.

```text

+--------------------------------+

|        ADD ASSIGNMENT          |

+--------------------------------+

|                                |

| Assignment Title:              |

| __________________________     |

|                                |

| Course:                        |

| [ Select Course       v ]      |

|                                |

| Due Date:                      |

| [ MM / DD / YYYY ]             |

|                                |

| Priority:                      |

| [Low] [Medium] [High]          |

|                                |

| Notes:                         |

| __________________________     |

|                                |

|      [SAVE ASSIGNMENT]         |

|                                |

|          [CANCEL]              |

+--------------------------------+

```

### Wireframe 3 — Assignment List

The assignment list will display assignments and allow users to review their completion status.

```text

+--------------------------------+

|          ASSIGNMENTS           |

+--------------------------------+

| [ Search Assignments... ]      |

|                                |

| [ ] Android Project            |

|     Sep 7        HIGH          |

|                                |

| [ ] Database Quiz              |

|     Sep 3        MEDIUM        |

|                                |

| [x] Chapter Questions          |

|     Aug 30       DONE          |

|                                |

| [Filter] [Sort by Due Date]    |

|                                |

|           [+ ADD]              |

|                                |

| Home    Courses    Assignments |

+--------------------------------+

```

### Wireframe 4 — Assignment Details

The assignment details screen will allow students to review, update, or complete an assignment.

```text

+--------------------------------+

|       ASSIGNMENT DETAILS       |

+--------------------------------+

|                                |

| Android Project Outline        |

|                                |

| Course:                        |

| Mobile App Development         |

|                                |

| Due Date: Sep 7                |

|                                |

| Priority: High                 |

|                                |

| Notes:                         |

| Finish outline and update      |

| GitHub README.                 |

|                                |

|       [MARK COMPLETE]          |

|                                |

|       [EDIT] [DELETE]          |

+--------------------------------+

```

### Design Considerations

The application will emphasize:

- Clear and consistent navigation.

- Readable assignment information.

- Simple forms for entering information.

- Visual indicators for assignment priority.

- Easy access to upcoming deadlines.

- A straightforward process for marking assignments complete.

The wireframes represent the proposed application design. Actual screens may change during development and testing.

---

## Project Status

PlanPilot is documented as an Android application project with planned course management, assignment tracking, local database storage, and deadline notifications.

Implementation and testing results will be documented as development progresses.

## Project Documentation

For additional project information, visit the main repository:

[PlanPilot GitHub Repository](https://github.com/devmoore757/Devonmoore)

[Project README](https://github.com/devmoore757/Devonmoore/blob/main/README.md)

---

PlanPilot — Helping Students Stay Organized, One Assignment at a Time.

