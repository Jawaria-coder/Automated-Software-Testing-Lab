# SauceDemo: Cypress End-to-End Testing

## Project Overview

This project demonstrates automated end-to-end testing using Cypress on the SauceDemo website.

Website: https://www.saucedemo.com/

## Technologies Used

- Cypress 16.5.1
- JavaScript
- Node.js
- npm
- Google Chrome

## Installation

Install Node.js and npm, then execute the following command inside the project directory:

    npm install

## Running the Tests

To open the Cypress application:

    npx cypress open

Select E2E Testing and Google Chrome, then select the required test file.

To run all tests through the terminal:

    npx cypress run --browser chrome

## Task 1: Functional UI Testing

File: cypress/e2e/task1.cy.js

- Login with valid credentials
- Login with an incorrect password
- Login with empty fields
- Menu navigation
- Navigation between products and cart pages
- Checkout form submission

## Task 2: Assertions, Aliases and Custom Commands

File: cypress/e2e/task2.cy.js

- Visibility assertion
- Text assertion
- Attribute assertion
- Negative assertion
- Element aliases
- Custom login command
- beforeEach hook

The reusable login command is defined in cypress/support/commands.js.

## Bonus Tasks

File: cypress/e2e/bonus.cy.js

- Product image and button visibility
- Product sorting using a dropdown
- Logout functionality
- Text verification using cy.contains()
- Automatic screenshot using cy.screenshot()

## Test Results

| Test Suite | Tests | Passed |
|---|---:|---:|
| Task 1 | 6 | 6 |
| Task 2 | 6 | 6 |
| Bonus | 4 | 4 |
| Total | 16 | 16 |

## Difficulty Faced

One difficulty encountered was that Cypress displayed a "No tests found" message. This occurred because the custom commands import was placed in the wrong test file. The issue was resolved by removing the misplaced import and keeping it in the support file. The custom login command was then loaded correctly. This helped demonstrate the importance of proper file organization and configuration in Cypress.

## Conclusion

The project demonstrates functional UI testing, assertions, aliases, reusable custom commands and hooks using Cypress. Additional bonus tests verify product visibility, sorting and logout functionality.