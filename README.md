# Smart Campus Portal

A simple IT ticketing portal with role-based dashboards.

## Features
- Student dashboard: submit & view own tickets
- Technician dashboard: view all tickets, reports
- Categories: network, hardware, software
- Search/filter tickets
- Reporting: tickets per week

## Setup
1. Create virtual env:
   ```bash
   python -m venv venv

## Plain explanation of the project
Smart Campus Service Portal – Developer Walkthrough
1. Project Overview
This is a full-stack Flask web application for managing campus service tickets.
It allows students to submit support tickets, and technicians to manage, update, and report on those tickets.
The app includes user authentication, role-based access, email notifications, file attachments, user management, reporting, and more.

2. Project Structure
backend/: All backend logic (Flask app, models, database, authentication, email).
frontend/: HTML templates and static files (CSS, images, attachments).
requirements.txt: Python dependencies.
.env: Environment variables (not committed to git).
3. Key Features
A. User Registration & Authentication
Users register as "students" by default.
Secure password hashing with Werkzeug.
Login system with session management.
Role-based access: students and technicians.
B. Ticket Submission
Students submit tickets with title, category, description, email, phone, and optional file attachment.
Attachments are saved to the server.
On submission, a confirmation email is sent to the student.
C. Technician Dashboard
Technicians can view all tickets, and see student contact info and attachments.
Technicians can update ticket status, add comments, and close tickets.
When a technician updates a ticket or adds a comment, the student receives an email notification.
D. User Management
Technicians can view, search, edit, delete, and reset passwords for users.
Only technicians can promote users to technician role (students cannot self-promote).
E. Reporting
Reporting page with Chart.js visualizations (e.g., weekly open tickets).
More analytics can be added (by category, technician workload, etc.).
F. Security
All sensitive routes are protected by login and role checks.
Passwords are hashed.
Environment variables (SECRET_KEY, SMTP credentials) are never committed to git.
.env is in .gitignore.
G. Email Integration
Uses Gmail SMTP with an App Password for sending emails.
All email credentials are stored securely in environment variables.
H. Attachments
Students can upload files with their tickets.
Technicians can download/view attachments.
I. Pagination & Search
User management and ticket lists support pagination and search/filtering.
J. Deployment
App can be deployed on Render, Railway, or similar platforms.
Uses gunicorn for production.
Static and template paths are set for deployment compatibility.
4. Key Files and Their Roles
app.py: Main Flask app, all routes, and app configuration.
models.py: Database models and helper functions.
database.py: Database connection and initialization.
auth.py: Authentication and role-based decorators.
emailer.py: Email sending utility.
frontend/templates/: All HTML templates (Jinja2).
frontend/static/: CSS, images, and uploaded attachments.
requirements.txt: All Python dependencies.
.env: Environment variables (SECRET_KEY, SMTP, DB path, etc.).
5. How It Works (Flow)
User registers (as student) and logs in.
Student submits a ticket (with optional attachment).
Student receives a confirmation email.
Technician logs in and sees all tickets, with student contact info and attachments.
Technician can update status, add comments, assign tickets, or close them.
Student receives email notifications for updates/comments.
Technician can manage users (edit, delete, reset password, promote).
Reporting page shows ticket analytics with Chart.js.
All sensitive actions are protected by authentication and role checks.
6. Security & Best Practices
Passwords are never stored in plain text.
All secrets are in .env and not committed to git.
Only technicians can access sensitive management features.
Attachments are validated for allowed file types.
App is ready for deployment on modern PaaS (Render, Railway, etc.).
7. Next Steps / Extensibility
Add more analytics and reporting.
Integrate with a remote database for production.
Add more roles (e.g., admin).
Implement audit logging for all actions.
Add REST API endpoints for mobile or integrations.
Conclusion
This app is a robust, secure, and extensible platform for campus service management.
It’s ready for further development, scaling, and integration as needed.