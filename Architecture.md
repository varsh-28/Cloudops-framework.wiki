# System Architecture

## Overview

The CloudOps SDET Automation Framework follows a layered test automation architecture.

The architecture separates:

- Application services
- Test cases
- API interactions
- UI interactions
- Page objects
- Configuration
- Test execution
- Reporting
- CI/CD

## Architecture Flow

```text
                    ┌──────────────────────┐
                    │     GitHub Actions   │
                    │       CI Pipeline    │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │        Pytest        │
                    │   Test Execution     │
                    └──────────┬───────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
        ┌─────────────────┐         ┌─────────────────┐
        │   API Tests     │         │    UI Tests     │
        │     Pytest      │         │    Playwright   │
        └────────┬────────┘         └────────┬────────┘
                 │                           │
                 ▼                           ▼
        ┌─────────────────┐         ┌─────────────────┐
        │ FastAPI Service │         │   Web Browser   │
        └─────────────────┘         └─────────────────┘
                 │                           │
                 └─────────────┬─────────────┘
                               ▼
                    ┌──────────────────────┐
                    │     Test Reports     │
                    │ JUnit / HTML Reports │
                    └──────────────────────┘