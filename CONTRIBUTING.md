# Contributing to PantrySync

Thank you for taking an interest in PantrySync.

PantrySync is a prototype that brings together a Flutter application, device telemetry, MQTT/Azure IoT Hub messaging, a Node.js API, and Azure Cosmos DB. This guide describes a cautious workflow for contributing without assuming that every component is deployed in every environment.

## Repository areas

- `fridge_app/` — Flutter mobile application
- `pantrysyncapi/` — Node.js API

Before changing a component, inspect its local README, package manifest, and configuration. Treat those files as the source of truth for commands and dependencies.

## Local development

### Flutter client

```bash
cd fridge_app
flutter pub get
flutter run
```

### Node.js API

```bash
cd pantrysyncapi
npm install
npm start
```

Use the scripts and environment variables defined by the relevant project files. Azure resources and device connectivity may require separately provisioned credentials and configuration.

## Pull request checklist

Before opening a pull request:

- [ ] Keep the change focused and explain the user or engineering problem it addresses.
- [ ] Avoid committing credentials, connection strings, device keys, certificates, or populated environment files.
- [ ] Update documentation when setup steps, configuration, or observable behaviour changes.
- [ ] Run the relevant checks available for the component you changed.
- [ ] Include the commands you ran and note any checks you could not run.
- [ ] For UI changes, include screenshots where useful; redact device identifiers and private data.

## Security and privacy

Use synthetic or otherwise approved test data. Do not place personal information, household telemetry tied to an identifiable person, or secrets in issues, pull requests, screenshots, logs, or test fixtures.

Report security-sensitive findings privately to the repository maintainer rather than opening a public issue.

## Scope

PantrySync is documented as an IoT prototype. A contribution does not imply that the system is production-ready or that any particular cloud deployment is active.
