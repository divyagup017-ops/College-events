College Event Management System
A clean, responsive, web-based College Event Management System built as a university academic project for St. Xavier's Institute of Technology. This portal centralizes campus event discovery, student registrations, and coordinator administration in a single-page application without requiring a complex backend.
Project Overview
Traditionally, college event announcements rely on physical notice boards or scattered messaging groups, making it difficult for students to track schedules and for coordinators to manage participant lists. This project solves that problem by providing an intuitive web interface where:
Students can browse upcoming college events, search by keyword or venue, view event details, and register online using their University Roll Number.
Event Coordinators (Admins) can view dashboard statistics, create new events, update existing event details, delete outdated events, and inspect registered student records.
Key Features
1. Public Student Portal
Home Page: Features the college branding, welcome banner, live summary counters, and a preview of featured upcoming events.
Events Directory: Displays all scheduled events in clean, responsive cards with a real-time search bar (filter by event name, venue, or description).
Event Details View: Shows the event poster, date, time, venue, organizing committee, current participant count, and full description.
Online Student Registration: Simple form capturing Student Name, University Roll Number, Email, Phone Number, and Event Selection with instant registration confirmation.
About Page: Outlines the project objectives, architecture, and Student Activity Center contact details.
2. Admin Dashboard
Live Statistics: Displays total events, upcoming events, and total student registrations.
Full CRUD Event Management: Add new events, edit existing event details, or delete events via a clean modal interface.
Registration Tracking: View a structured table of all registered students along with their roll numbers, contact details, and chosen events.
Sample Data Reset: One-click reset option to restore default sample events during project demonstrations.
Pre-Loaded Sample Events
The application comes pre-populated with 6 realistic campus events:
1. Symphony 2026 — Annual Fest
2. TechVista — Technical Symposium
3. Annual Sports Day
4. Rhythm & Roots — Cultural Night
5. CodeSprint — Coding Competition
6. Aarambh — Fresher's Party
Technology Stack
HTML5: Semantic structure for multi-view navigation and accessible forms.
Tailwind CSS (CDN): Modern, responsive utility-first styling for desktop and mobile devices.
Vanilla JavaScript (ES6+): Client-side view routing, dynamic search filtering, form handling, and CRUD operations.
Browser localStorage: Lightweight client-side data persistence so newly added events and student registrations remain saved across page reloads.
How to Run the Project
No installation, build tools, or backend server setup is required:
1. Download or Clone this repository to your device.
2. Open the index.html file in any modern web browser (Chrome, Edge, Safari, or Firefox).
3. Alternatively, view the live hosted version via GitHub Pages (https://<your-username>.github.io/<repository-name>/).
Project Structure
