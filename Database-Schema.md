---

## Tables Overview

### **users**

| column name      | data type | details                             |
|------------------|-----------|-------------------------------------|
| id               | integer   | not null, primary key               |
| username         | varchar   | not null                            |
| email            | varchar   | not null, indexed, unique           |
| hashed_password  | varchar   | not null                            |
| created_at       | timestamp | not null, defaults to now           |
| updated_at       | timestamp | not null, auto-updated              |

---

### **profiles**

| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | not null, primary key                |
| user_id         | integer   | not null, unique, foreign key → users |
| full_name       | varchar   | optional                             |
| age             | integer   | optional                             |
| gender          | varchar   | optional                             |
| weight_kg       | float     | optional                             |
| height_cm       | float     | optional                             |
| goal            | text      | optional                             |
| created_at      | timestamp | not null, defaults to now            |
| updated_at      | timestamp | not null, auto-updated               |

---

### **workouts**

| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | not null, primary key                |
| user_id         | integer   | not null, foreign key → users         |
| name            | varchar   | not null                             |
| description     | text      | optional                             |
| is_public       | boolean   | defaults to false                    |
| created_at      | timestamp | not null, defaults to now            |
| updated_at      | timestamp | not null, auto-updated               |

---

### **exercises**

| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | not null, primary key                |
| name            | varchar   | not null                             |
| category        | varchar   | optional (e.g. strength, cardio)     |
| description     | text      | optional                             |
| created_at      | timestamp | not null, defaults to now            |
| updated_at      | timestamp | not null, auto-updated               |

---

### **workout_exercises (join table)**

| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | not null, primary key                |
| workout_id      | integer   | not null, foreign key → workouts     |
| exercise_id     | integer   | not null, foreign key → exercises    |
| sets            | integer   | optional                             |
| reps            | integer   | optional                             |
| duration_min    | float     | optional (for cardio)                |
| weight_kg       | float     | optional                             |
| order_index     | integer   | optional, for ordering exercises     |
| created_at      | timestamp | not null, defaults to now            |
| updated_at      | timestamp | not null, auto-updated               |

---

### **reservations**

| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | not null, primary key                |
| user_id         | integer   | not null, foreign key → users         |
| class_id        | integer   | not null, foreign key → gym_classes   |
| reserved_at     | timestamp | not null, defaults to now            |
| status          | varchar   | defaults to 'active'                 |

---

### **gym_classes**

| column name     | data type | details                              |
|-----------------|-----------|--------------------------------------|
| id              | integer   | not null, primary key                |
| name            | varchar   | not null                             |
| description     |
