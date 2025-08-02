## 🔐 Auth Routes
| Page    | URL Path  | Description                  |
|---------|-----------|------------------------------|
| Signup  | `/signup` | New user registration form   |
| Login   | `/login`  | Login form                   |
| Logout  | N/A       | Handled in app (logout action and redirect) |

---

## 🏠 Home / Dashboard
| Page        | URL Path | Description                                |
|-------------|----------|--------------------------------------------|
| Dashboard   | `/`      | Landing page with quick access to features |
| Discover    | `/explore` | Optional landing or public intro page    |

---

## 💪 Membership
| Page                  | URL Path               | Description                                 |
|-----------------------|------------------------|---------------------------------------------|
| My Membership         | `/membership`          | View current membership info                |
| Enroll Membership     | `/membership/enroll`   | Form to enroll in a new membership plan     |
| Edit Membership       | `/membership/edit`     | Update or change membership plan            |

---

## 📅 Workout Plans
| Page                   | URL Path                 | Description                                  |
|------------------------|--------------------------|----------------------------------------------|
| My Workout Plans       | `/workouts`              | List of current and past workout plans       |
| Create Workout Plan    | `/workouts/new`          | Form to create a new workout plan            |
| Edit Workout Plan      | `/workouts/:planId/edit` | Edit an existing workout plan                |
| View Workout Plan      | `/workouts/:planId`      | View plan details including exercises        |

---

## 📈 Progress Logs
| Page                   | URL Path                   | Description                                  |
|------------------------|----------------------------|----------------------------------------------|
| My Progress Logs       | `/progress`                | View all workout logs by date or exercise    |
| Log Workout Entry      | `/progress/new`            | Form to log a new workout                    |
| Edit Progress Entry    | `/progress/:logId/edit`    | Update an existing progress log              |

---

## 📚 Class Reservations
| Page                   | URL Path                      | Description                                 |
|------------------------|-------------------------------|---------------------------------------------|
| My Class Reservations  | `/classes`                    | List of user’s reserved classes             |
| Reserve a Class        | `/classes/reserve`            | Form to reserve a new class                 |
| Edit Reservation       | `/classes/:resId/edit`        | Modify existing reservation                 |

---

## 🛠️ Maintenance Tickets
| Page                    | URL Path                        | Description                                 |
|-------------------------|----------------------------------|---------------------------------------------|
| My Maintenance Tickets  | `/tickets`                      | View all submitted maintenance tickets      |
| Submit Ticket           | `/tickets/new`                  | Form to report broken equipment             |
| Edit Ticket             | `/tickets/:ticketId/edit`       | Edit ticket description or update status    |

---

## 👤 User Profiles
| Page              | URL Path             | Description                              |
|-------------------|----------------------|------------------------------------------|
| My Profile        | `/profile`           | View your own details, workouts, etc.    |
| Other User        | `/users/:userId`     | View public info for another user        |

---

## 🧪 Demo Access
| Page             | URL Path   | Description                            |
|------------------|------------|----------------------------------------|
| Demo Login       | `/login`   | Button on login page for demo access   |
