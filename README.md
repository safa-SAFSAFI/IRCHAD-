# IRCHAD Maintenance – Android app

Native Android app for the technicians who maintain **IRCHAD**, a smart indoor navigation system for visually impaired users. Technicians use it to monitor navigation devices, diagnose faults, plan and log interventions, and receive real-time alerts.

The REST and WebSocket API lives in **[IRCHAD_Backend](https://github.com/safa-SAFSAFI/IRCHAD_Backend)** (NestJS, Prisma, PostgreSQL).

## Features

- **Authentication**: JWT sign-in, token validation, session stored with DataStore
- **Device monitoring**: device list with status filters, device details and diagnostic info
- **Live location**: tracks a device user's position on an OpenStreetMap map (osmdroid) over a WebSocket
- **Interventions**: create, update and browse interventions, with a calendar view
- **Real-time alerts**: Socket.IO notifications with system notifications on the phone
- **Account**: profile and password management

## Tech stack

| Layer | Libraries |
|---|---|
| UI | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM (ViewModels + repositories), Kotlin coroutines |
| Networking | Retrofit, OkHttp, Gson, Socket.IO client, OkHttp WebSocket |
| Maps | osmdroid |
| Storage | Jetpack DataStore |

Min SDK 24, target SDK 35.

## Project structure

```
app/src/main/java/com/example/irchadmaintenance/
├── api/          # Retrofit services (auth, users, devices, interventions)
├── data/         # Domain models and API DTOs
├── repository/   # Data access for each feature
├── viewmodels/   # Screen state and business logic
├── network/      # WebSocket listener for live location
├── navigation/   # Navigation graph and destinations
└── ui/           # Compose screens, components and theme
```

## Screenshots

<!-- Add 3–4 screenshots here (sign-in, device list, device details, interventions), e.g.:
<p float="left">
  <img src="docs/devices.png" width="220" />
  <img src="docs/device-details.png" width="220" />
  <img src="docs/interventions.png" width="220" />
</p>
-->

## Running locally

1. Start the [backend](https://github.com/safa-SAFSAFI/IRCHAD_Backend) (it runs on port 3000).
2. In `app/src/main/java/com/example/irchadmaintenance/api/Client.kt`, set `BASE_URL` to your machine's local IP, e.g. `http://192.168.1.10:3000`.
3. Open the project in Android Studio and run it on an emulator or a device on the same network.

## Context

Built as a team project at ESI Algiers (Feb.–Jun. 2025).
