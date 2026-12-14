# PantrySync | Smart Kitchen & Inventory IoT Prototype

PantrySync is a smart-kitchen prototype exploring how connected devices and a mobile application can help monitor pantry and refrigerator contents.

The project brings together a Flutter client, device-side telemetry, a Node.js API, and Azure cloud services.

## System overview

```mermaid
flowchart LR
    DEVICE[ESP32 / Device Telemetry] -->|MQTT| IOT[Azure IoT Hub]
    IOT --> CLOUD[Cloud Data Services]
    APP[Flutter Mobile App] --> API[Node.js API]
    API --> CLOUD
    CLOUD --> DATA[(Cosmos DB)]
    APP --> API
```

This is a conceptual view of the project components; consult the implementation and deployment configuration for the exact data flow used in a given setup.

## Project components

| Component | Responsibility | Technology |
|---|---|---|
| Mobile client | User-facing kitchen inventory experience | Flutter |
| Device prototype | Sensor/device telemetry | ESP32 |
| Messaging | Device-to-cloud message transport | MQTT / Azure IoT Hub |
| API | Application-facing backend | Node.js |
| Cloud storage | Application data persistence | Azure Cosmos DB |

## Repository layout

- `fridge_app/` — Flutter application
- `pantrysyncapi/` — Node.js API

## Getting started

### Flutter application

Install the Flutter SDK, then:

```bash
cd fridge_app
flutter pub get
flutter run
```

### Node.js API

Install Node.js, then:

```bash
cd pantrysyncapi
npm install
npm start
```

Configure the required Azure connection details and application settings locally. Do not commit credentials, connection strings, or device keys.

## Project focus

PantrySync demonstrates an end-to-end IoT application pattern: device telemetry, cloud messaging and storage, an application API, and a mobile interface.

