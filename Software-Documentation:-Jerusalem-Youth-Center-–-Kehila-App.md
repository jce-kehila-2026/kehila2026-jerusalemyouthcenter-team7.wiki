# Software Documentation: Jerusalem Youth Center – Kehila App

**External link status:** As of this submission, the final hosting link/publication has not yet been received from the organization — the organization's point of contact is currently unavailable (hospitalized). In coordination with the instructor, this document is submitted without the external link at this stage, and the link will be added to this Wiki page as soon as it is received.

---

## 1. Introduction

### Purpose
The application was developed for the Jerusalem Youth Center to provide a complete digital solution for the choir's day-to-day management: attendance tracking, event and calendar management, a music library, digital forms, internal messaging, and a motivational system for singers (leaderboard, achievements, and attendance streaks).

### Target Audience
- **Choir management staff (Admin and Super Admin)** — responsible for day-to-day operations: managing students, events, content, forms, and users. **Super Admin** is the senior of the two roles — in addition to all Admin permissions, only a Super Admin can create or delete other admin accounts (see section 4.2).
- **Choir members (Singers)** — end users who view events and materials, fill out forms, and communicate through the system.

---

## 2. System Requirements

### Hardware Requirements
No special hardware is required. A smartphone (iOS/Android) with an internet connection, or a computer with a browser for the Web version, is sufficient. Biometric authentication (Face ID / fingerprint) requires a device with a compatible biometric sensor.

### Software Requirements
- The app was built with React Native + Expo and supports three platforms: **iOS, Android, and Web**.
- Note: some features (such as SMS phone verification) are not available on the Web version, and the system displays an appropriate message to the user.
- Development languages: TypeScript and JavaScript.
- Backend infrastructure: Google Firebase (Firestore, Storage, Auth, Cloud Functions).

---

## 3. Installation Instructions

### Website / App Link
> To be updated later (see the note at the top of this document).

### Special Instructions — Running from Source (for technical staff)
```bash
git clone https://github.com/jce-kehila-2026/kehila2026-jerusalemyouthcenter-team7
cd kehila2026-jerusalemyouthcenter-team7
npm install
npx expo start
```
Environment requirements: Node.js version 18 or higher, Expo CLI, and the Expo Go app (for testing on a mobile device).

---

## 4. User Instructions

### 4.1 Step-by-Step Usage — System Administrator (Admin)

**Managing Students**
1. Open the "Singers" screen from the bottom navigation menu.
2. Search for a student by name, or filter by year group / voice type.
3. Can see the join requests by a floating button on the side of the page and can approve them or not. 
4. Seeing each students points and if he's online or offline and can communicate him by pressing the message button besides his name. 
5. Tapping a student opens their full profile — personal details, parent information, attendance history, and can change their assigned group.
6. Edit the student's details and save. 

**Managing Years and Voice Types**
1. Open the "Manage Years & Voice Types" screen.
2. Add a new group (year 4, year 5, .... )
3. Add a new voice type 
4. Add a new year only for the statistics page (2027, 2028, ...)

**Managing Events and Attendance**
1. On the "Events" screen, events (rehearsals/performances) can be created, edited, and deleted, including date, time, location, and group assignment.
2. To mark attendance: open an event → the Attendance screen → set each student's status (On Time / Late / Absent / School Trip / Sick) → save.

**Music Library**
1. On the "Library" screen, files (PDF, MP3, ZIP, images) can be uploaded or YouTube links added, assigned to a specific group or to all groups.

**Forms**
1. Create a new form via the "Forms" screen → "Create Form."
2. View all responses submitted for a form via the "Form Submissions" screen.

**Messages**
1. Sending messages to each student alone and get notifications from them.
2. Making groups so that the admin can send message to a group of students (e.g., make a group of year 1 students so the admin can send a message to all of them once instead of sending to each one)
3. React to a message with an emoji, send a forward message, reply to a specific message, delete a message and can send images and voice records.

**Notifications**

 The admin has a two sections notifications one for receiving notifications from messages and the other one for receiving notifications about student submitted a form.

**Managing Admin Accounts and Join Requests**
1. Adding/removing an admin account is done via the "Manage Admins" modal — **this action is available to Super Admin users only**: creating a new admin account (email + temporary password), or deleting an existing account.
2. Approving/rejecting join requests from new students — via the "Needs Attention" panel on the main dashboard, or via the dedicated join-requests modal (also available to a regular Admin). The admin reviews the applicant's details to confirm they are a genuine choir member: approving grants the student full access, while rejecting keeps the request out of the active roster.

**Leaderboard, Challenges, and Achievements**
1. On the "Manage Leaderboard" screen (3 tabs):
   - **Rankings** — view the ranking of all students.
   - **Challenges** — activate/deactivate existing challenges, set point values for each challenge, and add new challenges.
   - **Adjust** — manually award/deduct points for a specific student, and reset the leaderboard entirely.
2. Managing achievements (badges) via the dedicated modal: create/edit/delete badge types (emoji, title, color), and award/remove a badge from a specific student.

**Statistics**

The Statistics page provides real-time data visualizations and key metrics regarding singer demographics, program cohorts, attendance, and choir events. 

1. Interactive Filters
At the top of the dashboard, administrators can filter the entire dataset dynamically:
* **Join Year:** Filter statistics by specific intake calendar years (e.g., `2024`, `2025`, `2026`, or `All Years`).
* **Program Year (Cohort):** Filter by program progression level (e.g., `Year 1`, `Year 2`, `Year 3`, or `All Cohorts`).

2. Key Metric Cards
* **Total Students:** Displays the total count of singers based on the active filters.
* **Avg Attendance:** Tracks overall attendance rate (% present vs. absent across recorded events).
* **Female / Male Counters:** Highlights the numerical count and relative percentage breakdown of female and male singers.

3. Charts & Visualizations

- **Gender Split (Donut Chart)**
   * Shows the overall proportion and raw headcount of female vs. male singers.

- **By Cohort (Stacked Bar Charts)**
   * Displays the demographic breakdown (Female / Male distribution) within each individual Program Year.

- **Singers Per Join Year (Bar Chart)**
   * Illustrates recruitment trends over time by plotting total enrolled singers per calendar intake year.

- **Events Per Month (Bar Chart)**
   * Tracks choir activity levels by displaying the total number of scheduled events per month.

- **Attendance % By Year**
   * Displays year-over-year attendance trends.

### 4.2 Permissions Management
The system is based on **three roles**:
- **Super Admin** — all Admin permissions, plus: creating and deleting other admin accounts (via the "Manage Admins" screen).
- **Admin** — full operational management access: students, groups, content, forms, leaderboard, achievements, and approving/rejecting join requests — but without the ability to create/delete other admin accounts.
- **Singer (Student)** — limited access to viewing and personal actions only: events, library, forms, messages, personal profile.

The role is assigned to each user when their account is created, and stored in the `role` field of the user's document in the `users` collection in Firestore. **Changing permissions** (promoting a student to admin, or adding a new admin) can only be done by a Super Admin, via the "Manage Admins" screen in the system profile.

### 4.3 Step-by-Step Usage — Singers (Students)
1. **Sign up:** Signup screen → enter personal details → verify phone number via a one-time SMS code (OTP) → submit. (SMS verification is available only in the native app — iOS/Android — not on the Web version.) This creates a **join request** — the account is not fully active yet. An admin reviews the request to confirm the applicant is a genuine choir member, and either approves it (the student gains full access) or rejects it.
2. **Log in:** using a phone number and password.
3. **Singers:**only students with the same year and the same voice type can communicate and see parts of each others information.  
4. **Events and calendar:** the "Events" screen shows events relevant to the student's group, in list or calendar view.
5. **Music library:** view/listen to materials assigned to the student's group and to materials shared with everyone.
6. **Forms:** the "Pending Forms" screen shows forms not yet submitted; tapping a form opens the fill-in screen.
7. **Messages:** send and receive personal and group messages, including images, files, and voice records.
8. **Notifications** have a two sections notifications one for messages and one for events and forms. 
8. **Personal dashboard:** shows the attendance streak, leaderboard ranking, awarded achievements, and upcoming events.
9. **Forgot password:** "Forgot Password" screen — enter phone number → receive OTP code → set a new password, with no need to contact an admin.

---

## 5. FAQ and Troubleshooting

**A student is not receiving the SMS verification code (OTP)**
Make sure the phone number was entered in a valid Israeli format. The OTP service is only active in the native app — the Web version displays a message directing the user to download the app.

**A student is "locked" with a temporary password**
When an admin resets a student's password, on the next login the student will see a modal requiring them to set a new password before continuing to use the app.

**Biometric authentication is not working**
Make sure biometrics are set up and enabled at the device level (device settings), and that the permission was granted once via the profile screen. It can be disabled and reset via that same screen.

---

## 6. Support

Development team — Team 7, Jerusalem College of Engineering (JCE):

| Name | Area of Responsibility |
|---|---|
| Rania Shqerat | Events, attendance, calendar, and music library |
| Hadeel Shehadeh | Student management |
| Afnan Rabia | Signup and login (including OTP and password recovery) |
| Mahmoud Masri | Forms module |
| George Abu Said | Dashboard, notifications, messages, statistics, leaderboard, and achievements |

Organization contact: **[amer@jerusalemyouthchours.org]**