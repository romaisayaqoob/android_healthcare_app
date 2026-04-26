# Healthcare App

An Android application that connects patients with doctors. Patients can browse doctors, book appointments, and chat in real time. Doctors have a separate portal to manage appointments, view patient messages, and update their profile.

## Features

- **Patient side:** Sign up / log in, browse doctors by specialty, book appointments, real-time chat with doctors
- **Doctor side:** Dedicated login portal, manage appointment requests, view and reply to patient messages, edit profile
- **Authentication:** Firebase Auth (email & password)
- **Real-time data:** Firebase Realtime Database for messages and appointments

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Java |
| Platform | Android (min SDK 24, target SDK 36) |
| Backend / Auth | Firebase Authentication |
| Database | Firebase Realtime Database |
| UI | Material Design, ConstraintLayout, RecyclerView |

## Prerequisites

- Android Studio Hedgehog (2023.1.1) or newer
- Java 11
- Android SDK 36
- A Firebase project with Authentication and Realtime Database enabled

## Setup

1. Clone the repo
   ```bash
   git clone <your-repo-url>
   cd Healthcare
   ```

2. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
   - Enable **Email/Password** authentication
   - Create a **Realtime Database** (start in test mode for development)

3. Download `google-services.json` from your Firebase project and place it at:
   ```
   app/google-services.json
   ```

4. Open the project in Android Studio and let Gradle sync.

5. Run on an emulator or physical device (API 24+).

## Project Structure

```
app/src/main/java/com/example/healthcare/
├── SplashActivity.java          # Entry point
├── LoginActivity.java
├── SignupActivity.java
├── MainActivity.java            # Patient home (fragments)
├── HomeFragment.java
├── ScheduleFragment.java        # Patient appointments
├── MessagesFragment.java
├── DoctorDetailActivity.java    # Doctor profile + book appointment
├── ChatActivity.java            # Patient ↔ Doctor chat
├── DoctorMainActivity.java      # Doctor portal home
├── DoctorAppointmentsActivity.java
├── DoctorChatActivity.java
├── DoctorProfileActivity.java
└── DBHelper.java                # Firebase helper
```

## Environment Notes

`google-services.json` is excluded from version control (see `.gitignore`). Every developer must download their own copy from the Firebase console.
