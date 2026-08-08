# Online Voting System

## 1. Project Overview

The **Online Voting System** is a web-based college project developed using **HTML, CSS, and JavaScript**.

The purpose of this project is to demonstrate the basic process of electronic voting. A voter enters a voter ID, selects a candidate, and casts a vote. The system records the vote and displays the current voting results.

This project is intended for **educational and demonstration purposes only** and is not designed for use in real public elections.

---

## 2. Objectives

* Develop a simple online voting interface.
* Allow voters to enter a voter ID.
* Allow voters to select a candidate.
* Record votes using JavaScript.
* Prevent the same voter ID from voting twice during the current demo session.
* Display voting results.
* Provide a simple and responsive user interface.

---

## 3. Technologies Used

| Technology  | Purpose                              |
| ----------- | ------------------------------------ |
| HTML5       | Web page structure                   |
| CSS3        | User interface and responsive design |
| JavaScript  | Voting logic and validation          |
| Web Browser | Running the application              |

---

## 4. Features

### Voter Verification

The voter enters a unique voter ID before accessing the voting section.

### Candidate Selection

The voter can select one of three candidates.

### Vote Casting

The selected candidate receives one vote after the voter clicks **Cast Vote**.

### Duplicate Vote Prevention

The system prevents the same voter ID from voting again during the current browser session.

### Result Display

The number of votes received by each candidate and the total number of votes are displayed.

### Reset Function

The administrator/demo user can reset the voting data for testing purposes.

### Responsive Interface

The interface can be used on desktop and mobile-sized screens.

---

## 5. System Architecture

```text
              VOTER
                |
                v
       +----------------+
       |  Voter ID Form |
       +-------+--------+
               |
               v
       +----------------+
       |   Validation   |
       +-------+--------+
               |
               v
       +----------------+
       | Select Candidate|
       +-------+--------+
               |
               v
       +----------------+
       |   Cast Vote    |
       +-------+--------+
               |
               v
       +----------------+
       | JavaScript Data|
       +-------+--------+
               |
               v
       +----------------+
       | Voting Results |
       +----------------+
```

---

## 6. Project Structure

```text
Online-Voting-System/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
├── testbench/
│   └── test-cases.md
│
├── simulation/
│   └── simulation.md
│
└── docs/
    ├── project-report.md
    ├── system-design.md
    └── user-manual.md
```

---

## 7. How to Run

### Method 1: Direct Browser

1. Download or clone the project.
2. Open the project folder.
3. Double-click `index.html`.
4. The application will open in the browser.

### Method 2: VS Code

1. Open the project folder in Visual Studio Code.
2. Open `index.html`.
3. Use the Live Server extension if installed.
4. Open the displayed local address in a browser.

---

## 8. Working Procedure

### Step 1

Enter a voter ID.

Example:

```text
VOTER001
```

### Step 2

Click **Continue**.

### Step 3

Select one candidate.

### Step 4

Click **Cast Vote**.

### Step 5

The system records the vote and updates the results.

### Step 6

If the same voter ID is entered again, the system displays a duplicate-voting message.

---

## 9. Sample Test

Suppose the following votes are cast:

```text
VOTER001 -> Candidate A
VOTER002 -> Candidate B
VOTER003 -> Candidate A
VOTER004 -> Candidate C
```

The result should be:

```text
Candidate A: 2
Candidate B: 1
Candidate C: 1

Total Votes: 4
```

---

## 10. Advantages

* Simple user interface.
* Easy to understand.
* Easy to run.
* No external database required for the demo.
* Demonstrates basic voting logic.
* Responsive design.
* Suitable for academic demonstration.

---

## 11. Limitations

This project is a frontend educational prototype.

It does not provide:

* Secure user authentication.
* Server-side vote storage.
* Database persistence.
* Cryptographic vote protection.
* Real election-grade anonymity.
* Distributed audit infrastructure.
* Protection against browser manipulation.
* Production-grade security.

Therefore, it must not be used for real-world elections.

---

## 12. Future Enhancements

Future versions could include:

* Secure backend server.
* Database integration.
* Administrator dashboard.
* Secure authentication.
* Election scheduling.
* Candidate management.
* Voter management.
* Audit logs.
* Secure server-side validation.
* Accessibility improvements.
* Secure deployment architecture.

---

## 13. Conclusion

The Online Voting System demonstrates the basic workflow of electronic voting using HTML, CSS, and JavaScript.

The project provides voter identification, candidate selection, vote casting, duplicate-vote prevention, and result calculation in a simple browser-based application.

It is suitable as a **college-level web development project and demonstration**.

---

## 14. Author

**Student Name:** ____________________

**Department:** ______________________

**College:** _________________________

**Academic Year:** 2026–2027

---

## 15. License

This project is intended for educational purposes.
