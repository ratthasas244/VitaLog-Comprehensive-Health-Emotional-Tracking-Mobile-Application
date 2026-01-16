# VitaLog (Lifetune) - Comprehensive Health & Emotional Wellbeing Tracker

VitaLog is a sophisticated mobile application designed to function as a holistic health and emotional companion. Developed as a cross-platform solution using the Flutter framework and Firebase backend, the application enables users to monitor physical metrics and psychological states concurrently, providing actionable insights for a healthier lifestyle.

## Project Vision and Objectives
In an era where mental and physical health are equally critical, VitaLog serves as a digital bridge to help users understand their daily patterns.
- **Holistic Monitoring:** Integrating mood tracking with vital health statistics.
- **Data-Driven Insights:** Automating health recommendations based on user performance (e.g., hydration levels and sleep duration).
- **Academic Foundation:** Developed as a primary project for the Computer Science curriculum at Srinakharinwirot University (Academic Year 2024).

## Key Features
### 1. User Authentication & Security
- Secure registration and login infrastructure powered by **Firebase Authentication**.
- Persistent user sessions to ensure data privacy and seamless access.

### 2. Intelligent Health Dashboard
- Real-time display of daily progress including water intake, sleep hours, and meal frequency.
- **Personalized Insights:** An automated system that triggers feedback (e.g., "Drink more water" or "Increase sleep hours") based on predefined health thresholds.

### 3. Comprehensive Logging System
- **Mood Tracker:** Interactive UI for logging emotional states combined with specific activities and personal notes.
- **Vital Signs:** Tracking physical metrics such as weight, hydration, and sleep patterns.

### 4. Health Tools & Analytics
- **BMI Calculator:** Integrated calculator utilizing height, weight, age, and gender to provide instant Body Mass Index results and health status categories.
- **History Tracking:** A calendar-based view (utilizing TableCalendar) that allows users to retrieve and review historical records for long-term health analysis.

### 5. System Personalization
- Configurable health notification alerts.
- Data management features including the ability to reset health records.

## Technical Stack
- **Framework:** Flutter SDK (Dart Language) - for High-performance Cross-platform UI.
- **Backend-as-a-Service:**
  - **Firebase Authentication:** Managed user identification.
  - **Firebase Core:** Standardized backend connectivity.
- **Data Persistence:**
  - **SharedPreferences:** Utilized for local caching of health logs and application settings.
  - **JSON Serialization:** Structured data handling for complex object storage.
- **Architecture:** Screen-based modular architecture for maintainability and scalability.

## Project Structure
- `lib/main.dart`: Entry point and application routing.
- `lib/services/`: Backend logic and Firebase service integration.
- `lib/screens/`: 
    - `auth/`: Login and Registration screens.
    - `dashboard/`: Primary health monitoring and insight engine.
    - `logs/`: Activity and Mood detail logging.
    - `tools/`: BMI Calculator and Calendar history.
    - `settings/`: System preferences and profile management.

## Development Team
This project was developed by the following members (Computer Science, SWU):
- **Mr. Chanathip Sudsom** (Student ID: 66102010234)
- **Mr. Rattasart Chantra** (Student ID: 66102010244)
- **Mr. Korawit Choonoi** (Student ID: 66102010564)
- **Mr. Kasidis Mitruamseree** (Student ID: 66102010565)

---
*Developed under the supervision of Asst. Prof. Dr. Suphachai Thaicharoen, Faculty of Science, Srinakharinwirot University.*
