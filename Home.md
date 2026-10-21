# Parsons Puzzles SUTD

Parsons Puzzles is a web app for practising mathematical proofs in SUTD 50.004 Algorithms. Students rebuild a proof by putting shuffled steps in the right order. Educators write and publish their own puzzles. Astra, the generation service, can create new puzzles with OpenAI and checks each proof with Lean 4 before a student sees it. Educators review new AI-generated puzzles before other students get them.

![Practice mode](images/student-practice.png)

**[Try the demo](https://timseah.github.io/ParsonsPuzzleSUTD/)**: the whole app running in your browser, with sample AI puzzles and no sign-in (see [Deployment](Deployment#demo-site)).

## Using the app

- [Student guide](Student-Guide): solving puzzles, practice and challenge modes, settings
- [Educator guide](Educator-Guide): signing in, creating and publishing puzzles, and reviewing AI-generated ones
- [Sample puzzles](Sample-Puzzles): ready-made puzzles to try the educator tools

## Running it

- [Getting started](Getting-Started): install and run the full stack locally
- [Configuration](Configuration): environment variables for each service
- [Database](Database): MongoDB setup, importing the bundled puzzles, exporting feedback
- [Deployment](Deployment): Docker Compose and production notes
- [Troubleshooting](Troubleshooting)

## How it works

- [Architecture](Architecture): the three services and how the code is organised
- [Generation and verification](Generation-and-Verification): how Astra creates puzzles and what Lean checks
- [API reference](API-Reference)
- [Puzzle format](Puzzle-Format): the bundled JSON files and interactive placeholders
- [Development](Development): scripts, tests and CI
