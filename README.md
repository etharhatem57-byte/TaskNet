# 🎯 TaskNet — Smart Daily Task Manager

An **Agile**-developed web-based task management application for university students that recommends suitable tasks based on **current energy level**, **available free time**, and **task priority** rather than relying solely on deadlines.

## ✨ Key Features
- **Smart Task Management:** Add, edit, and delete tasks with priority, estimated duration, and required energy level (`High`, `Medium`, `Low`).
- **Energy & Time-Aware Recommendations:** Suggests tasks matching the student's real-time energy and free time.
- **"What to Do Now?" Dashboard:** Displays ranked tasks for immediate selection.
- **Micro-Wins Filter:** Filters short, low-energy tasks (`≤ 15 min`) for brief breaks or low-energy periods.
- **Calendar Integration:** Syncs with Google Calendar and Outlook to detect free time gaps.

## 🏗️ Architecture & Database
Built on a **3-Tier Architecture** with a relational (SQL) database containing four core entities: `Users`, `Tasks`, `User_Schedule`, and `User_Energy`.

## 🔄 Agile Development Progress
Developed iteratively using the **Agile / Scrum** methodology across three sprints:
- **Sprint 1:** Requirements, user profiles, task CRUD, core matching algorithm, and initial database/UI design.
- **Sprint 2:** External calendar integration, *"What to Do Now?"* dashboard, and *Micro-Wins* filter.
- **Sprint 3 (Upcoming):** Completion analytics, full testing & bug fixes, UI refinements, and final prototype delivery.

**Course:** CS3809 — Software Implementation Systems | Umm Al-Qura University (Team #6)
