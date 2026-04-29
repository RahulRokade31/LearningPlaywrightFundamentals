# Learning Playwright Fundamentals

A comprehensive learning project for mastering Playwright, a modern end-to-end testing framework for web applications.

## 📋 Overview

This repository contains practical examples and exercises to learn Playwright fundamentals, including:
- Basic page interactions
- Test automation
- Element locating strategies
- Assertions and validations
- Test reporting

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/RahulRokade31/LearningPlaywrightFundamentals.git
cd LearningPlaywrightFundamentals
```

2. Install dependencies:
```bash
npm install
```

## 📦 Project Structure

```
├── tests/
│   ├── 01_Basics/
│   │   └── Lab209.spec.ts
│   └── 02/
├── playwright.config.ts
├── package.json
└── README.md
```

## 🧪 Available Commands

- **Run all tests:**
  ```bash
  npm test
  ```

- **Run tests with interactive UI:**
  ```bash
  npm run test:ui
  ```

- **Run tests in debug mode:**
  ```bash
  npm run test:debug
  ```

- **View test report:**
  ```bash
  npm run test:report
  ```

## 📝 Test Cases

### Lab209 - Title Verification
Tests the verification of page titles on the VWO application.
- **File:** `tests/01_Basics/Lab209.spec.ts`
- **Description:** Verifies that the VWO login page has the correct title "Login - VWO"

## 🛠 Technologies Used

- **Playwright** - End-to-end testing framework
- **TypeScript** - Type-safe JavaScript
- **Node.js** - JavaScript runtime
- **ts-node** - TypeScript execution for Node.js

## 📚 Learning Resources

- [Playwright Documentation](https://playwright.dev/)
- [Getting Started Guide](https://playwright.dev/docs/intro)
- [Test Configuration](https://playwright.dev/docs/test-configuration)

## 📄 Dependencies

- `@playwright/test` - Playwright testing framework
- `@types/node` - TypeScript types for Node.js
- `ts-node` - TypeScript execution
- `typescript` - TypeScript compiler

## 🎯 Next Steps

- Add more test cases to different folders
- Explore advanced Playwright features (fixtures, hooks, etc.)
- Implement Page Object Models for better test organization
- Add CI/CD pipeline configuration

## 📞 Author

Rahul Rokade

## 📄 License

ISC

---

Happy Testing! 🚀
