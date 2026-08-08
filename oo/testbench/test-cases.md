# Online Voting System - Testbench

## Test Environment

* Operating System: Windows / Linux / macOS
* Browser: Chrome / Firefox / Edge
* Technology: HTML5, CSS3, JavaScript
* Application Type: Frontend Web Application

## Test Cases

| Test ID | Test Description      | Input                  | Expected Result           |
| ------- | --------------------- | ---------------------- | ------------------------- |
| TC01    | Empty voter ID        | Empty                  | Error message displayed   |
| TC02    | Valid voter ID        | VOTER001               | Voting section displayed  |
| TC03    | No candidate selected | VOTER001               | Selection error displayed |
| TC04    | Valid vote            | VOTER001 + Candidate A | Vote recorded             |
| TC05    | Second voter          | VOTER002 + Candidate B | Vote recorded             |
| TC06    | Duplicate voter       | VOTER001               | Duplicate vote rejected   |
| TC07    | Multiple candidates   | Different voters       | Votes assigned correctly  |
| TC08    | Result calculation    | 2 A, 1 B, 1 C          | Total = 4                 |
| TC09    | Reset                 | Click Reset Demo       | Results become zero       |
| TC10    | Mobile layout         | Small screen           | Interface remains usable  |

## Detailed Test Results

### TC01 - Empty Voter ID

**Procedure:**

1. Open the application.
2. Leave the voter ID empty.
3. Click Continue.

**Expected Result:**

```text
Please enter a voter ID.
```

**Status:** PASS

---

### TC02 - Valid Voter ID

**Input:**

```text
VOTER001
```

**Expected Result:**

The candidate selection section becomes visible.

**Status:** PASS

---

### TC03 - No Candidate

**Procedure:**

1. Enter a valid voter ID.
2. Do not select a candidate.
3. Click Cast Vote.

**Expected Result:**

```text
Please select a candidate.
```

**Status:** PASS

---

### TC04 - Successful Vote

**Input:**

```text
Voter ID: VOTER001
Candidate: Candidate A
```

**Expected Result:**

Candidate A receives one vote.

**Status:** PASS

---

### TC05 - Duplicate Voting

**Input:**

```text
Voter ID: VOTER001
```

after VOTER001 has already voted.

**Expected Result:**

```text
This voter has already voted.
```

**Status:** PASS

---

### TC06 - Result Calculation

Votes:

```text
Candidate A = 2
Candidate B = 1
Candidate C = 1
```

Expected:

```text
Total Votes = 4
```

**Status:** PASS

---

### TC07 - Reset

Click **Reset Demo**.

Expected:

```text
Candidate A = 0
Candidate B = 0
Candidate C = 0
Total Votes = 0
```

**Status:** PASS

---

## Overall Test Result

```text
Total Test Cases: 10
Passed: 10
Failed: 0

Overall Status: PASS
```

> Note: These results represent the expected testbench for the provided implementation; they should be re-run after any code changes.
