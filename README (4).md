# Student Attendance System

A desktop attendance app for the faculty's computer labs: Python, Tkinter and SQLite.

The lab runs it on two kinds of machine:

- **Computer 0 — scanning station.** A student's ID is read into the app and recorded present for the lecture that is running now.
- **Computer 1 — staff station.** A lecturer signs in with their university email, picks one of the subjects they teach and sees the students registered for it.

![Scanning station](attendance-scan.png)

## How attendance is recorded

- The weekly schedule in the database maps each course to its day and end time.
- When an ID is scanned, the app finds the course running now and marks the student present only inside the last 15 minutes of that lecture, and only if the student is registered for it.
- Before that, every scan writes today's date as *absent* for everyone in the group, so a student who never scans still ends up with an absence for that date instead of no record at all.

## Staff side

- Sign in with the email and password stored for the lecturer.
- Choose a subject to list the students registered for it, with their academic IDs.
- Open a student to see their attendance in that course as a percentage with the classes behind it.

![Staff dashboard](attendance-dashboard.png)
![Student profile](attendance-student-profile.png)

**Make Excuse** lists the dates the student was absent in that course; the ticked ones are flipped to present.

## Data

Everything lives in `test.db` (SQLite), four tables:

| Table | What it holds |
| --- | --- |
| `DateTable` | the dates the app has run, with the weekday |
| `Group1Table` | the weekly schedule for the group: course code, day, end time |
| `allStudents` | academic ID, name, group, registered courses, and attendance as JSON per course and date |
| `collegeStaff` | name, email, password, and the courses the lecturer teaches |

## Screens

![Welcome](attendance-welcome.png)
![Sign in](attendance-staff-signin.png)

## Running it

```
pip install -r requirements.txt
python GUI.py
```

`GUI.py` is the entry point; `main.py` keeps an older scripted version of the same flow.

Before the first run, point the two `Image.open(...)` calls at the top of `GUI.py` at the university logo images on your machine: they were kept out of the repository.

## Files

| File | What it does |
| --- | --- |
| `GUI.py` | every screen: welcome, computer choice, scanning, staff sign-in, subject roster, student profile |
| `DatabaseFunctions.py` | attendance logic: which course is running now, marking present and absent, excuses |
| `DatabaseConstantData.py` | the SQLite connection and the course schedule |
| `libs.py` | shared imports |
| `main.py` | an earlier scripted version of the scanning loop |
