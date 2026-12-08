## Decision Table – Import (Partial Import Logic)

This Decision Table expands the Import Acceptance Criteria
(AC-21) into the observable combinations of new valid, duplicate, and invalid tasks.

> **Note on format:** This decision table uses a row-per-rule layout to make the combinations and expected behaviors easier to read. Each row represents one rule and its corresponding outcome. The table was intentionally organized this way for clarity.

### Merge Mode

| Rules | New valid tasks | Duplicates | Invalid tasks | Expected Behavior                                               | Message shown by the system                                                               |
| ----- | --------------- | ---------- | ------------- | --------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `R1`  | `Yes`           | `No`       | `No`          | `Import all new valid tasks`                                    | `✔ Merge complete: X new task(s), 0 skipped (already exist), 0 invalid format.`           |
| R2    | Yes             | Yes        | No            | Import only new valid tasks. Skip duplicates                    | ✔ Merge complete: X new task(s), Y skipped (already exist), 0 invalid format.             |
| `R3`  | `Yes`           | `No`       | `Yes`         | `Import new valid tasks. Log invalid ones.`                     | `✔ Merge complete: X new task(s), 0 skipped (already exist), Z invalid format.`           |
| R4    | Yes             | Yes        | Yes           | Import only new valid tasks. Skip duplicates. Log invalid ones. | ✔ Merge complete: X new task(s), Y skipped (already exist), Z invalid format.             |
| `R5`  | `No`            | `Yes`      | `No`          | `Nothing imported.`                                             | `✗ No tasks imported, all of them already exist.`                                         |
| R6    | No              | Yes        | Yes           | Nothing imported. Report invalid + duplicates.                  | ✗ No tasks imported, X task(s) has/have an invalid format, and X task(s) already existed. |
| `R7`  | `No`            | `No`       | `Yes`         | `Nothing imported. Report only invalid tasks.`                  | `✗ No tasks imported, X task(s) has/have an invalid format.`                              |
| R8    | No              | No         | No            | Nothing imported (empty file).                                  | ✗ Invalid JSON file format.                                                               |

**Additional behavior (when Invalid tasks = Yes):**  
A secondary toast appears after three seconds:  
`! Open the menu with ︽ / ︾ and click the pulsing badge for the error log.`

### Replace Mode

| Rule | Valid tasks | Invalid tasks | Expected Behavior                                                  | Message shown by the system                                            |
| ---- | ----------- | ------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `R1` | `Yes (≥1)`  | `No`          | `Replace entire list with the valid tasks`                         | `✔ X Task(s) imported successfully \| 0 Task(s) had an invalid format` |
| R2   | Yes (≥1)    | Yes           | Replace entire list with the valid tasks only. Log invalid ones    | ✔ X Task(s) imported successfully \| Y Task(s) had an invalid format.  |
| `R3` | `No`        | `Yes`         | `The list remains unchanged. Log invalid ones`                     | `✗ No tasks imported, X task(s) has/have an invalid format`            |
| R4   | No          | No            | Nothing imported (empty file), the current list remains unchanged. | ✗ Invalid JSON file format empty.                                      |
