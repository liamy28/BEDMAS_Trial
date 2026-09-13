# Speedy BEDMAS

**Speedy BEDMAS** is a browser-based arithmetic test designed to compare speed and accuracy under different spoken time-cue conditions.

Participants solve randomly generated three-number BEDMAS expressions during two 60-second rounds. The arithmetic difficulty remains similar between rounds, while the frequency of spoken time reminders changes.

## How It Works

The test consists of a short practice followed by two timed rounds:

```text
Practice
   │
   ▼
3 untimed questions
   │
   ▼
Round 1 — 60 seconds
Time announced every 10 seconds
   │
   ▼
Round 2 — 60 seconds
Time announced only during the final 10 seconds
   │
   ▼
Performance Comparison
```

### Practice Round

Participants first complete **3 practice questions** to become familiar with the interface.

Practice responses are not included in the recorded experimental data.

### Round 1 — Every 10 Seconds

Participants solve as many questions as possible in 60 seconds.

The browser announces the remaining time every 10 seconds.

### Round 2 — Final 10 Seconds

Participants complete another 60-second round with the same type of arithmetic problems.

In this round, spoken time cues occur only during the final 10 seconds, with the remaining time announced each second.

## Arithmetic Questions

Each question contains three numbers and two operators.

Questions are generated so that they contain:

* one higher-priority operator (`×` or `÷`)
* one lower-priority operator (`+` or `−`)

For example:

```text
12 + 4 × 3 = ?
```

Participants therefore need to apply BEDMAS/order-of-operations rules rather than simply calculating from left to right.

The question generator is designed to produce integer answers. Multiplication is limited to manageable values, with at most a two-digit number multiplied by a one-digit number.

## Performance Metrics

Performance is tracked separately for each round.

### Accuracy

Accuracy is calculated as:

```text
Accuracy = Correct Answers / Attempted Questions × 100%
```

### Speed

The program records the time between displaying a question and submitting an answer.

Average response time is calculated across attempted questions, allowing performance under the two time-cue conditions to be compared.

The program also records:

* Number of questions attempted
* Number answered correctly
* Number answered incorrectly
* Individual response times
* Question expressions
* Participant answers
* Correct answers

## Immediate Feedback

After each submitted answer, the participant receives immediate feedback.

Correct responses display a check mark, while incorrect responses display the correct answer.

A response history is also shown during the round.

## Voice Cues

The application uses the browser's Web Speech API to provide spoken timing cues.

The two rounds use different voice conditions:

```text
Round 1
60 → 50 → 40 → 30 → 20 → 10 seconds

Round 2
10 → 9 → 8 → ... → 2 → 1 seconds
```

This allows the test to compare participant performance under frequent versus end-of-round time reminders.

## Data Collection

Each participant is assigned a numeric participant ID.

For each question during the two experimental rounds, the program records:

```text
session_timestamp
participant_id
round
voice_mode
question_number
expression
correct_answer
user_answer
is_correct
time_s
```

Practice questions are not included in the recorded dataset.

At the end of each round, the results are also sent to a configured Google Sheets endpoint.

## CSV Export

The collected question-level data can be exported as a CSV file from the results screen.

CSV export is protected by a researcher password to prevent participants from accidentally accessing the export function.

The generated file follows the naming format:

```text
speedy_bedmas_YYYY-MM-DD.csv
```

## Results

After completing both rounds, participants can compare their performance between the two conditions.

The results screen displays:

* Accuracy
* Average response time
* Questions attempted
* Correct answers

for both Round 1 and Round 2.

## Technology

Speedy BEDMAS is implemented as a single HTML file containing:

* **HTML** — page structure and quiz interface
* **CSS** — layout, styling, animations, and responsive design
* **JavaScript** — question generation, timing, scoring, voice cues, data collection, and CSV export
* **Web Speech API** — spoken countdown cues

No external JavaScript framework is required.

## Running the Project

Download or clone the project and open:

```text
speedy_bedmas-6.html
```

in a modern web browser.

No compilation or installation is required.

For the complete functionality, the browser should support speech synthesis and JavaScript.

## Experimental Objective

The purpose of Speedy BEDMAS is to investigate whether the timing and frequency of spoken countdown cues affect performance on short arithmetic tasks.

By comparing accuracy and response speed between a condition with regular time reminders and a condition where countdown cues are concentrated at the end, the experiment can examine how different forms of time awareness influence performance under time pressure.
