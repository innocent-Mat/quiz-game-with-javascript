 Quiz Question Simulator

 Description

Quiz Question Simulator is a simple JavaScript application that manages a collection of quiz questions. The program randomly selects a question, randomly chooses an answer from the available options, and checks whether the selected answer is correct.

This project demonstrates the use of:

- Arrays
- Objects
- Functions
- Random number generation
- Conditional statements
- JavaScript fundamentals

 Features

- Stores multiple quiz questions in an array.
- Each question contains:
  - Category
  - Question text
  - Three answer choices
  - Correct answer
- Randomly selects a question.
- Randomly selects a computer answer.
- Validates whether the computer's answer is correct.
- Displays the result.

 Project Structure

```javascript
const questions = [...];

function getRandomQuestion(questions) { ... }

function getRandomComputerChoice(choices) { ... }

function getResults(question, computerChoice) { ... }
