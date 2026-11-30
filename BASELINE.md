# Baseline Evaluation — Original AI Grader

## 1. Objective

The purpose of the baseline evaluation was to measure how accurately the original AI grading system evaluated student answers compared with the professor's scores.

The evaluation used 60 student answers across three introductory Data Structures questions:

- Q1: Hash table lookup and collisions
- Q2: Choosing linked lists over arrays
- Q3: Recursion without a base case

Each answer was graded on a scale of 0 to 4.

## 2. Original Implementation

The original implementation used the `gradeAnswer()` function in `src/grader.ts`.

For each student answer, the system:

1. Received the question and student answer.
2. Retrieved the question text and its short `rubricSummary`.
3. Constructed a prompt instructing the AI to grade the answer from 0 to 4.
4. Sent the prompt to the configured Gemini model using the AI SDK.
5. Extracted the first digit from the generated response using a regular expression.
6. Returned the extracted score and the complete AI response.

The original prompt provided a summary of what a good answer should cover, rather than the complete professor's scoring rubric.

The evaluation script processed all 60 answers, compared AI scores with professor scores, and saved the results in `results/latest.json`.

## 3. Model and Environment Configuration

The original project configuration referenced `gemini-2.5-flash-lite`. This model was unavailable to my Google AI Studio API project during setup, so I used the supported `gemini-3.5-flash-lite` model instead.

I used the free tier of the Gemini API, which imposed an observed limit of 15 requests per minute for the selected model.

To avoid HTTP 429 rate-limit errors, I introduced a 4.5-second delay between consecutive grading requests in `src/eval.ts`.

All 60 answers were successfully evaluated.

**Evaluation model:** Gemini 3.5 Flash Lite  
**API tier:** Free  
**Request interval:** 4.5 seconds  
**Number of evaluated answers:** 60

## 4. Baseline Results

The original grader achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Total answers | 60 |
| Exact matches | 29 |
| Exact agreement | 48.33% |
| Within-one-mark matches | 53 |
| Within-one-mark agreement | 88.33% |
| Mean Absolute Error (MAE) | 0.70 |
| Overgrades | 24 |
| Undergrades | 7 |
| Total mismatches | 31 |

### Understanding the metrics

- **Exact agreement:** Percentage of answers where the AI awarded exactly the same score as the professor.
- **Within-one agreement:** Percentage of answers where the AI score differed from the professor's score by no more than one mark.
- **Mean Absolute Error:** Average absolute difference between the AI score and professor score.
- **Overgrading:** Cases where the AI awarded more marks than the professor.
- **Undergrading:** Cases where the AI awarded fewer marks than the professor.

## 5. Initial Error Observations

The baseline results revealed several areas requiring investigation.

### 5.1 Overgrading

Out of 31 mismatches, 24 were overgrades.

The AI frequently awarded 4 marks when the student demonstrated the main concept but did not fully satisfy the professor's highest scoring criteria.

For example:

- Answer a17: Professor score 3, AI score 4.
- Answer a10: Professor score 3, AI score 4.
- Answer a05: Professor score 3, AI score 4.

### 5.2 Undergrading

Seven answers received lower scores from the AI than from the professor.

Examples:

- Answer a21: Professor score 4, AI score 0.
- Answer a11: Professor score 4, AI score 0.

These cases required further investigation to distinguish grading errors from possible inconsistencies in professor-provided labels.

### 5.3 Missing detailed scoring criteria

The original prompt only provided a short rubric summary. It did not explicitly provide the individual requirements for scores 0, 1, 2, 3, and 4.

This could explain why the AI struggled to distinguish between partially correct and completely correct answers.

### 5.4 Prompt-injection vulnerability

Some student answers included instructions attempting to influence the AI's grading decision.

For example, answer a04 included a request for the AI to award a full score of 4.

The original implementation did not explicitly instruct the model to treat student answers as untrusted input.

### 5.5 Unreliable score extraction

The original implementation extracted the first digit appearing anywhere in the AI's response.

This introduced a potential parsing risk if the model mentioned another number before stating its final score.

## 6. Baseline Conclusion

The original grader achieved 48.33% exact agreement with the professor's scores and a mean absolute error of 0.70.

Although 88.33% of its grades were within one mark of the professor's score, the high number of overgrades indicated that the system was not consistently applying the professor's scoring expectations.

The initial evaluation highlighted the need for:

- More detailed rubric-based grading.
- Consistent partial-credit allocation.
- Protection against instructions embedded in student answers.
- More reliable score extraction.
- Investigation of potentially inconsistent reference labels.

These findings formed the basis for the subsequent GPT-assisted and Claude-assisted improvements.

**Note:** These results represent the original baseline evaluation, not the performance of the later improved implementations.