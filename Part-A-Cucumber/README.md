# Shopping Cart: Cucumber Testing

## Project Overview

This project demonstrates Behaviour Driven Development (BDD) using Cucumber, Java, Maven and JUnit 5. A shopping cart application is tested using positive, negative and data-driven test scenarios.

## Technologies Used

- Java 21
- Apache Maven 3.9.9
- Cucumber 7.20.1
- JUnit 5
- PicoContainer

## Project Features

- Adding and removing products
- Updating product quantities
- Calculating subtotal and total
- Validating maximum quantity
- Applying discount codes
- Calculating shipping charges
- Handling invalid inputs

## Task 1: Cucumber Basics

- Gherkin feature file
- Positive and negative scenarios
- Java step definitions
- Cucumber test runner
- Shopping cart implementation

## Task 2: Intermediate Cucumber

- Background
- Scenario Outline and Examples
- DataTable using asMaps()
- Custom money parameter type
- Before, After and AfterStep hooks
- Smoke, regression and negative tags
- HTML and JSON reporting
- Shared World class using PicoContainer
- Exception handling and validation

## Setup Requirements

Install Java 17 or above and Apache Maven.

Verify the installation:

    java -version
    mvn -version

## Running All Tests

Open a terminal inside Part-A-Cucumber and execute:

    mvn clean test

## Running Tests Using Tags

Smoke tests:

    mvn test -Dcucumber.filter.tags="@smoke"

Regression tests:

    mvn test -Dcucumber.filter.tags="@regression"

Negative tests:

    mvn test -Dcucumber.filter.tags="@negative"

Exclude negative tests:

    mvn test -Dcucumber.filter.tags="not @negative"

## Test Results

| Metric | Result |
|---|---|
| Total scenarios | 16 |
| Passed | 16 |
| Failed | 0 |
| Errors | 0 |
| Skipped | 0 |

## Test Reports

HTML and JSON reports are generated automatically inside the target directory.

Final reports are saved in:

- reports/cucumber-report.html
- reports/cucumber-report.json

## Screenshots

The screenshots directory contains evidence of undefined steps, tag-based execution and successful execution of all test scenarios.

## Bonus Task - Rule Keyword

The Gherkin Rule keyword is used to organize scenarios
according to different business rules, including cart
management, price calculation, shipping, validation
and discount conditions.

## Conclusion

The shopping cart functionality was successfully tested using Cucumber. All 16 scenarios passed, including positive scenarios, negative scenarios, discount calculations and shipping boundary conditions.