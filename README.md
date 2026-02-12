# Reagan Nyauma Trivia Project

trivia time! is a dynamic, configurable quiz application built with vanilla JavaScript, HTML, and CSS. Users can generate custom quizzes based on topic, difficulty, and question type, with real-time scoring and strict time constraints.

>This project was built as a frontend engineering exercise focused on asynchronous data handling, UI state management, and precise timing logic.

## Features
- Customizable quiz options:

  - Number of questions (1–50)

  - Category selection

  - Difficulty (Easy, Medium, Hard)

  - Question type (Multiple Choice, True/False)

- Real-time countdown timer per question

- Dynamic score tracking

- Performance summary at completion

- Instant visual feedback for correct and incorrect answers

- Quiz restart and regeneration support

## Technical Highlights

- Built using pure JavaScript without frontend frameworks

- Dynamic DOM rendering and state synchronization

- Timer-driven UI state transitions and lifecycle management

- API-driven question generation

- Logical separation between UI rendering, application state, and data fetching flows

- Defensive handling of timeouts, invalid inputs, and async race conditions

## Tech Stack
- **HTML5**
- **CSS3**
- **JavaScript(ES6+)**

## Architecture Overview
```
index.html     → UI structure
style.css      → Layout & styling
script.js      → Application logic, state handling & API integration
assets/        → Images & static resources
```

## Setup & Usage

**Run locally**

```bash
git clone https://github.com/kuro-zetsu/trivia-time.git
cd trivia-time
open index.html
```

*(No build step or dependencies required.)*

## User Flow
1. Configure quiz parameters (questions, category, difficulty, type)

2. Start quiz

3. Answer timed questions

4. Receive real-time feedback

5. Review final performance summary

6. Restart quiz as needed


## Screenshots
- Quiz configuration page with some options selected

![quiz configuration page](./assets/configuration-page.png)

- Quiz loading after "START QUIZ" is clicked

![quiz loading](./assets/quiz-loading.png)

- Sample quiz question

![sample question](./assets/sample-question.png)

- Notification after selecting the correct answer

![correct answer](./assets/correct-answer-sample.png)

- Notification after selecting the wrong answer

![wrong answer](./assets/wrong-answer-sample.png)

- Notification after running out of time

![timeout](./assets/timeout-sample.png)

- Results page after attempting at least one question

![results](./assets/results-sample.png)

## Possible Improvements

- User authentication & saved score history

- Leaderboards & multiplayer mode

- Mobile-first responsive UI

- Progressive Web App (PWA) support

- Unit testing for timer and state logic

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
