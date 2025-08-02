<pre>
{
  users: {
    1: {
      id: 1,
      username: "DemoUser",
      email: "demo@gymapp.io"
    },
    2: {
      id: 2,
      username: "FitAlex",
      email: "alex@example.com"
    }
  },

  memberships: {
    1: {
      id: 1,
      user_id: 1,
      type: "Premium",
      start_date: "2025-07-01",
      end_date: "2025-10-01",
      is_active: true
    },
    2: {
      id: 2,
      user_id: 2,
      type: "Basic",
      start_date: "2025-06-15",
      end_date: "2025-09-15",
      is_active: true
    }
  },

  workoutPlans: {
    1: {
      id: 1,
      user_id: 1,
      title: "Summer Shred",
      created_at: "2025-07-10",
      exercises: [101, 102, 103]
    },
    2: {
      id: 2,
      user_id: 2,
      title: "Strength Builder",
      created_at: "2025-07-12",
      exercises: [104, 105]
    }
  },

  exercises: {
    101: {
      id: 101,
      plan_id: 1,
      name: "Push Ups",
      sets: 3,
      reps: 15
    },
    102: {
      id: 102,
      plan_id: 1,
      name: "Squats",
      sets: 3,
      reps: 20
    },
    103: {
      id: 103,
      plan_id: 1,
      name: "Plank",
      duration: "60s"
    },
    104: {
      id: 104,
      plan_id: 2,
      name: "Deadlifts",
      sets: 4,
      reps: 6
    },
    105: {
      id: 105,
      plan_id: 2,
      name: "Bench Press",
      sets: 3,
      reps: 8
    }
  },

  progressLogs: {
    1: {
      id: 1,
      user_id: 1,
      exercise_name: "Squats",
      date: "2025-07-28",
      sets: 3,
      reps: 20,
      weight: "Bodyweight"
    },
    2: {
      id: 2,
      user_id: 2,
      exercise_name: "Deadlifts",
      date: "2025-07-29",
      sets: 4,
      reps: 6,
      weight: "185lbs"
    }
  },

  reservations: {
    1: {
      id: 1,
      user_id: 1,
      class_name: "Yoga Flow",
      date: "2025-08-05",
      time: "09:00 AM",
      status: "reserved"
    },
    2: {
      id: 2,
      user_id: 2,
      class_name: "HIIT",
      date: "2025-08-06",
      time: "06:00 PM",
      status: "reserved"
    }
  },

  tickets: {
    1: {
      id: 1,
      user_id: 1,
      equipment: "Treadmill #4",
      description: "Screen is unresponsive",
      status: "open",
      created_at: "2025-07-30"
    },
    2: {
      id: 2,
      user_id: 2,
      equipment: "Bench Press",
      description: "Bar missing clips",
      status: "resolved",
      created_at: "2025-07-29"
    }
  },

  session: {
    user: {
      id: 1,
      username: "DemoUser"
    }
  }
}
</pre>