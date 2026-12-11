# Playwright & TypeScript – Test Automation Project

## About this project

This is a small test automation project I created as a practical learning resource for my Udemy students, where I teach Cypress, TypeScript and Playwright.

The goal was to give students a simple, hands-on example of how to organise and build automated tests using Playwright and TypeScript, following some good automation practices.

## Tech Stack

- TypeScript
- Playwright
- Page Object Model (POM)
- Allure Reports
- GitHub Actions

## Project Structure

```text
proyecto-playwright-ts/
│
├── .github/
│   └── workflows/          # GitHub Actions workflows
│
├── pages/                  # Page Object Model implementations
│
├── support/                # Reusable support components
│
├── tests/                  # Automated test specifications
│
├── playwright.config.ts    # Playwright configuration
├── package.json            # Dependencies and npm scripts
├── package-lock.json       # Dependency lock file
└── README.md               # Project documentation
```

## Getting Started

Clone the repository and install dependencies:

```bash
git clone https://github.com/manny1918/proyecto-playwright-ts.git
cd proyecto-playwright-ts
npm install
npx playwright install chromium
```

## Running Tests

```bash
npm run run-test
```

To run tests and generate an Allure report:

```bash
npm run local-test
```

## Reporting

The project uses Allure to generate test execution reports, making it easier to review results and investigate failures.

## CI/CD

GitHub Actions is configured to support automated test execution as part of the CI workflow.

---

This is intentionally a small educational project rather than a representation of the larger automation frameworks I have developed professionally.
