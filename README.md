<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Student Task Manager — Flutter & Dart Academic Task Management App. Plan assignments. Track priorities. Stay on schedule." width="100%">
</p>

<p align="center">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-Material 3-007BA7?style=flat-square&labelColor=050505&logo=flutter&logoColor=F8FAFC">
  <img alt="Dart" src="https://img.shields.io/badge/Dart-3.x-00A6D6?style=flat-square&labelColor=050505&logo=dart&logoColor=F8FAFC">
  <img alt="Provider" src="https://img.shields.io/badge/State-Provider-8B5CF6?style=flat-square&labelColor=050505">
  <img alt="Responsive" src="https://img.shields.io/badge/Layout-Phone%20%26%20Tablet-FF2D75?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A responsive Flutter mobile application for organizing academic tasks, tracking completion status, and managing deadlines.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-mobile-ui-state-architecture">Mobile UI & State Architecture</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Students juggle lectures, lab submissions, assignments, and exam deadlines across scattered notes and messaging threads.

The challenge is not writing down tasks. It is having a fast, distraction-free mobile workflow that answers:

**What is due next? Which tasks are high priority? What have I already completed?**

---

## ◆ The solution

Student Task Manager brings academic task creation, validation, priority tagging, and completion tracking into a responsive Flutter application:

- Create, inspect, edit, and delete academic tasks across dedicated screens
- Validate task inputs cleanly with Flutter `Form` and `TextFormField`
- Reactive state updates powered by `ChangeNotifierProvider` (`TaskProvider`)
- Adaptive phone list and wide-screen grid layouts
- Priority and status indicator chips (`PriorityChip`, `StatusChip`, `TaskCard`)
- System-aware light and dark Material themes with Google Fonts
- HTTP API integration showcase screen (`ApiDemoScreen` using `package:http`)

```text
Add Task Form
       ↓
Input Validation
       ↓
TaskProvider State Update
       ↓
Responsive Home Grid / List
       ↓
Task Details & Edit
       ↓
Completion Tracking
       ↺
```

Built cleanly in Dart with modular models, providers, screens, reusable widgets, and 10 documented Flutter lab experiments in `docs/`.

---

## ◆ How it works

<p align="center">
  <b>Add → Validate → Store → Filter → Edit → Complete</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Home Dashboard**

Adapts seamlessly between a compact mobile list and a multi-column wide grid (`HomeScreen`).

</td>
<td width="33%" valign="top">

**Task Creation**

Validates title, subject, due date, and priority before committing to `TaskProvider` (`AddTaskScreen`).

</td>
<td width="33%" valign="top">

**Details & Editing**

Inspect full task metadata and update status or details cleanly (`TaskDetailsScreen`, `EditTaskScreen`).

</td>
</tr>
<tr>
<td valign="top">

**Priority & Status Chips**

Visualizes urgency and completion progress with reusable `PriorityChip`, `StatusChip`, and `TaskCard` widgets.

</td>
<td valign="top">

**Provider State Sync**

Propagates adds, edits, toggles, and deletions across all routes via `ChangeNotifierProvider`.

</td>
<td valign="top">

**REST API Integration**

Demonstrates asynchronous HTTP data fetching and JSON model parsing (`ApiUser`, `ApiDemoScreen`).

</td>
</tr>
</table>

---

## ◆ Mobile UI & State Architecture

The Flutter codebase separates domain models, reactive state, screens, and reusable UI widgets:

- `lib/models/task.dart` & `lib/models/api_user.dart` define strongly typed data models.
- `lib/services/task_provider.dart` centralizes task mutations via `ChangeNotifier`.
- `lib/utils/themes.dart` provides `AppThemes.lightTheme` and `AppThemes.darkTheme` with `ThemeMode.system`.
- `docs/experiment_01.md` through `docs/experiment_10.md` map mobile app concepts to academic lab milestones.

```text
AddTaskScreen (Form Validation)
  -> TaskProvider.addTask(Task)
  -> notifyListeners()
  -> HomeScreen (Adaptive ListView / GridView)
  -> TaskDetailsScreen / EditTaskScreen
```

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/provider-state.svg" alt="Provider Reactive Store" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/responsive-ui.svg" alt="Phone & Wide Grid UI" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Student Task Manager Workflow" width="100%">
</p>

Every task action flows through `TaskProvider`, keeping the home list, detail screen, and edit form synchronized without boilerplate.

---

## ◆ Why Student Task Manager

Academic planners often either overwhelm students with enterprise project-management clutter or lack proper form validation and responsive layouts.

Student Task Manager focuses on clean Flutter fundamentals: structured state management, reusable UI components, and adaptive layout across devices.

**One screen flow. Clear priorities. Reliable academic tracking.**

---

## ◆ Product

### Task Screens (`lib/screens/`)

Includes `HomeScreen` (`/`), `AddTaskScreen` (`/add-task`), `EditTaskScreen` (`/edit-task`), `TaskDetailsScreen`, and `ApiDemoScreen` (`/api-demo`).

### Reusable Widgets (`lib/widgets/`)

Provides `TaskCard`, `PriorityChip`, `StatusChip`, and `CustomButton` styled via `AppThemes`.

### Lab Documentation (`docs/`)

Contains `SYLLABUS_MAPPING.md` and `experiment_01.md` through `experiment_10.md` documenting each Flutter concept.

### Screenshots

<table>
<tr>
<td width="50%" valign="top" align="center">
<img src="./docs/preview/example_home_grid_wide.png" alt="Wide grid home layout" width="100%">
<br/>
<sub>Wide Screen Grid View</sub>
</td>
<td width="50%" valign="top" align="center">
<img src="./docs/preview/example_home_list_phone.png" alt="Mobile list view" width="100%">
<br/>
<sub>Mobile List View</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top" align="center">
<img src="./docs/preview/example_add_task_validation.png" alt="Add task form validation" width="100%">
<br/>
<sub>Form Validation Flow</sub>
</td>
<td width="50%" valign="top" align="center">
<img src="./docs/screenshots/flutter_phone_example.jpeg" alt="Flutter device preview" width="100%">
<br/>
<sub>Device Preview</sub>
</td>
</tr>
</table>

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Framework | Flutter (Material Design) |
| Language | Dart (SDK ^3.13.0) |
| State Management | Provider (`provider: ^6.1.2`) |
| Networking | HTTP (`http: ^1.2.0`) |
| Typography & Icons | Google Fonts (`^9.0.0`), Cupertino Icons |
| Tooling & Lints | Flutter Lints (`^6.0.0`), Flutter Test |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Student Task Manager System Architecture" width="100%">
</p>

- Cleanly layered under `lib/` into `models/`, `services/`, `screens/`, `widgets/`, and `utils/`.
- Responsive rendering verified across both compact phone viewports and wide grid layouts (`docs/preview/`).

---

## ◆ Local Setup & Usage

```bash
git clone https://github.com/pothireddybhavyasri/student_task_manager.git
cd student_task_manager
flutter pub get
flutter analyze
flutter test
flutter run
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/student_task_manager**](https://github.com/pothireddybhavyasri/student_task_manager)

---

## ◆ Built with purpose

> **Students do not need bloated productivity suites. They need a fast, dependable task companion built around academic deadlines.**

**One provider. One responsive UI. One clear schedule.**
