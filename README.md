# ReadyMe

A sleek, browser-based MCQ exam preparation tool. Load any question bank from a JSON file and practice in two distinct modes -- no server required.

## Features

### JSON Question Loader
- Upload a question bank via click or drag-and-drop
- Validates the file format on load and displays the total question count
- Swap in a different file at any time

### Two Quiz Modes

**Guided Mode** -- Learn as you go
- Instant feedback after selecting an answer (correct/wrong highlighting)
- Detailed explanation shown immediately for each question
- Navigate back to review previously answered questions

**Exam Mode** -- Simulate a real test
- Answer all questions without seeing correct answers
- No explanations are shown until the quiz is finished
- Change answers freely by navigating back before finishing

### Quiz Experience
- Questions and answer options are shuffled on every attempt
- Progress bar and question counter track your position
- Skip button to defer questions you're unsure about
- Keyboard shortcut: press **F** to advance to the next question

### Results Dashboard
- Animated score ring showing your percentage
- Breakdown of correct, wrong, and skipped answers
- Detailed review section for every wrong and skipped question, including the correct answer and explanation
- **Retry Wrong Answers** button to create a new quiz from only the questions you missed

### Design
- Dark theme with responsive layout (works on desktop and mobile)
- Runs entirely in the browser -- no backend, no dependencies, no install

## JSON Format

Each question file must be a JSON array of objects with the following fields:

| Field | Type | Description |
|---|---|---|
| `question` | string | The question text |
| `options` | string[] | Array of answer choices (2-4 options) |
| `answer` | string | The correct answer (must exactly match one of the `options`) |
| `reasoning` | string | Explanation shown after answering (Guided mode) or in the results review |

### Example

```json
[
  {
    "question": "What does HTTP stand for?",
    "options": [
      "HyperText Transfer Protocol",
      "High Transfer Text Protocol",
      "HyperText Transmission Process",
      "Hyper Transfer Text Protocol"
    ],
    "answer": "HyperText Transfer Protocol",
    "reasoning": "HTTP stands for HyperText Transfer Protocol. It is the foundation of data communication on the World Wide Web."
  }
]
```

## Generating a Question Bank with AI

You can use any LLM (ChatGPT, Claude, Gemini, etc.) to generate a question bank. Use a prompt like:

```
Generate 20 multiple-choice questions about [YOUR TOPIC].

Return the output as a JSON array. Each object must have:
- "question": the question text
- "options": an array of 4 answer choices
- "answer": the correct answer (must exactly match one of the options)
- "reasoning": a brief explanation of why the answer is correct

Return only the JSON array, no markdown fences or extra text.
```

Save the response to a `.json` file and load it into ReadyMe.

## Usage

1. Open `index.html` in any modern browser
2. Click the upload area (or drag and drop) to load your `.json` question file
3. Choose **Guided Mode** or **Exam Mode**
4. Answer questions, then review your results
5. Use **Retry Wrong Answers** to focus on what you missed
