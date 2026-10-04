Welcome t# CloudOps SDET Automation Framework

## Overview

The CloudOps SDET Automation Framework is an end-to-end test automation framework designed to validate a cloud-oriented application through automated API and UI testing.

The framework combines Python, Pytest, Playwright, FastAPI, and CI/CD automation to provide reliable, repeatable, and maintainable software validation.

## Key Objectives

- Automate API and UI test scenarios
- Validate application functionality and service behavior
- Provide reusable test components
- Separate test logic from application interaction
- Generate automated test reports
- Support local and CI/CD execution
- Detect regressions early in the development lifecycle
- Provide a scalable foundation for additional test coverage

## Technology Stack

| Area | Technology |
|---|---|
| Programming Language | Python |
| Application | FastAPI |
| API Testing | Pytest |
| UI Automation | Playwright |
| Test Architecture | Page Object Model |
| Configuration | Environment Variables / python-dotenv |
| Web Server | Uvicorn |
| CI/CD | GitHub Actions |
| Version Control | Git / GitHub |
| Reporting | JUnit XML / HTML Reports |

## High-Level Workflow

Application
→ API / UI
→ Automation Tests
→ Pytest
→ Test Reports
→ CI/CD Pipeline

## Main Components

### Application Layer

The FastAPI application provides the services and endpoints that are validated by the automation framework.

### API Automation Layer

Pytest-based tests validate REST API behavior, status codes, responses, authentication, and service operations.

### UI Automation Layer

Playwright automates browser interactions and validates application behavior from the user's perspective.

### Page Object Layer

Page Object classes encapsulate UI locators and interactions, keeping test cases readable and maintainable.

### Configuration Layer

Environment-specific values such as application URLs and credentials are managed separately from test logic.

### CI/CD Layer

GitHub Actions executes the automated test suite in a repeatable environment and produces test reports.

## Test Execution

The framework supports local execution as well as CI/CD execution.

Typical workflow:

1. Start the application
2. Verify application availability
3. Execute Pytest
4. Launch Playwright tests where required
5. Collect test results
6. Generate reports
7. Publish results through CI/CD

## Current Test Status

The framework has been validated with a complete automated test suite and has achieved successful execution with **26 passing tests**.

## Documentation

Use the Wiki navigation to explore:

- [Architecture](Architecture)
- [Project Structure](Project-Structure)
- [Setup and Installation](Setup-and-Installation)
- [Execution Guide](Execution-Guide)
- [Test Framework](Test-Framework)
- [API Testing](API-Testing)
- [UI Testing](UI-Testing)
- [CI/CD Pipeline](CI-CD-Pipeline)
- [Configuration](Configuration)
- [Test Reports](Test-Reports)
- [Troubleshooting](Troubleshooting)
- [Interview Guide](Interview-Guide)
- [Future Enhancements](Future-Enhancements) of the Cloudops-framework wiki!
