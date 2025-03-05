# 📊 ERD (Entity Relationship Diagram)


## What is ERD?
- An ERD visually represents the entities in a system, their attributes, and the relationships between them, providing a clear blueprint for database design.

## ERD Version 1

- https://github.com/KHRISTMAE/VALID8/blob/main/ERD/ERD%20V.1.jpg
- This ERD connects users, events, and attendance records to manage the Facial Recognition School Event Attendance System efficiently.

- 1. Users (Students, Admins, Organizers, SSG Officers) log in using the User table, which assigns them roles (Role table).
- 2. Students belong to a course (Course table) and can attend multiple events (Attendance table).
- 3. Event Organizers create events (Event table), which students can register for and attend.
- 4. SSG Officers assist in event management, and their participation is tracked using a bridge table (Officer_Event).
- 5. Admins oversee the system, managing users and event records.

### This structure ensures secure authentication, event tracking, and role-based access to the system. 

## ERD Version 2
- https://github.com/KHRISTMAE/VALID8/blob/main/ERD/ERD%20v.2.jpg

- Version 2 ERD introduces several enhancements and refinements compared to Version 1, making the system more structured and improving its ability to handle user roles, facial recognition, and event attendance.

## ADR (Architecture Decision Record #001 - Updated Erd)
- https://github.com/KHRISTMAE/VALID8/blob/main/adr/ADR%20%23001%20-%20Updated%20ERD.md
