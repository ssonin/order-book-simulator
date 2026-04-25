# order-book-simulator

Multi-module Gradle scaffold for a Chronicle Map-based real-time order book simulator.

## Modules

- `order-book-shared` for shared contracts and configuration
- `market-ingester` for the market data producer process
- `logic-engine` for derived signal calculation
- `visualiser-ui` for the Quarkus-based browser UI

## Status

This repository is intentionally scaffold-only at this stage. The module boundaries, Java 25 toolchain, and Quarkus application shells are in place, but the shared-memory implementation has not been added yet.

## Build

```shell
./gradlew build
```
