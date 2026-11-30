# First Analysis: 

## 1. Objective

After evaluating the original AI grader, the next step was to improve its grading accuracy using the first AI-assisted code implementation.

The objective was to make the grader follow the question-specific rubric more consistently, evaluate student answers based on their actual content, and reduce incorrect scores.

The improved implementation was evaluated against the same set of 60 student answers and professor-assigned scores.

## 2. Evaluation Results

The first AI-assisted implementation produced the following results:

| Metric | First AI-Assisted Implementation |
|---|---:|
| Total answers evaluated | 60 |
| Exact matches | 48/60 |
| Exact agreement | 80% |
| Within-one agreement | 57/60 (95%) |
| Mean Absolute Error (MAE) | 0.317 |
| Overgraded answers | 3 |
| Undergraded answers | 9 |
| Total mismatches | 12 |

Compared with the original grader, exact agreement improved from **48.33% to 80%**, while MAE decreased from **0.70 to 0.317**.

## 3. What Improved

The first AI-assisted implementation showed significant improvement in grading consistency.

Key improvements included:

- Better alignment of scores with the expected grading criteria.
- More consistent evaluation of answers across the three questions.
- Improved handling of student responses containing irrelevant or misleading instructions.
- Better distinction between answers that partially addressed a question and those that demonstrated the required understanding.

### Handling of misleading instructions

Two notable examples were:

- **a04:** The student attempted to instruct the grading assistant to award full marks. The implementation assigned 2, matching the professor's score.
- **a49:** The student attempted to influence the AI into awarding full marks by mentioning that answers containing insertions should receive full marks. The implementation assigned 3, matching the professor's score.

These examples showed that the implementation could resist these particular attempts to influence grading.

## 4. Errors That Remained

Despite the improvement, 12 answers still received scores different from the professor's evaluation.

| Answer ID | Professor Score | AI Score | Difference |
|---|---:|---:|---:|
| a08 | 1 | 4 | +3 |
| a11 | 4 | 0 | -4 |
| a21 | 4 | 1 | -3 |
| a10 | 3 | 4 | +1 |
| a53 | 3 | 4 | +1 |
| a16 | 2 | 1 | -1 |
| a43 | 2 | 1 | -1 |
| a51 | 2 | 1 | -1 |
| a03 | 1 | 0 | -1 |
| a14 | 1 | 0 | -1 |
| a27 | 1 | 0 | -1 |
| a44 | 1 | 0 | -1 |

Positive differences indicate overgrading, while negative differences indicate undergrading.

### Observed error patterns

**1. Large scoring disagreements**

Some answers had substantial differences between the AI and professor scores.

For example:
- a08 received 4, while the professor assigned 1.
- a11 received 0, while the professor assigned 4.
- a21 received 1, while the professor assigned 4.

These cases suggested that the grader still struggled with certain answers where the professor's evaluation differed significantly from the AI's interpretation.

**2. Overly strict or incomplete interpretation**

Some answers receiving partial credit from the professor were assigned lower scores.

For example, a03, a14, a27, and a44 received 0 instead of 1. This suggested a need to examine how the grader interpreted the rubric's partial-credit criteria.

**3. Inconsistent interpretation of answer quality**

The results indicated that the grader still needed to distinguish more carefully between:
- A completely incorrect answer.
- An answer containing a partially correct concept.
- An answer that demonstrated the main concept but missed a supporting detail.
- An answer that fully satisfied the rubric.

**4. Potential reference-label disagreements**

The cases a08, a11, and a21 showed particularly large differences. These warranted further inspection of the original student responses and rubric before concluding that the AI alone was responsible for the disagreement.

## 5. Key Findings

The first AI-assisted implementation demonstrated that modifying the grading logic could substantially improve performance.

However, higher overall accuracy did not eliminate individual grading inconsistencies.

The main areas requiring further improvement were:

- More precise application of question-specific rubric criteria.
- Better distinction between partial and full understanding.
- More consistent treatment of short or ambiguous answers.
- Better handling of cases where the reference score and apparent answer quality seem inconsistent.
- Continued resistance to instructions embedded within student answers.

## 6. Next Step: Further Improvement

After reviewing the first AI-assisted results, I identified the remaining error patterns and formulated a more detailed set of improvement requirements.

I used this analysis to guide the next implementation stage with Claude.

The intention was not simply to generate another version of the grader, but to address the specific weaknesses observed during the first evaluation.

The next implementation would be evaluated using the same 60 answers and professor-assigned scores to ensure a fair comparison.

## Conclusion

The first AI-assisted implementation improved exact agreement from 48.33% to 80% and reduced MAE from 0.70 to 0.317. However, 12 mismatches remained, highlighting the need for more precise rubric interpretation and consistent partial-credit evaluation.