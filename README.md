# SwiftTranslator Playwright Automation

This repository contains automated functional test cases developed using
Playwright to test the SwiftTranslator (Singlish to Sinhala) web application.

The project is created for academic purposes to analyze system behavior,
translation accuracy, and functional limitations.

---

## Project Scope

- Automate functional test cases for Singlish to Sinhala translation
- Validate application responses for user inputs
- Identify functional limitations in sentence-level translation
- Support Software Testing and ITPM coursework

---

## Technology Stack

- Node.js
- Playwright Test Framework
- JavaScript

---

## Project Structure

Playwright/
├── tests/
│ └── example.spec.js
├── playwright.config.js
├── package.json
├── package-lock.json
└── README.md


---

## Prerequisites

- Node.js (version 16 or later)
- npm
- Internet connection

---

## Installation

1. Clone the repository
git clone https://github.com/your-username/swifttranslator-playwright-tests.git


2. Navigate to the project directory
cd swifttranslator-playwright-tests


3. Install dependencies
npm install


4. Install Playwright browsers
npx playwright install


---

## Running the Tests

Run all tests:
npx playwright test


Run tests in headed mode:
npx playwright test --headed


Generate HTML test report:
npx playwright test --reporter=html


View test report:
npx playwright show-report


---

## Test Coverage

- Positive functional test cases
- Singlish to Sinhala translation validation
- UI-based output verification

---

## Known Limitation

The SwiftTranslator application does not generate full Sinhala sentence
translations. Instead, it provides word-level or phrase-based suggestions.
This limitation is documented as part of the test analysis.

---

## Intended Use

This project is intended for:
- Academic software testing assignments
- ITPM coursework
- Learning Playwright automation

---

## Author

Lasiru Hemasiri  
BSc (Hons) in Information Technology  
Year 3 – Semester 1

---

## License

This project is for educational use only.
