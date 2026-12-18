# GigTask – Gig Worker Task Management App

A Flutter-based task management application designed to help gig workers organize their daily work, manage deadlines, track task progress, and stay productive.

GigTask provides a centralized dashboard where users can create, update, view, filter, sort, and manage their tasks. It uses Firebase Authentication for secure user access and Cloud Firestore for real-time task data storage.

---

## Overview

Managing multiple tasks and deadlines can become difficult without a proper tracking system. GigTask solves this problem by providing a simple and organized platform where users can manage their work from one place.

Each user has a personal task workspace. Tasks are stored separately according to the authenticated user's Firebase UID, ensuring that users can access only their own task data.

## Features

### 1. User Authentication
- User registration using email and password.
- Secure login and logout.
- Firebase Authentication integration.
- Protected application routes.
- User-specific task access.

### 2. Task Management (CRUD)
Users can manage their tasks through the following operations:

| Operation | Functionality |
|---|---|
| Create | Add a new task with its details. |
| Read | View task information and task lists. |
| Update | Edit existing task details. |
| Delete | Remove tasks that are no longer needed. |

Each task includes:
- Task title
- Description
- Due date
- Priority level
- Completion status
- Creation timestamp
- Last updated timestamp
- Unique task ID

### 3. Dashboard
The dashboard provides an overview of task progress, including:

- Total tasks
- Pending tasks
- Completed tasks
- Overdue tasks

Users can quickly understand their workload and track their progress.

### 4. Task Priority Management
Tasks can be organized into three priority levels:

- **High** – Tasks that require immediate attention.
- **Medium** – Tasks with normal importance.
- **Low** – Tasks with lower urgency.

### 5. Task Filtering and Sorting
- Filter tasks by priority.
- Filter tasks by completion status.
- Sort tasks by due date in ascending order.

### 6. Task Status Tracking
Users can update task completion status and distinguish between pending and completed work.

Overdue tasks can be identified using their due dates and completion status.

### 7. Responsive User Interface
- Built with Flutter and Material 3.
- Light and dark themes.
- Responsive layouts.
- Loading, empty, and error states.
- Reusable UI components.

---

## Screens and Application Workflow

The application follows this general workflow:

1. User opens the application.
2. User registers or logs in.
3. Firebase Authentication verifies the user.
4. The user is redirected to the dashboard.
5. The dashboard displays the user's task information.
6. The user can create, edit, view, delete, filter, and sort tasks.
7. Task changes are stored in Cloud Firestore.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-platform application development |
| Dart | Application programming language |
| Firebase Authentication | User registration and login |
| Cloud Firestore | Cloud database for task storage |
| flutter_bloc | State management |
| Equatable | Value equality for BLoC states and events |
| GoRouter | Application navigation and protected routes |
| Material 3 | User interface design |
| intl | Date formatting |

---

## Architecture

GigTask follows **Clean Architecture** with a feature-based folder structure.

The application separates presentation, business logic, and data operations to improve maintainability, testability, and scalability.

```text
lib/
│
├── app/
│   ├── App composition
│   ├── Routing
│   └── Theme state
│
├── core/
│   ├── Firebase initialization
│   └── Shared configurations
│
├── features/
│   │
│   ├── auth/
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   │
│   └── tasks/
│       ├── data/
│       ├── domain/
│       └── presentation/
│
└── shared/
    └── Reusable widgets

test/
└── Unit and widget tests
```

### Architecture Layers

**Presentation Layer**
- Login and registration screens.
- Dashboard and task screens.
- Task forms and reusable widgets.
- BLoC state management.

**Domain Layer**
- Business entities.
- Repository contracts.
- Use cases.
- Application business logic.

**Data Layer**
- Firebase Authentication data source.
- Cloud Firestore data source.
- Data models and serialization.
- Repository implementations.

---

## Firebase Integration

GigTask uses Firebase services for authentication and cloud data storage.

### Firebase Authentication

Email and Password authentication is used to register and authenticate users.

### Cloud Firestore Database Structure

Each authenticated user has a separate task collection.

```text
users/
  {userId}/
    tasks/
      {taskId}/
        title
        description
        dueDate
        priority
        isCompleted
        createdAt
        updatedAt
```

### Firestore Security

Firestore security rules restrict access to authenticated users and their own user-specific data.

The application uses the following access condition:

```javascript
request.auth != null && request.auth.uid == userId
```

This prevents users from accessing another user's task collection through Firestore requests.

The rules are maintained in `firestore.rules`.

---

## Getting Started

Follow these steps to run GigTask locally.

### Prerequisites

Install the following:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Git
- Firebase account

Check your Flutter installation:

```bash
flutter doctor
```

### 1. Clone the Repository

```bash
git clone https://github.com/AnshRana05/TaskManager.git
```

### 2. Navigate to the Project

```bash
cd TaskManager
```

### 3. Install Dependencies

```bash
flutter pub get
```

### 4. Configure Firebase

The project is configured for the Firebase project `gig-task-app`.

For your own Firebase project:

1. Create a project in the Firebase Console.
2. Enable Email/Password under Authentication → Sign-in method.
3. Create a Cloud Firestore database.
4. Install and configure the Firebase CLI.
5. Install FlutterFire CLI.
6. Run:

```bash
flutterfire configure
```

7. Select your Firebase project and the platforms you want to support.
8. Ensure the generated Firebase configuration is available in the project.

For Android, verify that `google-services.json` is configured for your Android app.

### 5. Configure Firestore Security Rules

Deploy the included rules using:

```bash
firebase deploy --only firestore:rules
```

Ensure Firebase CLI is logged in and connected to the correct Firebase project before deployment.

### 6. Run the Application

For Chrome:

```bash
flutter run -d chrome
```

For Android:

```bash
flutter run
```

---

## Testing and Code Quality

Run the following commands to verify the application.

### Run Tests

```bash
flutter test
```

### Analyze Dart Code

```bash
flutter analyze
```

### Format Dart Code

```bash
dart format .
```

---

## Supported Platforms

Firebase configuration is currently generated for:

- Android
- iOS
- Web

Desktop Firebase configuration for Windows, macOS, and Linux is not currently included.

---

## Project Goals

This project demonstrates practical implementation of:

- Flutter application development.
- Firebase Authentication.
- Cloud Firestore integration.
- CRUD operations.
- BLoC state management.
- Clean Architecture.
- Protected navigation.
- User-specific database access.
- Responsive Material 3 UI.
- Unit and widget testing.

---

## Future Improvements

Potential enhancements include:

- Push notifications for upcoming deadlines.
- Recurring tasks and reminders.
- Task search functionality.
- Task categories and labels.
- Calendar-based task management.
- Analytics and productivity reports.
- Offline-first task synchronization.

---

## Author

**Ansh Rana**

BCA (Hons.) – Parul University

GitHub: [@AnshRana05](https://github.com/AnshRana05)

Project Repository: [TaskManager](https://github.com/AnshRana05/TaskManager)

---

## License

This project is developed as part of a Flutter Developer Internship assignment.

