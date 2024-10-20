# Welcome to the Gym Management System

This project is a Gym Management System built using Angular as the frontend framework and various other supporting technologies like Spring Boot on the backend, PostgreSQL, and AWS for hosting. The frontend offers a user-friendly interface for gym members and staff, allowing them to manage memberships, workouts, schedules, and more.

# Features

* User Authentication: Secure login and registration functionality with JWT-based authentication.
* Membership Management: Track and manage user memberships, renewals, and payments.
* Workout Scheduling: Users can book and schedule workouts and gym sessions.
* QR Code Integration: QR codes for secure check-ins and access to gym services.
* Notifications: Real-time notifications for important gym-related updates.
* Multi-language Support: Support for multiple languages using ngx-translate.
* Pagination: Large lists are paginated for easy browsing.

# Technologies Used

* Angular: Frontend framework for building dynamic and responsive user interfaces.
* Spring Boot: Backend framework for API development and business logic.
* PostgreSQL: Relational database for storing user, membership, and workout data.
* AWS: Cloud infrastructure used to host the backend and database.
* Angularx-QRcode: Library for generating QR codes.
* Ngx-pagination: Module for adding pagination to list views.
* Angular Notifier: Provides a flexible notification system to inform users about important events.
* Translate Module: Enables support for multi-language translations.

Project Structure

This Angular project is organized in a modular format to promote scalability and ease of maintenance:

```sql

src/
|-- app/
|   |-- interceptor/
|   |   |-- auth.interceptor.ts    // Handles HTTP request interception for authentication
|   |-- service/
|   |   |-- authentication.service.ts  // Manages user authentication
|   |   |-- user.service.ts            // Manages user-related functionality
|   |   |-- workout.service.ts         // Manages workout-related functionality
|   |   |-- membership.service.ts      // Manages membership-related functionality
|   |-- components/
|   |   |-- login/                   // Login page
|   |   |-- register/                // Registration page
|   |   |-- user/                    // User profile page
|   |   |-- workout/                 // Workout management page
|   |   |-- membership/              // Membership management page
|   |   |-- landing-page/            // Landing page component
|   |   |-- coach-schedule/          // Coach schedule component
|   |-- app.module.ts                // Main app module
|   |-- app.component.ts             // Root component
|-- assets/
|   |-- i18n/                        // JSON files for translations
|-- environments/                    // Environment configurations

```

# Setup Instructions

## Prerequisites

Ensure you have the following software installed:

* Node.js (version 12 or higher)
* Angular CLI (version 10 or higher)
* PostgreSQL (for database setup)

## Installation

Clone the repository:

```bash
git clone https://github.com/your-repo/gym-management-system.git
```

Navigate to the project directory:

```bash
cd gym-management-system
```
Install dependencies:

```bash
npm install
```
Set up the environment configuration:

Modify the environment variables in the src/environments directory to match your backend API settings and other required configurations.

Run the application:
```
bash
ng serve
```
The app will be available at http://localhost:4200/.
