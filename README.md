# AI-Assisted Software Development Lab

Resources for a 2-day skill lab (18-19 December 2026) for 3rd-semester B.Tech Computer Science students.

## Layout

```
index.html                 Browser-based class survey question explorer
docs/
  session-plan.md           Two-day plan, timings, changes from the syllabus
  hallucination-types.md    Hallucination categories for the game
survey/
  questions.md              Class survey (Google Form) and level plan
csv-parser/
  Class survey.csv          Anonymous class survey responses used by the explorer
day1/
  01-copy-paste-relay/      Chatbot vs in-editor assistant opening demo
    FACILITATOR.md          Facilitation notes
    project/                Starter project
    solution/               Completed solution
```

## Requirements
Python 3.9 or newer. No extra packages for the relay project.

## Run the survey explorer

From the repository root, start a local web server:

```powershell
python -m http.server 8000
```

Then open `http://localhost:8000` in a browser. Enter a question or choose an example. The explorer reads `csv-parser/Class survey.csv` locally and supports summaries and numeric calculations for the survey fields. It does not send the data to an AI service.
