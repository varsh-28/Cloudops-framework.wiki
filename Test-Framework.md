
## Pytest

Pytest is the primary test execution framework.

It provides:

- Test discovery
- Assertions
- Fixtures
- Parameterization
- Markers
- Plugins
- Reporting
- CI/CD integration

## Playwright

Playwright is used for browser automation.

It provides:

- Browser automation
- Locator handling
- Page navigation
- User interaction
- Assertions
- Cross-browser testing
- Automatic waiting

## Page Object Model

The UI automation follows the Page Object Model concept.

Instead of placing selectors and browser operations directly inside test cases, page-specific operations are encapsulated in Page Object classes.

Example:

```text
Test Case
   ↓
LoginPage
   ↓
Playwright
   ↓
Browser
   ↓
Application