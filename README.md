# Ticket Form UI Tests

Automated UI boundary tests for a ticket creation form, using **Java 17, Selenium WebDriver, TestNG and Maven**.

## Test cases

| # | Scenario | Title | Expected result |
|---|----------|-------|-----------------|
| 1 | Positive boundary | 5 characters | `Ticket created: TKT-#####` (five digits) |
| 2 | Negative boundary | 4 characters | `Title must be 5-80 characters.` and no success message |

Both use a valid email and High priority.

## Design

- **Page Object Model** with a reusable `fillForm()` method
- **Stable locators** based on `data-testid`
- **Explicit waits** only, with no `Thread.sleep` or implicit waits
- **Independent tests**: a new browser before each test, closed afterwards even on failure

## Project structure

```
src/test/java/com/qa/
├── base/BaseTest.java          # browser and session setup, cleanup
├── pages/TicketFormPage.java   # locators and form actions
└── tests/TicketFormTest.java   # the two tests
```

## Run

Needs JDK 17+, Maven and Chrome. Selenium Manager handles the driver.

```bash
export BASE_URL="https://your-app.example.com/tickets/new"   # placeholder
export SESSION_COOKIE_NAME="session"                         # if login is cookie based
export SESSION_COOKIE_VALUE="<test-session-value>"
export HEADLESS=true                                         # optional
mvn test
```

## Assumptions

- An authenticated test session is available and a clean form loads for each test.
- No live application is supplied, so the URL is a placeholder and the tests have not been run against a real app.
