📋 **Gym App – Feature Documentation**

---

💪 Membership Features – User Stories

1.1 View Membership Status  
User Story: I want to view my current membership status so I can see if I am actively enrolled and what plan I have.

Feature Details:

- Users can view their active/inactive status and membership type.

- Status includes plan name, start date, and renewal info.

- If no membership exists, a message displays: “You are not currently enrolled.”

Acceptance Criteria:

- Authenticated users can access their membership details.

- If no membership is found, appropriate messaging is shown.

---

1.2 Enroll in a Membership  
User Story: I want to sign up for a gym membership so I can access gym features and facilities.

Feature Details:

- User selects from available membership types (e.g., monthly, annual).

- Payment info and personal details are entered.

- After submission, the user becomes an active member.

Acceptance Criteria:

- Membership form validates all required fields.

- Successful enrollment saves to the database.

- User is redirected to their dashboard or shown confirmation.

---

1.3 Update Membership Type  
User Story: I want to upgrade or downgrade my membership so I can choose a plan that better fits my needs.

Feature Details:

- User selects a new membership tier from their profile.

- Effective date and price changes are shown.

- Changes take effect immediately or at next billing.

Acceptance Criteria:

- Only logged-in users can update their own membership.

- Membership is updated in the database.

- The UI reflects the new membership type.

---

1.4 Cancel Membership  
User Story: I want to cancel my membership so I am no longer billed or enrolled.

Feature Details:

- Cancel option is accessible in the user’s profile.

- Confirmation is required before final cancellation.

- Membership is set to inactive and billing stops.

Acceptance Criteria:

- Only logged-in users can cancel their membership.

- Status updates to inactive in the database.

- The UI shows cancellation confirmation.

---

📅 Workout Plan Features – User Stories

2.1 View My Workout Plans  
User Story: I want to view my current and past workout plans so I can track my progress and follow a routine.

Acceptance Criteria:

- All workout plans are shown in a list or card layout.

- Each plan shows title, duration, and status (active/completed).

- “No workout plans yet” is displayed if none exist.

---

2.2 Create a New Workout Plan  
User Story: I want to create a new workout plan with exercises so I can follow a structured fitness program.

Acceptance Criteria:

- I can add exercises with name, sets, and reps.

- I must provide a title and at least one exercise.

- After saving, the plan appears in my list.

---

2.3 Edit a Workout Plan  
User Story: I want to edit a workout plan I created so I can make changes to my routine.

Acceptance Criteria:

- Only I can edit my own plans.

- The edit form shows current data pre-filled.

- After saving, the changes are visible immediately.

---

2.4 Delete a Workout Plan  
User Story: I want to delete a workout plan I created so I can remove outdated routines.

Acceptance Criteria:

- Delete option only appears for my own plans.

- A confirmation modal appears before deletion.

- The plan is removed from the database and UI.

---

📈 Progress Tracking – User Stories

3.1 View Workout Progress Logs  
User Story: I want to view my workout logs so I can track my progress over time.

Acceptance Criteria:

- Logs are grouped by date or exercise.

- Each entry includes sets, reps, and notes.

- “No logs available” is displayed if none exist.

---

3.2 Log a Workout  
User Story: I want to record my completed workout so I can track what I did.

Acceptance Criteria:

- I can enter the date, exercises, sets, reps, and notes.

- Log appears in my history after saving.

---

3.3 Update a Workout Log  
User Story: I want to edit my workout logs so I can correct mistakes.

Acceptance Criteria:

- Only I can edit my own logs.

- Form shows existing data.

- Changes save and update in the UI.

---

3.4 Delete a Workout Log  
User Story: I want to delete a workout log I created so I can remove incorrect or unwanted entries.

Acceptance Criteria:

- Only I can delete my logs.

- Confirmation is required.

- Log is removed from the UI and database.

---

📚 Class Reservation – User Stories

4.1 View My Class Reservations  
User Story: I want to view all my class reservations so I can manage my schedule.

Acceptance Criteria:

- List shows class name, time, and location.

- “No classes reserved” message appears if none exist.

---

4.2 Reserve a Class  
User Story: I want to reserve a spot in a class so I can attend and participate.

Acceptance Criteria:

- I can select from available classes.

- Confirmation is shown after booking.

- My reservation appears in my dashboard.

---

4.3 Update a Reservation  
User Story: I want to change my class reservation so I can attend at a different time or date.

Acceptance Criteria:

- Only I can modify my reservations.

- A form allows me to change the selected class.

- The new class replaces the old one i
