Users
Signup
POST: /api/users/
Creates a new user account and logs the user in.

Login
POST: /api/session/
Logs in an existing user with valid credentials.

Logout
DELETE: /api/session/
Logs out the currently logged-in user.

View Profile
GET: /api/users/:id
Fetches the profile of a specific user by ID.

Demo Users
Demo Login
POST: /api/session/demo
Logs in a demo user (no account creation needed).

Gym Membership / Enrollment
Get Membership Status
GET: /api/memberships/:userId
Fetches a user's membership status.

Create Membership
POST: /api/memberships/
Enrolls a user in a gym membership.

Update Membership Type
PUT: /api/memberships/:membershipId
Updates the membership (e.g. plan type).

Cancel Membership
DELETE: /api/memberships/:membershipId
Cancels a user's gym membership.

Workout Plans
Get All Workout Plans (User)
GET: /api/workout-plans/:userId
Fetches current and past workout plans for a user.

Create Workout Plan
POST: /api/workout-plans/
Creates a new workout plan (with exercises, sets, reps).

Update Workout Plan
PUT: /api/workout-plans/:planId
Edits an existing workout plan.

Delete Workout Plan
DELETE: /api/workout-plans/:planId
Deletes a workout plan.

Progress Tracker
View Progress Logs (by User or Exercise)
GET: /api/progress-logs/:userId
Optional query: ?exercise=bench press or ?date=2025-08-01

Log Workout Progress
POST: /api/progress-logs/
Creates a daily workout progress log.

Update Progress Log
PUT: /api/progress-logs/:logId
Updates a workout log entry.

Delete Progress Log
DELETE: /api/progress-logs/:logId
Deletes a progress log.

Class Reservation
Get All Class Reservations (User)
GET: /api/class-reservations/:userId
Fetches all reserved classes for a user.

Reserve a Class
POST: /api/class-reservations/
Reserves a class for a user.

Update Reservation
PUT: /api/class-reservations/:reservationId
Changes reservation details (e.g. time).

Cancel Reservation
DELETE: /api/class-reservations/:reservationId
Cancels a class reservation.

Maintenance Tickets
Get Ticket Status (User)
GET: /api/maintenance-tickets/:userId
Fetches all maintenance tickets submitted by a user.

Submit Ticket
POST: /api/maintenance-tickets/
Creates a new ticket for broken equipment.

Update Ticket Description
PUT: /api/maintenance-tickets/:ticketId
Updates the issue description or status.

Delete Ticket
DELETE: /api/maintenance-tickets/:ticketId
Deletes a resolved or canceled ticket.