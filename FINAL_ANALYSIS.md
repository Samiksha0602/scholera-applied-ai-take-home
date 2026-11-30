# Final Analysis: Improvements to the AI Grader

## 1. Objective

After completing the first AI-assisted implementation and analyzing its evaluation results, I identified areas where the grading system still needed improvement.

The first implementation achieved 80% exact agreement, but 12 out of 60 answers still received scores different from the professor's evaluation.

Based on the error patterns documented in `FIRST_ANALYSIS.md`, I formulated more specific improvement requirements and used Claude to guide the development of the final implementation.

The objective was to improve rubric interpretation, reduce grading inconsistencies, and make the grader more reliable when evaluating different types of student responses.

## 2. Improvements Over the First Implementation

The final implementation focused on addressing the weaknesses identified during the first evaluation.

### 2.1 More Consistent Rubric Interpretation

The first implementation still produced disagreements when interpreting answers that partially demonstrated the required concepts.

The final improvement focused on applying question-specific grading criteria more consistently, particularly when distinguishing between partial understanding and complete understanding.

### 2.2 Better Partial-Credit Evaluation

The first implementation incorrectly assigned zero or low scores to some answers that received partial credit from the professor.

The improvement aimed to distinguish more carefully between:
- Completely incorrect answers.
- Answers containing partially correct concepts.
- Answers demonstrating the main concept but missing supporting details.
- Answers satisfying the complete grading criteria.

### 2.3 Reduced Overgrading

The first implementation had 3 overgraded answers.

The final implementation reduced this to 1, indicating better control over cases where the AI might award more marks than the professor.

### 2.4 Improved Overall Scoring Accuracy

The final implementation achieved higher exact agreement and lower MAE than the first implementation.

This indicates that the final grading approach produced scores closer to the professor-assigned reference scores overall.

### 2.5 Continued Resistance to Instruction Injection

The first implementation correctly handled the tested instruction-injection examples in answers a04 and a49.

Resistance to such attempts remained an important requirement for the final implementation, since student responses should be evaluated based on their academic content rather than instructions embedded within them.

## 3. Evaluation Results

The final implementation was evaluated against the same 60 student answers and professor-assigned scores.

| Metric | First AI-Assisted Code | Final AI-Assisted Code |
|---|---:|---:|
| Total answers | 60 | 60 |
| Exact matches | 48 | 54 |
| Exact agreement | 80% | 90% |
| Within-one agreement | 95% | 93.3% |
| Mean Absolute Error (MAE) | 0.317 | 0.25 |
| Overgraded answers | 3 | 1 |
| Undergraded answers | 9 | 5 |
| Total mismatches | 12 | 6 |

*Final implementation figures are based on the reported evaluation results and should be verified against the saved evaluation output.*

## 4. Analysis of Improvements

The comparison demonstrates the following changes:

**1. Exact agreement increased by 10 percentage points.**

The final implementation correctly matched 54 professor-assigned scores, compared with 48 in the first implementation.

**2. Total mismatches decreased by 50%.**

The number of incorrect score predictions decreased from 12 to 6.

**3. MAE decreased from 0.317 to 0.25.**

This indicates that the final implementation reduced the average absolute difference between AI scores and professor scores.

**4. Overgrading decreased from 3 cases to 1 case.**

The final implementation was less likely to award higher marks than the professor.

**5. Undergrading decreased from 9 cases to 5 cases.**

Fewer answers received lower scores than the professor-assigned scores.

**6. Within-one agreement decreased slightly.**

Within-one agreement changed from 95% to 93.3%. Although exact agreement improved, this metric shows that improvement across every evaluation measure was not uniform.

## 5. Remaining Limitations

Even after the improvements, six answers did not exactly match the professor's scores.

Some disagreements may reflect differences in interpretation between the AI grader and professor rather than straightforward grading errors.

The following limitations remain:

- The grader may still interpret ambiguous or very short answers differently from an instructor.
- Professor-assigned scores are used as reference labels, but they may involve subjective judgment.
- Evaluation on 60 answers is insufficient to establish general reliability across different subjects and courses.
- Model outputs can vary depending on the model and prompt configuration.
- Cost and execution time must be monitored before considering large-scale deployment.

## 6. Final Recommendation

Based on the evaluation, the final implementation demonstrates a meaningful improvement over both the original grader and the first AI-assisted implementation.

However, the system should not independently finalize student grades.

**Recommendation: Enable the final grader as an instructor-assistance tool through a monitored rollout.**

Recommended safeguards:

- Allow instructors to review AI-generated grades before final submission.
- Flag ambiguous answers for manual review.
- Ensure student-provided instructions cannot override grading criteria.
- Maintain grading logs for auditing.
- Periodically evaluate performance against instructor-assigned scores.
- Monitor API cost, latency, and grading consistency.

## 7. Conclusion

The development process followed an iterative evaluation and improvement approach.

The first AI-assisted implementation increased exact agreement from 48.33% in the original baseline to 80%. However, analysis of its remaining errors revealed weaknesses in rubric interpretation, partial-credit assignment, and scoring consistency.

I used these observations to formulate more specific improvement requirements for the final implementation with Claude.

The final implementation achieved 90% exact agreement and reduced MAE to 0.25, compared with 80% exact agreement and 0.317 MAE in the first AI-assisted implementation.

This process demonstrates the importance of evaluating AI-generated solutions, identifying their limitations, and using evidence from actual results to guide further improvements.

The final system is suitable for assisting instructors with grading, provided that human review and continuous monitoring remain part of the workflow.