# AuTrader-Pro-quiz

Here is a `README.md` for your AuTrader Pro Fundamentals Quiz project, based on the HTML, CSS and JavaScript you provided.

# AuTrader Pro Fundamentals Quiz

**Project:** AuTrader Pro Fundamentals Quiz
**Version:** 1.0
**Created by:** Lona Matshingana
**Location:** Republic of South Africa
**Year:** 2026

## 1. Project Overview

AuTrader Pro Fundamentals Quiz is an interactive, browser-based programming quiz designed to test users' understanding of the AuTrader Pro trading dashboard's underlying HTML, CSS and JavaScript functionality.

The quiz contains 100 multiple-choice questions divided into two sections:

- **Section 1 – Fundamentals (20 questions):** Tests understanding of the dashboard's functionality, authentication, payment processing, chart engine and algorithmic trading logic.
- **Section 2 – Code Completion (80 questions):** Tests practical JavaScript, HTML and CSS knowledge by requiring users to identify missing code.

The application uses a terminal-inspired interface with a dark colour scheme, interactive answer selection, progress tracking and automated scoring.

## 2. Technologies Used

The project is developed using:

- **HTML5:** Provides the structure of the quiz application.
- **CSS3:** Handles the styling, layout, animations and responsive design.
- **JavaScript:** Controls quiz functionality, question navigation, answer validation and scoring.
- **Bootstrap 5.3.3:** Provides additional responsive layout utilities.
- **IBM Plex Sans:** Used for general interface typography.
- **IBM Plex Mono:** Used for code snippets and terminal-style elements.
- **Browser local functionality:** Runs the quiz directly in the browser without requiring a backend server.

## 3. Main Features

### 3.1 Start Screen
- Displays the AuTrader Pro Fundamentals Quiz introduction.
- Presents sample code from the authentication system.
- Displays the PayFast deposit process.
- Shows the algorithmic trading engine code.
- Provides a button to start the quiz.

### 3.2 Interactive Quiz
- Contains 100 multiple-choice questions.
- Supports four answer options per question.
- Displays questions individually.
- Highlights selected answers.
- Shows correct and incorrect answers.
- Locks an answer after the first selection.
- Allows users to navigate backwards and forwards.
- Displays the current question number and progress bar.

### 3.3 Code Completion
Tests knowledge of important programming concepts, including:

- JavaScript variables and constants.
- Functions and return statements.
- LocalStorage operations.
- DOM manipulation.
- Event listeners.
- Conditional statements.
- Array methods.
- CSS properties and media queries.
- HTML form elements.
- Payment processing logic.
- Algorithmic trading functions.

### 3.4 Server Log Simulation

The application includes a simulated server log that displays quiz activity.

It uses terminal-style HTTP status indicators:

- `200 OK` – Correct answer.
- `400 Bad Request` – Incorrect answer.
- `GET` – General fundamentals question.
- `PATCH` – Code-completion question.

These are simulated quiz responses and do not represent actual HTTP requests to a server.

### 3.5 Automatic Results and Scoring

After completing all questions, the application automatically calculates the user's score.

The results screen displays:

| Score | Status | Description |
|---|---|---|
| 100% | 200 OK | Full marks |
| 70–99% | 206 Partial Content | Good performance |
| 40–69% | 400 Bad Request | Needs improvement |
| Below 40% | 500 Internal Error | More practice required |

The application also displays a question-by-question performance breakdown.

### 3.6 Restart Functionality

Users can restart the quiz after viewing their results.

Restarting resets:
- Current question.
- Previous answers.
- Quiz score.
- Simulated server logs.

## 4. Installation and Setup

No backend installation or database configuration is required.

### Requirements

- A modern web browser.
- Internet connection for externally hosted fonts and Bootstrap CDN resources.
- A text editor such as Visual Studio Code (optional).

### Running the Application

1. Download or clone the project.
2. Locate the `quiz.html` file.
3. Open the file in Visual Studio Code or another code editor.
4. Open the file in a web browser.

Alternatively, use the Visual Studio Code Live Server extension:

1. Open the project folder.
2. Right-click `quiz.html`.
3. Select **Open with Live Server**.
4. The quiz will open in your browser.

## 5. Project Structure

```text
AuTrader-Pro-Quiz/
│
├── quiz.html
│   ├── HTML structure
│   ├── CSS styling
│   ├── JavaScript functionality
│   ├── Question bank
│   ├── Answer validation
│   ├── Progress tracking
│   └── Results and scoring
│
└── README.md
    └── Project documentation
```

## 6. How to Use the Quiz

1. Open the application in your browser.
2. Read the introduction and review the displayed code samples.
3. Click the `node quiz-server.js` button to begin.
4. Read each question carefully.
5. Select one answer from options A, B, C or D.
6. Review the colour-coded answer feedback.
7. Use the navigation buttons to move through the questions.
8. Complete all 100 questions.
9. Click Submit to calculate your final score.
10. Review your performance breakdown.
11. Restart the quiz if you want to attempt it again.

## 7. Design and User Interface

The application uses a modern terminal-inspired visual design.

**Colour palette:**

- Background: `#1b2430`
- Main panel: `#232e3d`
- Secondary panel: `#1f2937`
- Amber: `#e8975c`
- Teal: `#5fb8b3`
- Main text: `#eef2f0`
- Muted text: `#9aa8b5`

The interface is designed to provide a developer-console experience while remaining accessible and responsive on different screen sizes.

## 8. Important Technical and Security Notes

- The quiz runs entirely in the browser.
- Quiz answers and results are maintained in JavaScript memory.
- The simulated server log does not connect to an actual server.
- The payment and trading code displayed in the quiz is educational material, not a functioning payment or trading integration.
- The underlying AuTrader Pro dashboard's authentication example uses browser LocalStorage and should not be treated as secure production authentication.
- Real payment processing must be verified server-side using trusted PayFast integration mechanisms. Merchant credentials must never be exposed in public frontend code.
- Simulated trading results should not be interpreted as actual investment performance.

## 9. Future Improvements

Possible future enhancements include:

- User registration and secure authentication.
- Database integration for storing quiz results.
- Randomised question order.
- A countdown timer.
- Different difficulty levels.
- A leaderboard.
- Downloadable quiz results.
- Explanations after each question.
- An administrator dashboard for managing questions.

## 10. Author

**Created by:** Lona Matshingana
**Country:** Republic of South Africa
**Year:** 2026

**Project:** AuTrader Pro Fundamentals Quiz

---

© 2026 Lona Matshingana. All rights reserved.

Important: Before publishing, correct the malformed Bootstrap and Google Fonts CDN `<link>` tags in your HTML so the external stylesheets load properly. Also verify that the question bank contains exactly 100 questions before advertising that total.
