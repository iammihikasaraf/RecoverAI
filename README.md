# RecoverAI – Intelligent Post-Discharge Care Companion

RecoverAI is a HealthTech platform that transforms post-hospital recovery into a predictive, proactive, and personalized process by connecting patients, caregivers, and doctors through a seamless, real-time care ecosystem.

---

## Problem Statement

Post-discharge recovery is often unstructured and poorly monitored, leading to:
* Low adherence to recovery plans
* Delayed symptom reporting
* Lack of coordination between patients, caregivers, and doctors
* Increased risk of complications and hospital readmissions

---

## Solution

RecoverAI creates a seamless connected recovery loop by integrating:
* Patients (daily tracking & logging)
* Caregivers (monitoring & alerts)
* Doctors (insights & intervention)
The platform enables continuous monitoring, simplified interaction, and intelligent decision-making beyond hospital care.

---

## Key Features

### Patient Dashboard
* Personalized daily recovery plan (medication, diet, exercise)
* Zero-typing symptom logger with pre-listed symptoms
* Severity slider (color-coded + numbered)
* Simple task completion tracking

### Caregiver Dashboard
* Multi-patient monitoring capability
* Adherence tracking (with visual pie chart)
* Real-time alerts for missed tasks & symptoms
* Reminder system (medication, exercise, logging)
* 7-day symptom trend visualization
* Backup caregiver support for continuity

### Doctor Dashboard
* Patient summary card (diagnosis, timeline, recovery duration)
* Recovery Analysis (AI-powered)
* Expected vs Actual recovery comparison
* Risk of Relapse Detection (AI-powered)
* Based on symptom ↑ + adherence ↓
* Action-required insights
* Follow-up scheduling system (calendar + time slots)
* Multi-patient management

### AI & Intelligence

* RecoverAI uses a rule-based intelligent system to simulate clinical decision support:
* Analyzes symptom trends + adherence patterns
* Classifies risk as Low / Moderate / High
* Generates actionable insights for doctors
* Visualizes recovery progress vs expected trajectory

### System Design Highlights
* Role-based triple dashboard triple login system (Patient / Caregiver / Doctor)
* Real-time shared data layer across all dashboards
* Modular architecture with independent functional components
* Secure linkage-based access system
* Scalable cloud-based backend

---

## Tech Stack
Frontend
* Flutter (Dart) – Cross-platform mobile & web app
UI Libraries
* fl_chart – Data visualizations
* table_calendar – Appointment scheduling
Backend & Database
* Firebase – Authentication & backend services
* Cloud Firestore – Real-time NoSQL database
Core Capabilities
* Real-time data synchronization
* Multi-user role-based access
* AI-driven trend analysis

---

## Prerequisites

| Tool | Version | Install Guide |
|------|---------|---------------|
| *Flutter SDK* | ≥ 3.11.3 | [flutter.dev/get-started/install](https://docs.flutter.dev/get-started/install) |
| *Dart SDK* | Bundled with Flutter | — |
| *Chrome* | Latest | Required for running the web prototype |
| *Git* | Any recent version | [git-scm.com](https://git-scm.com/) |

> *Note:* For the current web prototype, Chrome is sufficient. Android Studio / Xcode are only needed if you plan to run on a physical device or emulator.

Verify your setup:

bash
flutter doctor


---

## Setup

### 1. Clone the repository

bash
git clone https://github.com/iammihikasaraf/RecoverAI.git
cd RecoverAI


### 2. Install dependencies

bash
flutter pub get


### 3. Firebase Configuration

The project uses *Firebase Core* and *Cloud Firestore*. A firebase_options.dart file is already included under lib/.

- If you are running with the existing configuration, *no extra setup is needed*.
- If you need to set up a new Firebase project:
  1. Create a project at [console.firebase.google.com](https://console.firebase.google.com/).
  2. Enable *Cloud Firestore* in the Firebase console.
  3. Run the FlutterFire CLI to generate new config:
     bash
     dart pub global activate flutterfire_cli
     flutterfire configure
     

---

## How to Run

### Run on Chrome (Recommended Web Prototype)

To launch the app with web renderer (CanvasKit or HTML):

bash
flutter run -d chrome


### Run on a connected Android device / emulator

bash
flutter run -d android


### Run on iOS simulator (macOS only)

bash
flutter run -d ios


### Build a release web bundle

bash
flutter build web


---

## Workflow
* Patient logs symptoms & completes tasks
* Data is stored and synced in real time
* Caregiver monitors adherence & receives alerts
* System analyzes trends for risk detection
* Doctor receives insights and takes action

---

## Future Scope
* Integration with Electronic Health Records (EHRs)
* Wearable & IoT integration for automated health tracking
* Advanced machine learning models for improved predictions
* Deployment across hospitals, clinics, and telemedicine platforms

## Impact
* Improves patient adherence and engagement
* Enables early detection of complications
* Reduces hospital readmissions
* Enhances coordination between stakeholders
* Makes recovery accessible, trackable, and intelligent

---

## Team Members

+ Mihika Saraf
+ Shagun Pathak

---
