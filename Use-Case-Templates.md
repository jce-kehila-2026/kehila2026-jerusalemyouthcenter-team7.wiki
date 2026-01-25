## Use Case: Login

### Actors
- Student
- Admin

### Description
The user logs into the system using a phone number.

### Pre-Conditions
- The user is registered in the system.
- The system is available.

### Post-Conditions
- The user is logged into the system.
- The user is redirected to the home screen.

### Main Flow
1. User selects Login.
2. System displays login form.
3. User enters phone number.
4. System validates credentials.
5. System logs in the user.

### Alternative Flows
- **A1: Invalid Phone Number**
  - System displays error message.

### Exceptions
- Database connection error.


## Use Case: Send Message

### Actors
- Admin
- Student

### Description
The admin sends a private message or announcement.

### Pre-Conditions
- Admin is logged in.

### Post-Conditions
- Message is saved and delivered.

### Main Flow
1. Admin selects Messages.
2. Admin chooses message type.
3. Admin selects recipient(s).
4. Admin writes message.
5. Admin sends message.

### Alternative Flows
- Empty message content.

### Exceptions
- Message delivery failure.


## Use Case: Send Message

### Actors
- Admin
- Student

### Description
The admin sends a private message or announcement.

### Pre-Conditions
- Admin is logged in.

### Post-Conditions
- Message is saved and delivered.

### Main Flow
1. Admin selects Messages.
2. Admin chooses message type.
3. Admin selects recipient(s).
4. Admin writes message.
5. Admin sends message.

### Alternative Flows
- Empty message content.

### Exceptions
- Message delivery failure.

## Use Case: Create Event

### Actors
- Admin

### Description
The admin creates a new event.

### Pre-Conditions
- Admin is logged in.

### Post-Conditions
- Event is saved and notifications are sent.

### Main Flow
1. Admin selects Create Event.
2. Admin fills event details.
3. Admin submits the form.
4. System saves the event.

### Alternative Flows
- Missing required fields.

### Exceptions
- Database error.


## Use Case: View Calendar

### Actors
- Student
- Admin

### Description
The user views the calendar.

### Pre-Conditions
- User is logged in.

### Post-Conditions
- Calendar is displayed.

### Main Flow
1. User selects Calendar.
2. System displays events.

### Alternative Flows
- No events available.

### Exceptions
- System load failure.

## Use Case: Manage Attendance

### Actors
- Admin

### Description
The admin records and manages attendance.

### Pre-Conditions
- Admin is logged in.
- Event exists.

### Post-Conditions
- Attendance is saved.

### Main Flow
1. Admin selects Attendance.
2. Admin selects event.
3. Admin marks attendance.
4. Admin saves attendance.

### Alternative Flows
- Student not found.

### Exceptions
- Database error.

## Use Case: Manage Attendance

### Actors
- Admin

### Description
The admin records and manages attendance.

### Pre-Conditions
- Admin is logged in.
- Event exists.

### Post-Conditions
- Attendance is saved.

### Main Flow
1. Admin selects Attendance.
2. Admin selects event.
3. Admin marks attendance.
4. Admin saves attendance.

### Alternative Flows
- Student not found.

### Exceptions
- Database error.



