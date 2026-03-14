# Flightscry

A proof-of-concept Android application for [Skyscanner](https://www.skyscanner.net/) that displays a user's flight itinerary. Built using **Backpack**, Skyscanner's custom UI library, to demonstrate a clean and visually consistent flight information interface.

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [UI Components](#ui-components)
- [Backpack Integration](#backpack-integration)

## Overview

Flightscry is a prototype mobile application designed to showcase the user interface for viewing flight itineraries. The app displays dummy data to emulate a hypothetical user's upcoming flight, including:

- **Flight Information** - Flight number, airline, and date
- **Departure Details** - Airport code, city name, departure time, terminal, and gate
- **Arrival Details** - Airport code, city name, arrival time, terminal, and gate

This PoC focuses purely on the UI layer using Backpack components. Backend integration with Skyscanner's infrastructure is planned for future development.

## Screenshots

The application displays three cards in a vertically scrollable layout:

```
+----------------------------------+
|  Flightscry                      |
|  Your Flight Itinerary           |
|                                  |
|  +----------------------------+  |
|  | Flight Information         |  |
|  |----------------------------|  |
|  | Flight Number    Date      |  |
|  | SK 1042       15 Mar 2026  |  |
|  | Skyscanner Airlines        |  |
|  +----------------------------+  |
|                                  |
|  +----------------------------+  |
|  | Departure                  |  |
|  |----------------------------|  |
|  | Airport          Time      |  |
|  | LHR              08:45     |  |
|  | London Heathrow  T5, B22   |  |
|  +----------------------------+  |
|                                  |
|  +----------------------------+  |
|  | Arrival                    |  |
|  |----------------------------|  |
|  | Airport          Time      |  |
|  | JFK              11:30     |  |
|  | New York JFK     T1, A14   |  |
|  +----------------------------+  |
+----------------------------------+
```

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **Kotlin** | 1.9.10 | Programming language |
| **Android SDK** | API 33+ (Tiramisu) | Target platform |
| **Backpack Android** | 43.0.0 | Skyscanner UI component library |
| **AndroidX** | Latest | Jetpack support libraries |
| **Material Components** | 1.10.0 | Material Design components |
| **Gradle** | 8.4 | Build system |
| **Android Gradle Plugin** | 8.1.2 | Android build tooling |

## Project Structure

```
flightscry/
├── app/
│   ├── build.gradle                            # Module build config + Backpack dependency
│   ├── proguard-rules.pro                      # ProGuard configuration
│   └── src/main/
│       ├── AndroidManifest.xml                 # App manifest
│       ├── java/com/skyscanner/flightscry/
│       │   └── MainActivity.kt                 # Main activity
│       └── res/
│           ├── layout/
│           │   └── activity_main.xml           # UI layout with Backpack components
│           ├── values/
│           │   ├── colors.xml                  # Color palette
│           │   ├── strings.xml                 # String resources
│           │   └── themes.xml                  # App theme (light)
│           └── values-night/
│               └── themes.xml                  # App theme (dark)
├── build.gradle                                # Root build config
├── settings.gradle                             # Project settings
├── gradle.properties                           # Gradle properties
└── gradle/wrapper/
    └── gradle-wrapper.properties               # Gradle wrapper config
```

## Prerequisites

- **Android Studio** (Electric Eel or newer recommended)
- **JDK 17** or higher
- **Android SDK** with API level 33 or higher

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Quratulain-bilal/flightscry.git
cd flightscry
```

### 2. Open in Android Studio

1. Open Android Studio
2. Click **File > Open** and select the `flightscry` directory
3. Wait for Gradle sync to complete (click **Sync Now** if prompted)

### 3. Run the Application

1. Select a device from the device dropdown (emulator or physical device)
2. Click the **Run** button (green arrow) in the toolbar
3. The app will build, deploy, and launch on the selected device

## UI Components

The interface is built with three main **BpkCardView** components:

### Flight Information Card
| Field | Value |
|-------|-------|
| Flight Number | SK 1042 |
| Date | 15 Mar 2026 |
| Airline | Skyscanner Airlines |

### Departure Card
| Field | Value |
|-------|-------|
| Airport Code | LHR |
| City | London Heathrow |
| Time | 08:45 |
| Terminal & Gate | Terminal 5, Gate B22 |

### Arrival Card
| Field | Value |
|-------|-------|
| Airport Code | JFK |
| City | New York JFK |
| Time | 11:30 |
| Terminal & Gate | Terminal 1, Gate A14 |

## Backpack Integration

[Backpack](https://backpack.github.io/android/) is Skyscanner's open-source design system. This project uses the following Backpack components:

- **`BpkCardView`** - Card containers with `cornerStyle="large"` for rounded corners
- **`BpkText`** - Typography components with Backpack text styles:
  - `bpkTextHero4` - App title and large airport codes
  - `bpkTextHeading2` / `bpkTextHeading3` / `bpkTextHeading4` - Section headers and flight number
  - `bpkTextBodyDefault` - Subtitle text
  - `bpkTextFootnote` / `bpkTextCaption` - Supporting details and labels

The Backpack dependency is declared in `app/build.gradle`:

```gradle
implementation 'net.skyscanner.backpack:backpack-android:43.0.0'
```
