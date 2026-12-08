# To-Do App - QA Manual Testing Portfolio

> A feature-rich task management application demonstrating **manual testing expertise** and quality assurance practices.

**🔗 Links:** [Live Demo](https://mike-flores.github.io/advanced-todo-app/) | [Test Cases](./QA_Docs/TEST_CASES.md) | [GitHub Repo](https://github.com/Mike-Flores/advanced-todo-app)

## ![Screenshot of my app](./Screenshots/Screenshot.PNG)

## 🎯 Project Overview

This project showcases my **QA Manual Testing skills** through:

- ✅ Definition of 35 acceptance criteria based on implemented application behavior
- ✅ Design and execution of 7 detailed manual test cases focused on the Import feature
- ✅ Decision table analysis for Merge and Replace import logic
- ✅ Positive, negative, and edge-case testing
- ✅ Data integrity and error handling validation
- ✅ Responsive design and user experience testing

**Built as a solution to:** [Frontend Mentor Challenge](https://www.frontendmentor.io/challenges/todo-app-Su1_KokOW)

---

## ✨ Features Tested

### 📋 Core Task Management

- Add, edit, delete tasks
- Mark tasks as complete/pending
- Filter by status (All/Active/Completed)
- Drag and drop reordering (All filter only)
- Persistent storage (localStorage)

### 🧩 Advanced Functionality

- **Import/Export System**
  - Merge or replace modes
  - Partial import with error reporting
  - Duplicate detection
  - JSON validation

- **Bulk Operations**
  - Complete all tasks
  - Clear completed tasks
  - Clear all (with rollback on failure)

- **Additional Features**
  - Dark/Light theme toggle
  - Statistics dashboard
  - 5-second undo timer for filtered tasks

### 📱 Responsive Design

- **Tested Viewports:** 320px - 1280px

**Testing Method:** Manual browser resize testing

**Browser Compatibility:**

- ✅ Firefox (primary testing environment via Live Server)
- ⚠️ Cross-browser testing pending (Chrome, Safari, Edge)

**Note:** App requires HTTP server (Live Server, etc.) for localStorage functionality during local development.

### ♿ Accessibility

**Current Implementations:**

- ✅ Keyboard Navigation: linear navigation works with Tab, Enter and Space.
- ✅ Focus indicators on interactive elements
- ✅ Semantic HTML structure
- ✅ Hover and focus states for buttons

---

## 🧪 Testing Documentation

The QA documentation for this project is available below:

### ✅ Acceptance Criteria — 35 criteria

Defines the expected behavior of the application's core features, bulk actions, import/export functionality, and UI state.<br>[View Acceptance Criteria](./QA_Docs/ACCEPTANCE_CRITERIA.md)

### ✅ Decision Table — Import Logic

Documents the combinations of new valid, duplicate, and invalid tasks in Merge mode, as well as valid and invalid tasks in Replace mode.<br>[View Decision Table](./QA_Docs/DECISION_TABLE.md)

### ✅ Test Cases — 7 detailed cases

A representative selection of manual test cases focused on the Import feature, covering positive, negative, and edge-case scenarios.<br>[View Test Cases](./QA_Docs/TEST_CASES.md)

---

## 🧪 Testing Resources

### Test Data Files Included

The folder [Files for testing import feature](./Files_for_testing_import_feature/) contains test data files used during development and testing, and the documented test cases specify which files to use.

**Usage:** Open the more options menu (︽ on desktop, ︾ on mobile), and import via the Import tasks button to test error handling, validation, and user feedback.

**Positive Test Cases:**

- ✅ `1.- Basis for the tests.json` (Merge/Replace mode) - Standard dataset
- ✅ `2.- All valid and new.json` (Merge/Replace mode) - Clean import scenario

**Edge Cases:**

- ⚠️ `3.- All valid but duplicated.json` (Merge mode) - Tests duplicate detection
- ⚠️ `4.- Mixture of new and duplicate entries.json` (Merge mode) - Tests partial import logic
- ⚠️ `Empty file.json` (Merge/Replace mode) - Tests empty file handling

**Negative Test Cases:**

- ❌ `5.- All with invalid format (missing properties or incorrect types).json` (Merge/Replace mode)
- ❌ `6.- A mixture of everything (new, duplicate, and invalid).json` (Merge mode)
- ❌ `Not valid json.json` (Merge/Replace mode) - Malformed JSON structure
- ❌ `Not json file.txt` (Merge/Replace mode) - Wrong file type. **Note:** File picker shows only .json files by default

---

## 🐛 Quality Assurance Process

### Testing Approach

1. **Manual testing** following documented test cases
2. **Exploratory testing** to identify edge cases
3. **Regression testing** after bug fixes
4. **Responsive design validation**

### Key Findings & Resolutions

- Implemented a rollback mechanism for critical operations when storage clearing fails.
- Added duplicate detection to the Merge import flow.
- Disabled drag-and-drop on filtered views to prevent data inconsistency.
- Added a 5-second undo timer before hiding tasks that are unmarked as completed while the 'Completed' filter is active.

These behaviors are documented in the Acceptance Criteria.

## 🛠️ Tech Stack

- **Languages:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **APIs:** localStorage, HTML5 Drag and Drop API
- **Architecture:** Modular design with separation of concerns
- **No frameworks or libraries**

---

## 👀 Known Limitations:

- Focus management: focus returns to the top of the page when opening the Statistics modal.
- Screen reader announcements not fully tested
- localStorage dependency: App requires localStorage to be enabled.
  If disabled, tasks, theme and current filter cannot be saved.

---

### 🚀 Planned Improvements (Roadmap)

- UI Optimization: Implement a maximum height and custom scrollbar for the Import Error Report to maintain layout integrity when processing large datasets with multiple errors.
- localStorage dependency: Implement fallback or clear error message for
  users with localStorage disabled.
- Search & Filter Synchronization: Implementation of a real-time search bar that respects active filters (All/Active/Completed) for enhanced task discoverability.
- Human-Friendly Export Options: Adding support for .csv (Excel) and .pdf formats to allow users to manage their data outside the application environment.
- Extended Browser Testing: Perform full cross-browser validation (Safari, Chrome, Edge) to ensure 100% compatibility.

---

## 📬 Contact

**Mike Flores** - Aspiring QA Manual Tester

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mike-flores-qa)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mike-Flores)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mikeflores.code@proton.me)

---

## 📄 License

This project is a portfolio piece. Original challenge by [Frontend Mentor](https://www.frontendmentor.io).