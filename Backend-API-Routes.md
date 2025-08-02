# Gym App API Routes

This web app uses the following API routes to dynamically update the page and create a single-page-app-like feel for the user for specific features.

---

## Users

**Signup**  
`POST: /api/users/`  
Creates a new user account and logs the user in.

**Login**  
`POST: /api/session/`  
Logs in an existing user with valid credentials.

**Logout**  
`DELETE: /api/session/`  
Logs out the currently logged-in user.

**View Profile**  
`GET: /api/users/:id`  
Fetches the profile of a specific user by ID.

---

## Demo Users

**Demo Login**  
`POST: /api/session/demo`  
Logs in a demo user without creating an account.

---

## Gym Memberships

**Get Membership Status**  
`GET: /api/memberships/:userId`  
Retrieves the current membership status of a user.

**Create Membership**  
`POST: /api/memberships/`  
Enrolls a user in a new gym membership.

**Update Membership Type**  
`PUT: /api/memberships/:membershipId`  
Updates the membership plan or type for a user.

**Cancel Membership**  
`DELETE: /api/memberships/:membershipId`  
Cancels an active membership.

---

## Workout Plans

**Get All Workout Plans for a User**  
`GET: /api/workout-plans/:userId`  
Retrieves all current and past workout plans for a user.

**Create a Workout Plan**  
`POST: /api/workout-plans/`  
Creates a new workout plan (with exercises, reps, sets).

**Update a Workout Plan**  
`PUT: /api/workout-plans/:planId`  
Updates an existing workout plan.

**Delete a Workout Plan**  
`DELETE: /api/workout-plans/:planId`  
Deletes a workout plan from the database.

---

## Progress Tracker

**View Progress Logs**  
`GET: /api/progress-logs/:userId`  
Fetches workout logs by date or exercise.

**Log Workout Progress**  
`POST: /api/progress-logs/`  
Creates a new workout log entry.

**Update a Progress Log**  
`PUT: /api/progress-logs/:logId`  
Updates an existing log entry.

**Delete a Progress Log**  
`DELETE: /api/progress-logs/:logId`  
Deletes a workout log.

---

## Class Reservations

**Get All Class Reservations**  
`GET: /api/class-reservations/:userId`  
Retrieves all class reservations for a user.

**Reserve a Class**  
`POST: /api/class-reservations/`  
Creates a new reservation for a gym class.

**Update a Reservation**  
`PUT: /api/class-reservations/:reservationId`  
Modifies details of a class reservation.

**Cancel a Reservation**  
`DELETE: /api/class-reservations/:reservationId`  
Cancels a reserved class.

---

## Maintenance Tickets

**Get All Maintenance Tickets by User**  
`GET: /api/maintenance-tickets/:userId`  
Retrieves all submitted maintenance tickets by a user.

**Submit a Maintenance Ticket**  
`POST: /api/maintenance-tickets/`  
Creates a new ticket for reporting broken equipment.

**Update Ticket Description or Status**  
`PUT: /api/maintenance-tickets/:ticketId`  
Edits a ticket’s description or status.

**Delete a Ticket**  
`DELETE: /api/maintenance-tickets/:ticketId`  
Deletes a resolved or canceled ticket.
