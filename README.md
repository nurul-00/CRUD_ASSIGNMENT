# CRUD App — Flutter

A Flutter learning project organized into controller, model, screen, utility, and widget layers. The repository structure indicates a CRUD-oriented application; inspect the feature screens and controllers for the exact data entity and operations implemented.

## Technology
- Flutter and Dart
- Material UI
- Dart SDK: `^3.9.0` (see `pubspec.yaml`)

## Project Structure
- `lib/controller/` — application/controller logic
- `lib/model/` — data models
- `lib/screens/` — application screens
- `lib/utils/` — shared utilities
- `lib/widgets/` — reusable UI components
- `test/` — Flutter tests

## Setup
```bash
git clone https://github.com/nurul-00/CRUD_ASSIGNMENT.git
cd CRUD_ASSIGNMENT
flutter pub get
flutter run
```

## Quality Checks
```bash
flutter analyze
flutter test
```

## Notes
This is an educational project. Confirm the exact CRUD entity, persistence mechanism, and supported operations from the source before describing it as production-ready. No license is currently specified.
