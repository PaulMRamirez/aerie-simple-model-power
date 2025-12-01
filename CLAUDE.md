# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **Aerie Simple Power Model** - a configurable spacecraft power model for the [Aerie framework](https://github.com/NASA-AMMOS/aerie). The model simulates power sources (solar arrays, RTG), power loads (Power Equipment List), and energy storage (batteries) for spacecraft mission planning.

## Build Commands

```bash
# Build the mission model JAR
./gradlew :missionmodel:build --refresh-dependencies

# Run unit tests
./gradlew :missionmodel:test

# Start Aerie with Docker (for local testing)
docker compose up
```

The built JAR is output to `missionmodel/build/libs/demosystem.jar`.

## Prerequisites

- Java 21 (OpenJDK Temurin LTS recommended)
- GitHub credentials configured in `.env` file (copy from `.env.template`) with `GITHUB_USER` and `GITHUB_TOKEN` for accessing Aerie Maven packages

## Project Structure

```
missionmodel/src/main/java/
├── powersystem/           # Core power model (reusable component)
│   ├── GenericSolarArray.java    # Solar array power source
│   ├── RtgPowerProduction.java   # RTG power source (alternative)
│   ├── BatteryModel.java         # Battery/energy storage model
│   ├── PowerSource.java          # Power source interface
│   └── activities/power/         # Power-related activities
└── demosystem/            # Example mission model implementation
    ├── Mission.java              # Top-level mission class
    ├── Configuration.java        # Simulation configuration
    ├── package-info.java         # Aerie annotations & activity registration
    ├── activities/               # Mission activities (TurnOnCamera, etc.)
    └── models/pel/               # Power Equipment List model
```

## Key Architecture Notes

- **Power System Package**: Contains reusable power modeling components that mission modelers integrate into their spacecraft models
- **Demo System Package**: Example integration showing how to use the power model in a complete mission model
- **PEL (Power Equipment List)**: Generated from `pel.json` using `pel_java_generator.py` - defines spacecraft loads
- **Aerie Annotations**: Activities and configuration are registered via annotations in `package-info.java`

## Dependencies

Key Aerie framework dependencies (version controlled via `aerieVersion` property):
- `merlin-framework` - Core simulation framework
- `merlin-sdk` - SDK interfaces
- `contrib` - Common utilities and value mappers
- `merlin-driver` - Simulation driver
- `type-utils` - Type utilities

Third-party:
- `JNISpice-N0067.jar` - NAIF SPICE toolkit for trajectory/ephemeris calculations

## Testing

Tests are located in `missionmodel/src/test/java/demosystem/activities/` and use:
- JUnit 5 (Jupiter)
- `merlin-framework-junit` for simulation testing
- Google Truth for assertions
