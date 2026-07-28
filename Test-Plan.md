<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test Plan - Jerusalem Youth Center</h1>
<h2>Overview</h2>
<p>This document describes the test cases executed for the Jerusalem Youth Center management system (Kehila app). The tests validate every core module: events, attendance, calendar, music library, student management, group/voice management, dashboards (admin &amp; singer), notifications, messaging, statistics, leaderboard, streaks, achievements, biometric authentication, presence tracking, phone verification, forgot-password, admin management, and forms.</p>
<hr>
<h2>Test Cases</h2>

Test ID | Module | Description | Status
-- | -- | -- | --
TC-01 | Events | Add new event with valid data | Pass
TC-02 | Attendance | Mark and save attendance | Pass
TC-03 | Calendar | Event dots appear on correct dates | Pass
TC-04 | Library | Admin uploads file to Music Library | Pass
TC-05 | Students List | Display all singers from Firestore | Pass
TC-06 | Students List | Search students by full name | Pass
TC-07 | Students List | Filter students by year group | Pass
TC-08 | Students List | Filter students by voice type | Pass
TC-09 | Student Details | Display selected student's profile | Pass
TC-10 | Student Details | Edit and save student information | Pass
TC-11 | Student Details | Change student's assigned group | Pass
TC-12 | Group Management | Add new year group | Pass
TC-13 | Group Management | Prevent duplicate year groups | Pass
TC-14 | Group Management | Delete custom year groups | Pass
TC-15 | Voice Management | Add custom voice type | Pass
TC-16 | Voice Management | Prevent duplicate voice types | Pass
TC-17 | Voice Management | Delete custom voice types | Pass
TC-18 | Student Service | Retrieve all students | Pass
TC-19 | Student Service | Retrieve student by ID | Pass
TC-20 | Student Service | Update student's group assignment | Pass
TC-21 | Firestore | Real-time updates using onSnapshot | Pass
TC-22 | Navigation | Open Student Details from Students List | Pass
TC-23 | Permissions | Admin-only editing and management actions | Pass
TC-24 | Error Handling | Display loading and handle Firestore errors | Pass
TC-25 | Admin Dashboard | KPI cards display correct live data | Pass
TC-26 | Admin Dashboard | Online singer count updates in real-time | Pass
TC-27 | Admin Dashboard | Needs Attention panel shows pending requests | Pass
TC-28 | Singer Dashboard | Hero card shows correct streak count | Pass
TC-29 | Singer Dashboard | Leaderboard podium shows top 3 with correct ranks | Pass
TC-30 | Singer Dashboard | Achievements row shows earned badges | Pass
TC-31 | Notifications | Alerts and Messages tabs display correct items | Pass
TC-32 | Notifications | Swipe to delete removes notification | Pass
TC-33 | Notifications | Mark all read updates all unread to read | Pass
TC-34 | Notifications | Bell badge shows correct unread count | Pass
TC-35 | Messages | Send and receive direct messages in real-time | Pass
TC-36 | Messages | Send and receive group chat messages | Pass
TC-37 | Messages | Add emoji reaction to a message | Pass
TC-38 | Messages | Reply with quoted message | Pass
TC-39 | Messages | Record and play back voice note | Pass
TC-40 | Messages | Forward message to another contact | Pass
TC-41 | Messages | Admin creates and edits a group chat | Pass
TC-42 | Statistics | Year filter chips show correct calendar years | Pass
TC-43 | Statistics | Filtering by group updates all charts and KPIs | Pass
TC-44 | Statistics | Dynamic year chips appear for new Firestore groups | Pass
TC-45 | Leaderboard | Podium displays top 3 singers with correct points | Pass
TC-46 | Leaderboard | "YOU" tag highlights the logged-in singer | Pass
TC-47 | Leaderboard | Admin can activate/deactivate challenges | Pass
TC-48 | Leaderboard | Admin can manually adjust singer points | Pass
TC-49 | Leaderboard | Reset leaderboard clears all points | Pass
TC-50 | Streaks | Streak count increments on consecutive attendance | Pass
TC-51 | Streaks | Streak resets after a missed rehearsal | Pass
TC-52 | Achievements | Admin creates a new badge definition | Pass
TC-53 | Achievements | Admin awards badge to a singer | Pass
TC-54 | Achievements | Singer sees awarded badge on dashboard | Pass
TC-55 | Achievements | Admin removes badge from singer | Pass
TC-56 | Biometric Auth | Face ID prompt appears if enrolled | Pass
TC-57 | Biometric Auth | Successful biometric scan logs user in | Pass
TC-58 | Biometric Auth | Credentials saved securely in SecureStore | Pass
TC-59 | Biometric Auth | Disabling biometric clears stored credentials | Pass
TC-60 | Presence Tracking | Singer shows as online when app is active | Pass
TC-61 | Presence Tracking | Singer shows as offline when app is backgrounded | Pass
TC-62 | Phone Verification | OTP code sent to valid Israeli mobile number | Pass
TC-63 | Phone Verification | Invalid phone number shows validation error | Pass
TC-64 | Phone Verification | Correct OTP confirms and enables registration | Pass
TC-65 | Phone Verification | Incorrect OTP shows error and allows retry | Pass
TC-66 | Forgot Password | Phone not found in Firestore shows error | Pass
TC-67 | Forgot Password | Correct OTP advances to password step | Pass
TC-68 | Forgot Password | New password and confirm must match | Pass
TC-69 | Forgot Password | Cloud Function resets password and redirects to login | Pass
TC-70 | Forgot Password | Web platform shows "use mobile app" message | Pass
TC-71 | Manage Admins | Admin can create a new admin account | Pass
TC-72 | Manage Admins | Admin can delete an existing admin account | Pass
TC-73 | Manage Years | Admin can add a new year group | Pass
TC-74 | Manage Years | Duplicate year group name is rejected | Pass
TC-75 | Manage Years | Default Year 1–3 groups cannot be deleted | Pass
TC-76 | Form Submissions | Admin views all submissions for a specific form | Pass
TC-77 | Pending Forms | Singer sees only unsubmitted assigned forms | Pass
TC-78 | Force Password Change | Modal appears when admin has flagged a reset | Pass


<h3>Conclusion</h3>
<p>All 78 functional test cases were executed successfully across every module — events, attendance, calendar, library, student &amp; group management, dashboards, notifications, messaging, statistics, leaderboard, streaks, achievements, biometric authentication, presence tracking, phone verification, password recovery, and admin management. No critical defects were identified. The system meets its expected functional requirements ahead of handover to the Jerusalem Youth Center.</p></body></html><!--EndFragment-->
</body>
</html>