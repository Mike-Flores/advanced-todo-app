# Test Cases

**Project:** Advanced Todo App

## Overview

This document contains a selection of detailed Test Cases derived from the Acceptance Criteria of the Advanced Todo App.

Instead of documenting all possible cases, I have selected a representative sample that covers:

- Positive scenarios
- Negative scenarios
- Edge cases

The goal is to demonstrate proper Test Case design (preconditions, test data, steps and expected results) rather than exhaustive coverage.

### How to get the test files:

I've prepared some JSON files for you to just download and use while executing the next test cases.

1. Click [here](https://github.com/Mike-Flores/advanced-todo-app/tree/main/Files_for_testing_import_feature) to go to the test files folder.
2. Click on the file you need (example: `2.- All valid and new.json`)
3. Click the **Download** button (or open **Raw** and then right-click → Save as…)

## Test Cases

| **TC ID:**                       | TC-01                                                                                                                                                                                                                                                                                        |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title:**                       | Successful import                                                                                                                                                                                                                                                                            |
| **Description:**                 | All tasks to be imported are valid and new.                                                                                                                                                                                                                                                  |
| **Related Acceptance Criteria:** | AC-26                                                                                                                                                                                                                                                                                        |
| **Preconditions:**               | • User downloaded the file: `2.- All valid and new.json` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.<br>• The task list is empty (recommended: use Clear All if there are existing tasks).                     |
| **Test Data:**                   | • File: `2.- All valid and new.json`.                                                                                                                                                                                                                                                        |
| **Steps:**                       | 1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button<br>3. Select the file `2.- All valid and new.json`.<br>4. Click the Open button.                                                                                                       |
| **Expected Result:**             | • The tasks 'Buy bread' and 'Practice guitar' are added to the list.<br>• The message `✓ 2 Task(s) imported successfully                                                                                                                   \| 0 Task(s) had an invalid format` is displayed. |
| **Actual Result:**               | As expected.                                                                                                                                                                                                                                                                                 |

<br><br>

| **TC ID:**                       | TC-02                                                                                                                                                                                                                                                                |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title:**                       | Detecting duplicated tasks on Merge mode (Import function).                                                                                                                                                                                                          |
| **Description:**                 | All tasks to be imported are valid but duplicated.                                                                                                                                                                                                                   |
| **Related Acceptance Criteria:** | AC-23                                                                                                                                                                                                                                                                |
| **Preconditions:**               | • User downloaded the file: `3.- All valid but duplicated.json` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.<br>• The task list contains this tasks: `Buy bread` and `Practice guitar`. |
| **Test Data:**                   | • File: `3.- All valid but duplicated.json`.                                                                                                                                                                                                                         |
| **Steps:**                       | 1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button<br>3. Click the 'Merge' button on the modal that appears.<br>4. Select the file `3.- All valid but duplicated.json`.<br>5. Click the Open button.              |
| **Expected Result:**             | • The tasks are not imported.<br>• The message `✗ No tasks imported, all of them already exist` is displayed.                                                                                                                                                        |
| **Actual Result:**               | As expected.                                                                                                                                                                                                                                                         |

<br><br>

| **TC ID:**                       | TC-03                                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title:**                       | Partial import.                                                                                                                                                                                                                                                                                                                             |
| **Description:**                 | New, duplicate and invalid tasks.                                                                                                                                                                                                                                                                                                           |
| **Related Acceptance Criteria:** | AC-21                                                                                                                                                                                                                                                                                                                                       |
| **Preconditions:**               | • User downloaded the file: `6.- A mixture of everything (valid, duplicate, and invalid).json` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.<br>• The task list contains the task `Buy bread` only.                                                             |
| **Test Data:**                   | • File: `6.- A mixture of everything (valid, duplicate, and invalid).json`.                                                                                                                                                                                                                                                                 |
| **Steps:**                       | 1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button.<br>3. Click the 'Merge' button on the modal that appears.<br>4. Select the file `6.- A mixture of everything (valid, duplicate, and invalid).json`.<br>5. Click the Open button.                                                     |
| **Expected Result:**             | • Only the task `Learn Portuguese` is imported.<br>• The message `✔ Merge complete: 1 new task(s), 1 skipped (already exist), 1 invalid format.` is displayed.<br>• After 3 seconds, the message `! Open the menu with ︽ / ︾ and click the pulsing badge for the error log.` is displayed.<br>• The pulsing ⚠️1 is displayed in the menu. |
| **Actual Result:**               | As expected.                                                                                                                                                                                                                                                                                                                                |

<br><br>
|**TC ID:** |TC-04|
|--- |---|
|**Title:**|Invalid format only (Import function).|
|**Description:**|The file to be imported contains invalid tasks only.|
|**Related Acceptance Criteria:**|AC-21|
|**Preconditions:**|• User downloaded the file: `5.- All with invalid format (missing properties or incorrect types).json` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.|
|**Test Data:**|• File: `5.- All with invalid format (missing properties or incorrect types).json`.|
|**Steps:**|1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button.<br>3. Click the 'Merge'/'Replace' button on the modal that appears.<br>4. Select the file `5.- All with invalid format (missing properties or incorrect types).json`.<br>5. Click the Open button.|
|**Expected Result:**|• Task list remains unchanged.<br>• The message `✗ No tasks imported, 3 task(s) has/have an invalid format.` is displayed.<br>• After 3 seconds, the message `! Open the menu with ︽ / ︾ and click the pulsing badge for the error log.` is displayed.<br>• The pulsing ⚠️3 is displayed in the menu.|
|**Actual Result:**|As expected.|

<br><br>

| **TC ID:**                       | TC-05                                                                                                                                                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Title:**                       | Empty file (Import function).                                                                                                                                                                                                                    |
| **Description:**                 | The file to be imported is empty.                                                                                                                                                                                                                |
| **Related Acceptance Criteria:** | AC-24                                                                                                                                                                                                                                            |
| **Preconditions:**               | • User downloaded the file: `Empty file.json` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.                                                                          |
| **Test Data:**                   | • File: `Empty file.json`.                                                                                                                                                                                                                       |
| **Steps:**                       | 1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button.<br>3. Click the 'Merge'/'Replace' button on the modal that appears.<br>4. Select the file `Empty file.json`.<br>5. Click the Open button. |
| **Expected Result:**             | • Task list remains unchanged.<br>• The message `✗ Invalid JSON file format` is displayed.                                                                                                                                                       |
| **Actual Result:**               | As expected.                                                                                                                                                                                                                                     |

<br><br>

| **TC ID:**                       | TC-06                                                                                                                                                                                                                                                                                                                       |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title:**                       | Not a JSON file (Import function).                                                                                                                                                                                                                                                                                          |
| **Description:**                 | The selected file is not a JSON file.                                                                                                                                                                                                                                                                                       |
| **Related Acceptance Criteria:** | AC-19                                                                                                                                                                                                                                                                                                                       |
| **Preconditions:**               | • User downloaded the file: `Not json file.txt` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.                                                                                                                                                   |
| **Test Data:**                   | • File: `Not json file.txt`.                                                                                                                                                                                                                                                                                                |
| **Steps:**                       | 1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button.<br>3. Click the 'Merge'/'Replace' button on the modal that appears.<br>4. Select the file `Not json file.txt`. If needed, set the file picker filter to “All files” to select the .txt.<br>5. Click the Open button. |
| **Expected Result:**             | • Task list remains unchanged.<br>• The message `✗ Only .json files are allowed` is displayed.                                                                                                                                                                                                                              |
| **Actual Result:**               | As expected.                                                                                                                                                                                                                                                                                                                |

<br><br>

| **TC ID:**                       | TC-07                                                                                                                                                                                                                                                 |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title:**                       | Replace mode success (Import function).                                                                                                                                                                                                               |
| **Description:**                 | All tasks successfully imported in Replace mode.                                                                                                                                                                                                      |
| **Related Acceptance Criteria:** | AC-26                                                                                                                                                                                                                                                 |
| **Preconditions:**               | • User downloaded the file: `1.- Basis for the tests.json` (see the [**How to get the test files**](#how-to-get-the-test-files) section above).<br>• User is on the Todo app screen.<br>• Task list has at least one task.                            |
| **Test Data:**                   | • File: `1.- Basis for the tests.json`.                                                                                                                                                                                                               |
| **Steps:**                       | 1. Click the 'More options' menu (︽ on desktop, ︾ on mobile).<br>2. Click the 'Import tasks' button.<br>3. Click the 'Replace' button on the modal that appears.<br>4. Select the file `1.- Basis for the tests.json`.<br>5. Click the Open button. |
| **Expected Result:**             | • Existing tasks are replaced with 6 new tasks from the file.<br>• The message `✔ 6 Task(s) imported successfully \| 0 Task(s) had an invalid format` is displayed.                                                                                   |
| **Actual Result:**               | As expected.                                                                                                                                                                                                                                          |
