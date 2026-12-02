# AetherNet+ — Android Mesh Networking — technology and skills inventory

Based on inspected local source and dependency/build manifests, 2 December 2026. A configured dependency is not a claim of runtime validation or professional mastery.

## Technologies

- Kotlin 2.1.0, Java/JVM target 17, Jetpack Compose, Material 3, Navigation Compose, and Android lifecycle/ViewModel components.
- Hilt 2.56, KSP, Room 2.6.1, DataStore, Coroutines/Flow, WorkManager, and Android biometric APIs.
- Retrofit 2.11, OkHttp 4.12, Gson, Kotlin serialization, Nearby Connections, and Android Bluetooth/Wi-Fi APIs.
- Gradle wrapper 8.13, Android Gradle Plugin 8.9.1; minimum API 28, compile SDK 36, target SDK 35.
- JUnit, MockK, MockWebServer, Espresso, and Compose test dependencies are configured; their presence does not establish test coverage.

## Engineering skills represented

- Native Android UI and application architecture.
- Asynchronous state management, dependency injection, persistence, and background-work organization.
- Peer discovery, transport abstractions, routing concepts, retries, and store-and-forward components.
- REST/WebSocket clients and cloud/local synchronization design.
- Device-capability and permission handling; security integration remains development work rather than an audited guarantee.

Read the README validation section for the actual checks and limitations. Implementation source is not included in this showcase.
