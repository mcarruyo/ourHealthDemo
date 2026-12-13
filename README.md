# OurHealth Monitoring System: Prototype
**A smarter way to manage clinic operations.**
This is a clickable front-end prototype of the OurHealth Monitoring System, a tool designed to help healthcare clinics improve organization and manage daily operations. It demonstrates the main workflows from the project's requirements: appointment scheduling, role-based access to patient information, automated reporting, and daily data backup.
Note: This is a demonstration only. It uses made-up sample data, runs entirely in the browser, and does not store anything. Reloading the page resets it.

## Live demo
- **Demo link:**
https://mcarruyo.github.io/ourHealthDemo/

## Features
**Dashboard** - Shows today's appointment counts (Scheduled, Checked-in, Completed, Cancelled) and the next upcoming visits.
**Appointments** - Book an appointment by choosing a patient, provider, date, time and reason. The schedule lists every appointment, and each row has buttons to Check in, Complete or Cancel.
**Patients** - A patient directory. What you can see depends on your role.
**Report & Backup** - Generates a daily report and shows backup status against the 24-hour goal.

### Scheduling conflict check
The prototype blocks double-booking. If a provider already has an appointment at the same date and time, the booking is rejected with a message explaining the conflict. Cancelled appointments free up the slot.

### Role-based access (security)
Use the Signed in as dropdown to switch roles:

**Clinic Administrator Capabilities:**
- Book and manage appointments
- See patient phone numbers and medical notes
- Run a data backup
- Generate the daily report

**Healthcare Staff:**
- Book and manage appointments 
- Generate the daily report

### Report and backup
- **Daily report:** total appointments, counts by status, and active appointments per provider, with a generation time.
- **Backup:** shows hours since the last backup and whether it is On schedule or Overdue (the goal is at least once every 24 hours). Administrators can press Run backup now.

## Demo walkthrough
1. **Dashboard:** point out the live counts and the "Up next" list.
2. **Appointments:** book a new visit, then try to book the same provider at the same time to show the conflict message. Check a patient in, then complete a visit and watch the counts change.
3. **Patients:** view as Administrator, then switch to Healthcare Staff to show the restricted fields.
4. **Report & Backup:** generate the report, then run a backup as Administrator. Switch to Staff to show that backup is blocked.

## Sample data
The prototype starts with five fictional patients (Ana Torres, Ben Carter, Chloe Nguyen, David Ruiz, Elena Smith), three providers (Dr. Lopez, Dr. Patel, Nurse Kim) and four appointments dated today. No real patient information is used.

## Technology
- A single self-contained HTML file with plain HTML, CSS and JavaScript.
- No frameworks, libraries, server or database.
- Supports light and dark mode and works on desktop and mobile screens.

## Limitations of the prototype
* No real login. Roles are switched with a dropdown to demonstrate permissions.
* Data lives in memory only and is not saved between visits.
* The backup is simulated and does not copy any real data.
* The daily report is displayed on screen and cannot be exported.
* Not HIPAA-compliant. It is a design demonstration, not a production system.

## Possible next steps
* Real authentication with more roles (clinic owners/managers, patients).
* A persistent database with encrypted storage and automated nightly backups.
* Audit log of who viewed or changed patient records.
* Task lists, reminders and exportable reports for clinic managers.
