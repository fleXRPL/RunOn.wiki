<img src="images/runon-icon.png" alt="RunOn! Logo" width="100" height="100" align="right"/>

# Welcome to RunOn!

## Project Overview

RunOn! is currently in MVP development with a backend-first approach, focusing on core functionality and test coverage.

## MVP Status

- **Current Phase:** Backend Development & iOS Frontend
- **Focus:** 
  - Backend: 100% Test Coverage
  - iOS: Native SwiftUI Implementation
- **Key Features:**
  - Event discovery using Google Search API
  - Google Calendar integration
  - Google Sign-In authentication
  - Native iOS user interface

## Project Structure - Backend

```bash
RunOn/
├── .github/
│   └── workflows/
│       └── build.yml       # CI/CD pipeline
├── backend/
│   ├── functions/          # Core functionality
│   ├── models/             # Data models
│   ├── tests/              # Test suite
│   └── scripts/            # Development tools
└── README.md
```

## Documentation

### MVP Documentation

- [MVP Overview](MVP-Overview)
- [MVP Architecture](MVP-Architecture)
- [MVP Implementation](MVP-Implementation)
- [MVP Testing Strategy](MVP-Testing-Strategy)

### Core Documentation

- [Development Guide](Development-Guide)
- [API Specifications](API-Specifications)
- [Infrastructure](Infrastructure)

### Quality Metrics

[![Build and Test](https://github.com/fleXRPL/RunOn/actions/workflows/build.yml/badge.svg)](https://github.com/fleXRPL/RunOn/actions/workflows/build.yml)
[![Android CI](https://github.com/fleXRPL/RunOn/actions/workflows/android.yml/badge.svg)](https://github.com/fleXRPL/RunOn/actions/workflows/android.yml)
[![iOS CI](https://github.com/fleXRPL/RunOn/actions/workflows/ios.yml/badge.svg)](https://github.com/fleXRPL/RunOn/actions/workflows/ios.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=fleXRPL_RunOn&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=fleXRPL_RunOn)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=fleXRPL_RunOn&metric=coverage)](https://sonarcloud.io/summary/new_code?id=fleXRPL_RunOn)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=fleXRPL_RunOn&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=fleXRPL_RunOn)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=fleXRPL_RunOn&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=fleXRPL_RunOn)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=fleXRPL_RunOn&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=fleXRPL_RunOn)

## Getting Started

1. Clone the repository

   ```bash
   git clone https://github.com/fleXRPL/RunOn.git
   cd RunOn
   ```

2. Set up development environment

   ```bash
   cd backend
   pip install -r requirements.txt
   pip install -r requirements-dev.txt
   ```

3. Run tests and checks

   ```bash
   bash scripts/format_and_lint.sh
   ```

4. Start local development server

   ```bash
   bash scripts/run_local.sh
   ```

### Android Development

```bash
git clone https://github.com/fleXRPL/RunOn.git
cd RunOn
./android/scripts/setup.sh
```

### iOS Development

```bash
# Clone the repository
git clone https://github.com/fleXRPL/RunOn.git
cd RunOn/ios/RunOn

# Open in Xcode
xed .

# Alternative: Open using Finder
open RunOn.xcodeproj

# Build Requirements
- Xcode 15.2 or later
- iOS 17.0+ deployment target
- Active Apple Developer account
- Google Cloud OAuth 2.0 credentials
```

## Project Structure - iOS

```bash
ios/
├── RunOn/                          # Main iOS application
│   ├── RunOn/
│   │   ├── App/                    # Main app entry point
│   │   ├── Features/               # Feature modules
│   │   │   ├── Authentication/     # Google Sign-In
│   │   │   ├── Events/             # Event management
│   │   │   └── Search/             # Event search
│   │   └── Core/                   # Shared components
│   │       ├── Models/             # Data models
│   │       ├── Network/            # API client
│   │       ├── Services/           # Business logic
│   │       └── Views/              # Reusable views
│   └── RunOnTests/                 # Unit & UI tests
```

Key Features:

- SwiftUI with MVVM architecture
- Native Google Sign-In
- Modular feature organization
- Comprehensive test coverage

## Project Structure - Android

```bash
android/
├── app/                            # Main application module
│   ├── src/
│   │   ├── main/kotlin/
│   │   │   └── com/flexrpl/runon/
│   │   │       ├── data/           # Data layer: repositories & models
│   │   │       ├── domain/         # Business logic & use cases
│   │   │       └── ui/             # Presentation layer using Jetpack Compose
│   │   └── test/                   # Unit & integration tests
│   └── config/                     # Project configuration
└── scripts/                        # Development & CI/CD scripts
```

Key Features:

- Clean Architecture implementation
- Jetpack Compose UI
- 100% Kotlin codebase
- Comprehensive test coverage

## Contact

**Project Lead:** garotm  
**Repository:** [fleXRPL/RunOn](https://github.com/fleXRPL/RunOn)

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/fleXRPL/RunOn/blob/main/LICENSE) file for details.
