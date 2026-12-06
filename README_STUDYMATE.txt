STUDYMATE - ANDROID PROJECT
Package: com.praveen.studymate

WHAT IS INCLUDED
- Compose-based student dashboard with progress overview
- On-device demo sign-in/profile and sign-out
- Study planner: add and remove study sessions
- Task manager: add, edit, search, complete and delete tasks
- Notes: create, edit, search and delete notes
- Offline StudyMate Tutor with starter explanations and study guidance
- Light/dark appearance setting
- Local persistence for tasks, notes, planner sessions and profile using Android SharedPreferences
- Scrollable lists and bottom navigation

IMPORTANT LIMITATIONS / SETUP
1. This is a local-first prototype. User data stays on this device and is not synced to a server.
2. The sign-in screen is a demo profile gate, NOT secure production email/password authentication.
3. Google Sign-In and Firebase authentication/cloud sync require a Firebase project, app registration, SHA fingerprints, google-services.json and OAuth setup. Those credentials cannot be generated from the supplied project.
4. The AI Tutor currently provides offline rule-based starter guidance. Live AI requires a secure backend endpoint and server-side API key. Do not put a private AI API key in the Android app.
5. Build verification could not be completed in this environment because the Gradle wrapper distribution could not be downloaded (network/DNS unavailable). Open the project in Android Studio, allow Gradle sync, then run the app. If Android Studio reports a build error, share the Build Output text and it can be corrected.

OPENING THE PROJECT
- Extract the ZIP.
- In Android Studio choose File > Open.
- Select the extracted StudyMate folder (the folder containing settings.gradle.kts).
- Wait for Gradle sync, then choose the app run configuration and press Run.
