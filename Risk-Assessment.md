 – Use Case: Login
### Risks
- Incorrect phone number may prevent the user from logging in.
- Database unavailability may block authentication.
- Unauthorized access attempts may occur.

 – Use Case: Send Message
### Risks
- Messages may fail to send due to network issues.
- Message content may be empty or invalid.
- Notifications may not be delivered on time.

 – Use Case: Manage Attendance
### Risks
- Attendance data may not be saved due to database errors.
- Admin may mark incorrect attendance by mistake.
- System failure during saving may cause data loss.

- Use Case: Create Events
### Risks
- Database Transaction Failure: The event fails to save or results in a partial save during the database write process.
- Unauthorized Privilege Escalation: A non-admin user (Student) successfully accesses and executes the "Create Event" function.
- Notification Service Dropout: The event is stored in the database, but the system fails to trigger or deliver notifications to the student population.

- Use Case: View Calendar
### Risks
- Incorrect or Outdated Calendar Data 
- Unauthorized Access to Calendar Information
- Database Connectivity Failure 

