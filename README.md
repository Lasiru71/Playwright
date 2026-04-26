# Pixelssuite Chat Translator Playwright Testing

## Project Overview

This project focuses on testing the **Pixelssuite Chat Sinhala Translator** to evaluate how accurately it converts **chat-style Singlish into Sinhala**.

The testing is based on **manually identified failure scenarios** recorded in the Excel test case sheet.

🔗 Website Tested: https://www.pixelssuite.com/chat-translator

---

## Objective

* Identify incorrect transliterations (failures)
* Validate system behavior using real-world Singlish inputs
* Automate test execution using Playwright

---

## 🧪 Test Case Details

* Total Test Cases: 35
* Test Case Type: Mix of Positive and Negative
* Input Length Categories:

  * S (Short)
  * M (Medium)
  * L (Long)

Each test case includes:

* Input (Singlish text)
* Expected Output (Correct Sinhala)
* Actual Output (System result)
* Status (Pass/Fail)
* Covered Input Type
* Evidence / Rationale

---

## Singlish Input Types Covered

Test cases are designed based on Appendix 1 categories such as:

* Question forms
* Command forms
* Greetings
* Requests
* Responses
* Repeated words
* Punctuation usage
* Romanization variants
* English word insertions
* Emojis
* Numbers, currency, dates

---

## 🛠️ Technologies Used

* Node.js
* Playwright

---

## Project Structure

```
Playwright/
│── tests/
│    └── translator.spec.js
│
│── package.json
│── playwright.config.js
│── README.md
```

---

## Installation

```bash
npm install
```

---

## Running Tests

```bash
npx playwright install
npx playwright test --headed
```

---

## Excel Test Case File

The Excel file contains all test scenarios and follows the assignment format:

* TC ID
* Input Length Type
* Input
* Expected Output
* Actual Output
* Status
* Singlish Input Type Covered
* Evidence / Rationale

---

## Results

* Test results are observed through Playwright execution
* Pass/Fail status is updated in the Excel sheet manually after execution

---

## Notes

* Some test cases include **positive results** (correct translations)
* Some test cases include **negative scenarios** (failures)
* Inputs are based on real user typing patterns
* Minor variations in transliteration are considered during evaluation

---
