### Functional Requirements

**Authentication & Roles**
- The system shall support three user roles: Singer, Admin, and Super Admin.
- The system shall allow a singer to sign up independently, verified by a one-time SMS code (OTP).
- The system shall allow admins to log in with email and password.
- The system shall allow self-service password recovery for singers (phone number → OTP → new password), without admin involvement.
- The system shall support biometric login (Face ID / fingerprint) after a one-time enrolment step.
- The system shall force a password change when an admin resets a singer's password.

**Student Management**
- The system shall allow an admin to view, search (by name), and filter (by year group / voice type) the list of singers.
- The system shall allow an admin to view and edit a singer's full profile, including contact and parent information and attendance history.
- The system shall allow an admin to add, edit, and delete year groups and voice types, while protecting default groups/voice types from deletion.
- The system shall allow a super admin to create and delete other admin accounts.
- The system shall allow an admin to approve or reject singer join requests.

**Events & Attendance**
- The system shall allow an admin to create, edit, and delete events (title, date, time, location, group).
- The system shall allow singers to view events relevant to their year group, in list or calendar view.
- The system shall allow an admin to mark and save attendance per event (On Time / Late / Absent / School Trip / Sick).

**Music Library**
- The system shall allow an admin to upload files (PDF, MP3, ZIP, images) and add YouTube links, assigned to a specific group or to all groups.
- The system shall restrict a singer's library view to their own group's materials plus shared materials.

**Forms**
- The system shall allow an admin to create, edit, and delete dynamic forms.
- The system shall allow an admin to view all submissions for a given form.
- The system shall show each singer a list of forms assigned to them that are not yet submitted.

**Messaging & Notifications**
- The system shall support real-time direct messages and group chats, including text, images, files, and voice notes.
- The system shall support message reactions, quoted replies, and forwarding.
- The system shall allow an admin to create and manage group chats.
- The system shall notify users in real time of relevant events, forms, and messages, with an unread count.

**Gamification**
- The system shall maintain a points-based leaderboard for singers.
- The system shall allow an admin to activate/deactivate challenges, set point values, and add custom challenges.
- The system shall allow an admin to manually adjust a singer's points and reset the leaderboard.
- The system shall calculate a singer's attendance streak in real time from their attendance history.
- The system shall allow an admin to define, award, and remove custom achievement badges.

**Platform**
- The application shall be available on Android, iOS, and Web, with SMS-dependent features (OTP) limited to the native apps.

---

### Non-Functional Requirements
- The system shall use Firebase Authentication for all operations, with Firestore/Storage security rules enforcing role-based access.
- The system shall reflect changes in real time (via Firestore `onSnapshot`) for attendance status, messages, notifications, and the leaderboard.
- Biometric credentials shall be stored only on-device (encrypted, via `expo-secure-store`) and never transmitted to the server.
- The UI shall follow the project's design system (60/30/10 color rule, 8px spacing scale) consistently across screens.

---

### Notes
- UI language switching (Arabic/Hebrew) was intentionally dropped from scope — the organization requested an English-only interface.
