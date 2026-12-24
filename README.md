# Millionaire Game

A "Who Wants to Be a Millionaire?" style trivia game with accounts and a leaderboard.

![Millionaire Game question screen](docs/screenshot.png)

## How to play

- Answer 18 questions: 6 easy, 6 medium and 6 hard, fetched from [Open Trivia DB](https://opentdb.com)
- You have 30 seconds per question, and the third wrong answer ends the game
- Climb the money ladder from $100 to $3,000,000
- Use each lifeline once: 50:50, ask the audience, or phone a friend (who is right about 80% of the time)

Players can sign up with email and password. Results are saved to Firestore and shown on the profile and leaderboard pages.

## Tech stack

Next.js (Pages Router), React 18, TypeScript, SCSS Modules, Firebase Authentication, Cloud Firestore

## Run it locally

```bash
git clone https://github.com/InciAbacioglu/millionaire-game.git
cd millionaire-game
npm install
npm run dev
```

Then open http://localhost:3000. To use your own Firebase project, replace the config in `utils/firebase.ts`.
