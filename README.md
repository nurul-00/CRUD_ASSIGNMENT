# CRUD Application — Flutter

<p align="center"><strong>A Flutter learning project organized into controller, model, screen, utility, and widget layers.</strong></p>

## Table of Contents
- [Overview](#overview)
- [Architecture and Organization](#architecture-and-organization)
- [Technology Stack](#technology-stack)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Run the Application](#run-the-application)
- [Quality Checks](#quality-checks)
- [Understanding CRUD](#understanding-crud)
- [Scope and Verification](#scope-and-verification)
- [Suggested Improvements](#suggested-improvements)
- [License](#license)

## Overview
This repository is a Flutter assignment project structured around a CRUD-style application. CRUD stands for **Create, Read, Update, and Delete** — the four common operations used to manage records in an application.

The source is separated into controller, model, screen, utility, and widget directories. The exact data entity, storage method, and completed CRUD operations should be confirmed from the current source code before being described as finished functionality.

## Architecture and Organization
```text
CRUD_ASSIGNMENT/
├── lib/
│   ├── controller/      # Application/controller logic
│   ├── model/           # Data model definitions
│   ├── screens/         # Application screens
│   ├── utils/           # Shared helper utilities
│   └── widgets/         # Reusable UI components
├── test/                # Flutter tests
├── pubspec.yaml         # Dependencies and SDK constraints
└── README.md
```

### Layer responsibilities
- **Controller:** coordinates application actions and state changes.
- **Model:** represents the data handled by the application.
- **Screens:** compose the main user interface.
- **Utilities:** hold small reusable helper functions.
- **Widgets:** contain UI components that can be reused across screens.

This separation helps keep presentation, data representation, and application logic from becoming tightly coupled.

## Technology Stack
- Flutter
- Dart
- Material UI
- Dart SDK constraint: `^3.9.0` (see `pubspec.yaml`)

## Requirements
- Flutter SDK with a compatible Dart SDK.
- Git.
- Android Studio or VS Code with Flutter and Dart extensions.
- An emulator or supported physical device.

Check the environment:
```bash
flutter doctor
```

## Getting Started
Clone the repository:
```bash
git clone https://github.com/nurul-00/CRUD_ASSIGNMENT.git
cd CRUD_ASSIGNMENT
```

Install dependencies:
```bash
flutter pub get
```

## Run the Application
```bash
flutter run
```

To select a specific device:
```bash
flutter devices
flutter run -d <device-id>
```

## Quality Checks
Run static analysis:
```bash
flutter analyze
```

Run automated tests:
```bash
flutter test
```

Add tests for the actual record-management operations implemented in the project. In particular, verify that a created record can be read, updated, and deleted correctly, and that invalid input is handled safely.

## Understanding CRUD
When reviewing the implementation, map each operation to the source:
- **Create:** where a new record is constructed and added.
- **Read:** where records are loaded and displayed.
- **Update:** where an existing record is changed.
- **Delete:** where a selected record is removed.

The repository's CRUD-oriented structure does not by itself prove that all four operations are implemented or persisted. Check the controllers and screens to confirm the behavior.

## Scope and Verification
This is an educational Flutter project. The README does not assume a specific database, backend API, authentication system, or business domain because those details must be established from the implementation.

## Suggested Improvements
- Document the actual entity and user workflow.
- Add form validation and clear error messages.
- Add unit tests for controller and model behavior.
- Add widget tests for each supported operation.
- Introduce a repository abstraction if persistence is needed.
- Handle loading, empty, and failure states.
- Add accessibility labels and responsive layout checks.
- Configure CI to run formatting, analysis, and tests.

## License
No explicit open-source license is currently specified. Unless a license is added, the source remains subject to the repository owner's rights. Contact the owner before reuse or redistribution.
