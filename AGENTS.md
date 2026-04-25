# AGENTS.md

## Project State

This repository is currently at the scaffold stage.

- Gradle has been restructured into a multi-module build
- Java 25 is the baseline
- Quarkus application modules exist only as minimal shells
- no Chronicle Map integration has been implemented yet
- no order book domain model or market data contract exists yet
- no HTTP endpoints, UI templates, or business logic have been added yet
- Docker packaging has not been implemented yet beyond a placeholder `docker/` directory

## Current Modules

- `order-book-shared`
  - intended home for shared contracts, configuration, and Chronicle Map setup
  - currently only a minimal `java-library` module scaffold
- `market-ingester`
  - intended Process A Quarkus application
  - currently only minimal Quarkus build setup and `application.properties`
- `logic-engine`
  - intended Process B Quarkus application
  - currently only minimal Quarkus build setup and `application.properties`
- `visualiser-ui`
  - intended Process C Quarkus application
  - currently only minimal Quarkus build setup and `application.properties`

## Root Build Layout

- root project acts as a Gradle aggregator, not an application module
- shared build configuration lives in the root Gradle files
- Docker and launcher assets are expected to live at repository level under `docker/`

## Notes For Future Work

- start implementation in `order-book-shared`
- keep shared-memory contract code out of the app modules
- add Quarkus runtime code to app modules only when their stage begins
- remove `.gitkeep` placeholders as real source files are added
