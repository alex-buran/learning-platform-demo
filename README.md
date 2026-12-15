# Learning Platform · Product Demo

Multi-tenant learning platform for training academies and the companies they work with. An academy uploads its courses as video and PDF lessons, organises client companies into teams, assigns courses with due dates, and every learner's progress is saved as they go.

> **Showcase only.** This repository contains screenshots and a description, **no source code**. The product is proprietary and closed-source. Every company, person and course below is **invented**; no real data appears anywhere. The interface is in Turkish.

![A learner's start page: the course in progress drawn as a path](screens/my-courses.webp)

## The idea: pick up where you left off

A course is drawn as a path and each lesson is a stop on it. The interface stays calm and blue, and one warm colour has a single meaning: your next step. When a learner finishes a lesson, the marker travels along the path to the next stop.

![The marker travels to the next lesson after one is completed](screens/path.webp)

## The screens

### Lesson
Video or PDF, the list of lessons beside it, and a progress bar for the whole course. Videos continue from the second where the learner stopped.

![Lesson page with a PDF and the lesson list](screens/lesson.webp)

### Course completed
The last lesson closes the path.

![Panel shown when every lesson is completed](screens/finished.webp)

### Building a course
Lessons are added, ordered and filled with a YouTube video or a PDF. A course goes live only when it has lessons, and a published course cannot be deleted by accident.

![Course editor with lessons](screens/course-lessons.webp)

### Assigning it
To a whole company, one team or one person, with an optional due date. A learner sees everything that reaches them, with the earliest date.

![Assignments of a course](screens/assignments.webp)

### Adding people from Excel
The list is checked before anything is saved. Every problem is shown next to its row, and one wrong row means nothing is saved.

![Excel import with two rows that need correction](screens/excel-import.webp)

### People, companies and teams
Invite links work once and expire after seven days; learners choose their own password.

![Learner list with invitation status](screens/learners.webp)
![Companies and their teams](screens/companies.webp)

### On the phone, light and dark

![Four phone screens: sign-in, start page, lesson in dark mode, learner list](screens/phones.webp)

### Sign-in

![Sign-in page](screens/sign-in.webp)

## How it is built

- **Multi-tenant isolation:** every table is protected by row-level security in PostgreSQL, generated from one role matrix. An automated test signs in as every kind of user in two academies and tries to read, change, move and delete every row of every table.
- **Progress that can be trusted:** a video is tracked in 100 parts and only the parts that were really played count. The server refuses progress that arrives faster than anyone could watch.
- **Files:** PDFs are private and open only through links that expire after 60 seconds. The type is decided by the content of the file, not its name.
- **Accounts:** no public sign-up. The session lives in cookies that page scripts cannot read, and the server holds no key that could bypass the access rules.
- **Audit log:** written by the database itself and append-only, also for the database owner. It stores ids, never names or e-mail addresses.
- **All or nothing:** an imported list is saved in one transaction.
- **Light front end:** plain HTML, CSS and JavaScript without a framework, one self-hosted typeface, and no motion for people who switched it off on their device.
- **Stack:** Node.js and Express, Supabase (PostgreSQL, Auth, Storage), GitHub Actions, a Linux server in the EU.

Every change runs through an automated test suite (100+ tests, many of them against a real PostgreSQL) and a dependency check before it is deployed, and the deployment rolls back by itself if the health check fails. Important rules are also broken on purpose, to prove that a test notices.

## Status

In development. Courses, companies and teams, learner accounts, assignments and progress tracking are complete. Reports for academies and client companies, two-factor sign-in and the final security review come next, before launch.

## Contact

Designed and built by **[Softburn.tech](https://softburn.tech)**.
