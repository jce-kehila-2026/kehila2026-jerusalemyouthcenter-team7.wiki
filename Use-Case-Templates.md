



**Use Case: Login**
**Actors:** Student, Admin, Super Admin

**Description:** The user logs into the system using a phone number and password.

**Pre-Conditions:**
- The user is registered in the system.
- The system is available.

**Post-Conditions:**
- The user is logged in and redirected to the home screen based on their role.

**Main Flow:**
1. User opens the application.
2. System displays the login form.
3. User enters phone number and password.
4. User clicks "Login".
5. System validates the credentials against the database.
6. System identifies the user's role (Student / Admin / Super Admin).
7. System redirects the user to the appropriate home screen.

**Alternative Flow:**
- A1: User logs in using a one-time SMS verification code instead of a password.
  1. User selects "Login with SMS code".
  2. System sends a verification code to the phone number.
  3. User enters the code.
  4. System validates the code and logs the user in.

**Exception Flow:**
- E1: Invalid credentials → System displays "Incorrect phone number or password" and allows the user to retry.
- E2: Database connection error → System displays a general error message.

---

**Use Case: Send Message**
**Actors:** Admin

**Description:** The admin sends a private message or a public announcement to students.

**Pre-Conditions:**
- Admin is logged in.

**Post-Conditions:**
- Message is saved in the system and delivered to the recipient(s).

**Main Flow:**
1. Admin navigates to the Messages section.
2. System displays message options: Private Message or Announcement.
3. Admin selects message type.
4. Admin selects recipient(s) from the student list.
5. Admin enters a subject and message body.
6. Admin clicks "Send".
7. System validates that all required fields are filled.
8. System saves the message to the database.
9. System sends a notification to the recipient(s).
10. System displays a success confirmation to the Admin.

**Alternative Flow:**
- A1: Admin sends an announcement to all students instead of selecting individual recipients.
  1. Admin selects "Send to All".
  2. Admin writes the announcement.
  3. System broadcasts the message to all registered students.

**Exception Flow:**
- E1: Message delivery failure → System notifies Admin that the message was not delivered and offers a retry option.

---

**Use Case: Create Event**
**Actors:** Admin

**Description:** The admin creates a new event that will be visible to students.

**Pre-Conditions:**
- Admin is logged in.

**Post-Conditions:**
- Event is saved in the system and a notification is sent to all relevant students.

**Main Flow:**
1. Admin navigates to the Events section.
2. Admin selects "Create Event".
3. System displays the event creation form.
4. Admin enters event name.
5. Admin enters event date and time.
6. Admin enters event location.
7. Admin enters event description.
8. Admin selects target audience (all students or specific group).
9. Admin uploads an event image (optional).
10. Admin clicks "Submit".
11. System validates all required fields.
12. System saves the event to the database.
13. System sends a push notification to all relevant students.
14. System displays a success confirmation to the Admin.

**Alternative Flow:**
- A1: Admin creates a new event by duplicating an existing event.
  1. Admin selects an existing event.
  2. Admin selects "Duplicate Event".
  3. System pre-fills the form with the existing event's details.
  4. Admin modifies the relevant fields and submits.

**Exception Flow:**
- E1: Missing required fields → System highlights the empty fields and displays an error message.
- E2: Database error → System displays an error and the event is not saved.

---

**Use Case: View Calendar**
**Actors:** Student, Admin

**Description:** The user views upcoming events on the calendar.

**Pre-Conditions:**
- User is logged in.

**Post-Conditions:**
- Calendar is displayed with all relevant upcoming events.

**Main Flow:**
1. User navigates to the Calendar section.
2. System retrieves all upcoming events from the database.
3. System displays events on the calendar view.
4. User selects an event to view its full details.
5. System displays event name, date, time, location, and description.

**Alternative Flow:**
- A1: User switches from calendar view to list view.
  1. User selects "List View".
  2. System displays all upcoming events in a scrollable list format.

**Exception Flow:**
- E1: No events available → System displays "No upcoming events at this time."
- E2: System load failure → System displays a general error message and prompts the user to retry.

---

**Use Case: Manage Attendance**
**Actors:** Admin

**Description:** The admin records and manages student attendance for a specific event.

**Pre-Conditions:**
- Admin is logged in.
- At least one event exists in the system.

**Post-Conditions:**
- Attendance records are saved in the system for the selected event.

**Main Flow:**
1. Admin navigates to the Attendance section.
2. System displays a list of existing events.
3. Admin selects the relevant event.
4. System displays the list of registered students for that event.
5. Admin marks each student as Present or Absent.
6. Admin clicks "Save Attendance".
7. System saves the attendance records to the database.
8. System displays a success confirmation to the Admin.

**Alternative Flow:**
- A1: Admin searches for a specific student instead of scrolling through the full list.
  1. Admin uses the search bar to find the student by name.
  2. System filters the list and displays the matching student.
  3. Admin marks the student's attendance.

**Exception Flow:**
- E1: Student not found in the list → Admin can manually add the student to the attendance record.
- E2: Database error → System displays an error and the attendance is not saved.

---

