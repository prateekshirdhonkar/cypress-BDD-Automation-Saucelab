# cypress-BDD-Automation-Saucelab
# Cypress.io v10 with Cucumber BDD, GitHub Actions, Azure DevOps Pipelines, and reporting — Windows environment

---

> ### Developed from scratch to perform automated front-end testing, using Cucumber for BDD and Axe for accessibility testing, with integrations to GitHub Actions and Azure DevOps Pipelines.

---

---

---

This project is a test automation framework for www.saucedemo.com — a sample site created by SauceLabs to allow users to practice browser automation.

---

## Installation

> Use the package manager npm [nodejs](https://nodejs.org/en/) to install the framework and dependencies

```
npm i
```

## How to use it

```
npm run test        // Run tests with Cypress UI
npm run testcli     // Run tests with Cypress in headless mode with Chrome
```

## Reporter

### Reporter on local machine

> After run _npm run test or npm run testcli_ go to /reports folder and open index.html file

> After run the reporter command go to /reports folder and open index.html file

### Reporter on Github actions or Azure DevOps Pipeline

> After run finish go to artifacts and download the reports file, unzip the file and open index.html file

## Patter Design implemented (Cypress.io + Cucumber) (Pages Model)

### Methods/functions and Selectors

> Methods and selectors are stored in the support/ folder and can be accessed by any file. Each page has its own file containing its selectors and corresponding commands/methods.

> The commands.js file is a central location for defining general commands and selectors used throughout the project, such as base commands and common methods.

### Logic cucumber implementation

> The logic is implemented in cypress/e2e/cucumberStepsDef/*.js, where the commands and methods are invoked for each feature file.

### Test files (Feature files)

> The feature file are in cypress/e2e/.feature cypress contains the Gherkin steps tests.

### License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This project is licensed under the terms of the [MIT license](/LICENSE).

