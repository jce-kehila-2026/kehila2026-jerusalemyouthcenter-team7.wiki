[Test Plan - Jerusalem Youth Center.pdf](https://github.com/user-attachments/files/28607407/Test.Plan.-.Jerusalem.Youth.Center.pdf)
# Test Plan - Jerusalem Youth Center

## Overview

This document describes the test cases executed for the Jerusalem Youth Center management system. The tests validate event management, attendance tracking, library uploads, profile management, forms display, student management, filtering, and navigation features.

---

## Test Cases

| Test ID | Description | Preconditions | Test Data | Expected Result | Actual Result | Status |
|----------|-------------|---------------|-----------|----------------|--------------|--------|
| TC-01 | Add new event with valid data | Admin is logged in | Title: Test Event, Date: 2026-06-01, Time: 18:00, Location: Jerusalem Community Center, Group: All Groups | New event appears in list and is saved in Firestore events collection | Event appeared immediately with correct title, date and location |  Pass |
| TC-02 | Calendar shows event dots on correct dates | Admin logged in, events exist in Firestore | Events in current month | Colored dots appear on event dates and match group color | Dots appeared on correct date and matched event color |  Pass |
| TC-03 | Mark and save attendance | Admin logged in, event and student exist | Event ID and student records | Attendance saved successfully in Firestore attendance collection | Save button changed to "Saved!" and record stored |  Pass |
| TC-04 | Upload file to Music Library | Admin logged in | PDF file | File appears in library list with correct metadata and saved in Firestore | File uploaded successfully and displayed correctly |  Pass |
| TC-05 | Verify user data display and profile picture update | User logged in with existing profile | Firestore user data, JPG/PNG image | User information displayed correctly and image updated instantly | Data matched Firestore and image updated successfully |  Pass |
| TC-06 | Verify forms list and branding display | User logged in, active forms exist | Active forms collection | Correct branding, forms count and titles displayed | Forms and branding loaded correctly |  Pass |
| TC-07 | Add new student | Admin logged in | Name: Lana, Email: lan123@gmail.com, Phone: 0589746321, Voice: Alto | Student added and appears in database/list | Student added successfully |  Pass |
| TC-08 | Student visibility restrictions | Logged in as Year 2 Bass student | Student role data | Only students from same year and voice section visible | Filtering worked correctly |  Pass |
| TC-09 | Search and filter students | Admin logged in | Year 3, Soprano, Search: Noor | Results match all selected criteria | Correct students displayed |  Pass |
| TC-10 | Navigate to student profile | Student list contains visible students | Student: Rania | Profile page opens with correct details | Navigation successful | Pass |

---

## Detailed Test Procedures

### TC-01 – Add New Event

**Precondition:** Admin is logged in.

**Steps:**
1. Click the "+" button.
2. Fill in all required fields.
3. Click **Create Event**.

**Expected Result:**
- Event appears in the events list.
- Event is saved in Firestore.

**Status:**  Pass

---

### TC-02 – Calendar Event Indicators

**Precondition:**
- Admin is logged in.
- Events exist in Firestore.

**Steps:**
1. Open Calendar tab.
2. Observe dates containing events.

**Expected Result:**
- Event dates display colored indicators.
- Indicator color matches event group.

**Status:** Pass

---

### TC-03 – Attendance Management

**Precondition:**
- Admin logged in.
- At least one event and student exist.

**Steps:**
1. Open Attendance.
2. Mark one student as On Time.
3. Mark another student as Absent.
4. Save attendance.

**Expected Result:**
- Attendance stored in Firestore.
- Save confirmation displayed.

**Status:** Pass

---

### TC-04 – Library Upload

**Precondition:** Library module available.

**Steps:**
1. Open Library tab.
2. Click Upload Material.
3. Select a PDF.

**Expected Result:**
- File uploaded successfully.
- File metadata displayed.

**Status:** Pass

---

### TC-05 – Profile Verification

**Precondition:** User profile exists.

**Steps:**
1. Open Profile tab.
2. Verify displayed information.
3. Upload a new image.

**Expected Result:**
- Profile data matches Firestore.
- Profile image updates immediately.

**Status:** Pass

---

### TC-06 – Forms Module Verification

**Precondition:** Active forms exist.

**Steps:**
1. Open Forms tab.
2. Verify branding.
3. Verify form count and titles.

**Expected Result:**
- Correct branding displayed.
- Active forms count matches database.

**Status:** Pass

---

### TC-07 – Add Student

**Precondition:** Admin logged in.

**Steps:**
1. Enter student details.
2. Click Add Student.

**Expected Result:**
- Student added successfully.
- Student visible in list.

**Status:** Pass

---

### TC-08 – Student Access Restrictions

**Precondition:** Logged in as student.

**Steps:**
1. Open Students tab.
2. Review visible students.

**Expected Result:**
- Only same Year and Voice section visible.
- Administrative controls hidden.

**Status:** Pass

---

### TC-09 – Search and Filter Students

**Precondition:** Admin logged in.

**Steps:**
1. Apply Year filter.
2. Apply Voice filter.
3. Search by student name.

**Expected Result:**
- Results satisfy all selected criteria.
- Empty state shown if no matches found.

**Status:** Pass

---

### TC-10 – Student Profile Navigation

**Precondition:** Student list available.

**Steps:**
1. Click a student card.

**Expected Result:**
- User navigates to selected student's profile page.

**Status:**  Pass

---

## Summary

| Total Tests | Passed | Failed | Pass Rate |
|------------|---------|--------|-----------|
| 10 | 10 | 0 | 100% |

### Conclusion

All functional test cases were executed successfully. No critical defects were identified during testing. The system meets the expected functional requirements for event management, attendance tracking, library management, profile management, forms handling, and student administration.
