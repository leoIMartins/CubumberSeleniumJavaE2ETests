# Cucumber and Selenium Java E2E Tests

Examples of browser end-to-end tests written in Java with Selenium WebDriver, Cucumber, and JUnit.

## Scenarios

The Gherkin features cover restaurant browsing, menus, the shopping cart, and order completion.

## Requirements

- Java 8 or later
- Maven
- A compatible browser and WebDriver

## Run

From the repository root:

```bash
mvn test
```

The Maven dependencies and test runner are configured in `pom.xml`. The scenarios may also require the application under test to be available locally.
