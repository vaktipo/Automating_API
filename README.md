# API Test Automation with Postman

## 📖 Project Overview

This project demonstrates automation of a complete REST API workflow using Postman Collections and Collection Runner.

The goal was to simulate a real-world API testing scenario.

---

## 🛠 Tools Used

- Postman
- Collection Runner
- JavaScript (Postman test scripts)
- Environment Variables

---

## ✅ Project Features

- Collection with 4 API requests
- Dynamic environment variables (base_url, IDs, tokens)
- Request chaining using response data
- Automated response validation:
  - Status code verification
  - Response body validation
  - JSON structure checks
- Negative testing scenarios
- Automated execution via Collection Runner

---

## 🔄 API Workflow Example

1. Login (POST)
2. Create User (POST)
3. Update User (PUT)
4. Delete User (DELETE)

Data from the POST responses is dynamically stored and reused in subsequent requests.

---

## 🚀 How To Run The Project

1. Import `collection.json` into Postman.
2. Import `environment.json`.
3. Select the environment.
4. Run the collection using Collection Runner.

---

## 📊 Test Coverage

- Positive test scenarios
- Negative test scenarios
- Data validation

---

## 🔧 Future Improvements

- CI/CD integration using Newman
- Data-driven testing using CSV/JSON files
- Schema validation improvements

---

## 📌 Author

Maksym Shevchenko  
QA Engineer | Computer Science Graduate
