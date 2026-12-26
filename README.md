# SmartHealthWear

An Android and Wear OS health monitoring project: a smartwatch reads sensor data, and a phone app shows it,
stores it and reacts to possible emergencies.

Built as a university team project at Beirut Arab University.

> **Status:** the application source code is not in this repository yet. What you can read here is the project
> configuration and the database access rules. The code will be added after the team has reviewed it.

## Team

- **Hussein Nabil Akil**
- **Jad Mrad**
- **Ahmad Qasem**
- **Mohamed Fakih**

## How it is designed

```mermaid
flowchart LR
  Watch["Watch app (Wear OS)<br/>sensors, fall detection"] --> Phone["Phone app (Android, Kotlin)<br/>dashboard and alerts"]
  Phone --> DB["Firebase<br/>sign-in and per-user data"]
  Phone --> SMS["Emergency contacts<br/>SMS alert"]
  Phone --> Report["Health report<br/>written with Gemini"]
```

| Module | Planned responsibilities |
|---|---|
| `wear` | Read sensors, detect falls, show an emergency screen, sync with the phone |
| `app` | Dashboard, inactivity detection, reports, emergency contacts, consent and settings, watch data simulator |
| Firebase | Authentication and Firestore storage |

## What is in this repository

| File | What it shows |
|---|---|
| [`firestore.rules`](firestore.rules) | Everything is denied by default. A signed-in user can read and write only their own readings, reports, contacts and emergency events. |
| [`settings.gradle`](settings.gradle) | The two modules (`app`, `wear`) and the dependency repositories |
| [`build.gradle`](build.gradle) | Android Gradle Plugin 8.2.2, Kotlin 1.9.22 and Firebase plugins |

The project can't be built from this repository until the two modules are added.

## Limits

- This is a student project, not a medical device. Don't use it for medical decisions or emergencies.
- It has not been clinically tested, and this repository does not show test results yet.

## Next steps

- [ ] Add the reviewed source code of both modules
- [ ] Add screenshots with made-up health data
- [ ] Add unit tests for fall and inactivity detection
- [ ] Build automatically with GitHub Actions
