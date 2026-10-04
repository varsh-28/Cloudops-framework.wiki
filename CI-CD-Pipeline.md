

## Overview

The automation framework is integrated with GitHub Actions to execute tests automatically.

## Pipeline Flow

```text
Developer Push
      ↓
GitHub Repository
      ↓
GitHub Actions
      ↓
Checkout Code
      ↓
Setup Python
      ↓
Install Dependencies
      ↓
Install Playwright
      ↓
Start Application
      ↓
Execute Pytest
      ↓
Generate Reports
      ↓
Publish Test Results