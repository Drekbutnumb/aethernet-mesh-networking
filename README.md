<div align="center">

# AetherNet+ — Android Mesh Networking

### Exploring communication between nearby Android devices.

**Project showcase · Drekbutnumb**

Kotlin 2.1 · Jetpack Compose · Hilt · Room · Coroutines/Flow · Retrofit · Nearby Connections

[Overview](#overview) · [Engineering](#engineering-work) · [Architecture](#architecture) · [Validation](#validation)

</div>

---

## Overview

A native Android mesh-networking development project that brings together peer discovery, multiple local wireless transports, messaging, file-transfer components, routing logic, and cloud connectivity.

This package presents the project without including its application source, credentials, private records, or executable build artifacts. Source access can be discussed separately with the project owner.

## Engineering work

| Area | Project scope |
| :--- | :--- |
| **Native experience** | Compose screens for discovery, messaging, friends, network monitoring, and settings. |
| **Transport abstraction** | Wi-Fi Direct, Wi-Fi Aware, Bluetooth Classic, Bluetooth LE, Nearby, and hotspot implementations. |
| **Messaging and transfer** | Persistence, delivery/retry components, store-and-forward logic, chunking, and transfer-control interfaces. |
| **Routing and adaptation** | Route scoring, routing modules, transport-quality heuristics, and Q-table logic. |
| **Cloud integration** | Account/session components, REST clients, WebSocket chat, and synchronization. |

## Design challenges

### Variable device capabilities

Represent different radios and device conditions within transport-selection logic.

### Application state

Connect asynchronous networking and persistence to observable screen state.

### Connectivity changes

Model reconnection, retries, routing, and file-transfer behavior as separate responsibilities.

## Architecture

```mermaid
flowchart TD
    UI[Compose screens and ViewModels] --> REPO[Repositories and services]
    REPO --> DB[(Room and preferences)]
    REPO --> CLOUD[Cloud clients]
    REPO --> MESH[Discovery and messaging]
    MESH --> ROUTE[Routing and orchestration]
    ROUTE --> RADIO[Local wireless transports]
```

## Validation

The source and Gradle configuration were inspected. The project declares minimum Android API 28, compile SDK 36, target SDK 35, and JVM target 17. The checked-in tests inspected were starter examples. No build, physical mesh test, delivery-reliability measurement, or security audit was performed during the documentation review.

## Current boundaries

This is a development project. Radio support and permission behavior vary by device and Android version. Cryptographic components exist, but some helper paths remain placeholders; end-to-end security is not claimed.

## Technologies

- Kotlin 2.1.0, Java/JVM target 17, Jetpack Compose, Material 3, Navigation Compose, and Android lifecycle/ViewModel components.
- Hilt 2.56, KSP, Room 2.6.1, DataStore, Coroutines/Flow, WorkManager, and Android biometric APIs.
- Retrofit 2.11, OkHttp 4.12, Gson, Kotlin serialization, Nearby Connections, and Android Bluetooth/Wi-Fi APIs.
- Gradle wrapper 8.13, Android Gradle Plugin 8.9.1; minimum API 28, compile SDK 36, target SDK 35.
- JUnit, MockK, MockWebServer, Espresso, and Compose test dependencies are configured; their presence does not establish test coverage.

## Engineering skills

- Native Android UI and application architecture.
- Asynchronous state management, dependency injection, persistence, and background-work organization.
- Peer discovery, transport abstractions, routing concepts, retries, and store-and-forward components.
- REST/WebSocket clients and cloud/local synchronization design.
- Device-capability and permission handling; security integration remains development work rather than an audited guarantee.

## Technical discussion

Android architecture, native UI development, asynchronous state management, local networking, persistence, dependency injection, and multi-transport system design.

For a technical interview, the project can be discussed through its domain model, architecture, trade-offs, failure handling, test strategy, and recorded limitations. Implementation access is a separate decision; this page does not promise public source availability.

[Project owner](https://github.com/Drekbutnumb) · [Existing project page](https://github.com/Drekbutnumb/AetherNet5) · [Presentation rights](RIGHTS.md)
