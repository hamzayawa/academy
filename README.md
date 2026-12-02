# JAMB Academy: coaching and CBT platform

**Live site: [yawatech.com.ng](https://yawatech.com.ng)**

An all-in-one platform for a UTME (JAMB) coaching centre: admissions, fees, classes, computer-based mock exams with
online supervision, a mastery engine that tracks each student's weak topics, and a portal for parents.

> The source code is private. This repository shows what the platform does.

![Landing page](screenshots/landing.png)

## What it does

**Admissions and fees**
- Online applications with subject choices, approval by staff, and enrolment with a student number
- Invoices, instalments and receipts; cash, transfer and POS payments with a second person verifying
- Online payment through Monnify (card, bank transfer, USSD), confirmed with the gateway before crediting

**Teaching**
- Weekly timetable, class registers with a rotating QR check-in code, and attendance reports
- Lessons with video and files, and auto-marked assignments

**Computer-based exams**
- UTME-style timed mocks on a computer, with papers drawn from a reviewed question bank
- Full-screen lock, tab-switch detection and webcam snapshots, with guardian consent for under-18s
- A live invigilator board: who is writing, who is offline, incidents, and messages to candidates

**Learning analytics**
- Topic mastery for every student, worked out from all their answers, with recent answers counting more
- An automatic weekly study plan from each student's weakest topics, which tutors can adjust
- At-risk alerts for falling scores, low attendance, inactivity and missed assignments, with a Monday summary email

**Families**
- Guardian portal with sign-in by phone number and a one-time SMS code
- Text messages through Termii: absence alerts, mock results, receipts, fee reminders and a weekly report

## Screens

| Student dashboard | Staff home |
|---|---|
| ![Student dashboard](screenshots/student-dashboard.png) | ![Staff home](screenshots/staff-home.png) |

| Profile | On a phone |
|---|---|
| ![Profile](screenshots/profile.png) | ![Landing page on a phone](screenshots/landing-mobile.png) |

## Built with

Laravel (PHP 8.3) · PostgreSQL · React with TypeScript (Vite) · Nginx on AWS EC2 · encrypted backups to S3 ·
Brevo email · Monnify payments · Termii SMS

## Contact

For a demo or enquiries, visit [yawatech.com.ng](https://yawatech.com.ng).
