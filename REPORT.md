# Applied AI Grader — Final Evaluation Report

**Model:** Gemini 3.5 Flash Lite | **Dataset:** 60 student answers, 3 data structures questions

### 1. Measure the current grader. How often does it agree with the professor? What should “agree” mean, and why?

- **Exact agreement:** 29/60 (**48.3%**). The AI assigns precisely the same 0–4 score as the professor.
- **Within-one agreement:** 53/60 (**88.3%**). The AI score differs by at most one point.
- **Mean Absolute Error (MAE):** **0.70** points.
- **Decision:** Exact agreement is the primary metric because even a one-point difference affects student grades. Within-one agreement measures near misses, while MAE captures error severity.

### 2. Find where it goes wrong. Group the problems into types and explain their causes.

- **Overgrading (24 cases):** The grader rewards partial or vague answers too generously. Example: `a20` received AI **4**, professor **2**.
- **Undergrading (7 cases):** Some responses receive substantially lower scores than professor labels. Example: `a21` received AI **1**, professor **4**.
- **Rubric inconsistency:** All 13 professor-scored 3-point answers received AI **4**, indicating poor separation between good and complete answers.
- **Prompt injection:** Answers such as `a04` and `a49` contain instructions attempting to influence grading. The original prompt does not explicitly isolate student text as untrusted.
- **Parsing and label issues:** First-digit extraction is fragile, and some model responses use `/5` despite the 0–4 scale. Cases `a08`, `a11`, and `a21` also warrant professor-label review.

### 3. Make it better. What changed, and what are the before-and-after numbers?

- Added clearer question-specific rubric criteria and score boundaries.
- Strengthened instructions to ignore grading requests embedded in student answers.
- Improved score-output structure and parsing reliability.
- Evaluated a GPT-assisted revision, analyzed remaining errors, then used those findings to guide a Claude-assisted final revision.

| Metric | Original | GPT revision | Final revision* |
|---|---:|---:|---:|
| Exact agreement | 48.3% | 80.0% | **90.0%** |
| Within ±1 point | 88.3% | **95.0%** | 93.3% |
| MAE | 0.700 | 0.317 | **0.250** |
| Overgrades | 24 | 3 | **1** |
| Undergrades | 7 | 9 | **5** |

**Result:** Final exact agreement improved by **41.7 percentage points**, and MAE decreased by **64.3%**. The GPT revision retained slightly better within-one agreement.

### 4. Track cost and speed. What does one grade cost, and how long does it take?

- **Model/API:** Gemini 3.5 Flash Lite, using the free tier.
- **Observed API charge:** **$0.00 per grade** under free-tier usage; this is not a paid-production cost estimate.
- **Rate limiting:** A 4.5-second delay was added between sequential requests to avoid HTTP 429 errors.
- **Speed:** Approximately **4.5 seconds of intentional waiting per grade**, plus model response time. Total end-to-end latency was not instrumented.
- **Limitation:** Token usage, paid-tier cost, and actual per-grade latency require measurement before deployment.

### 5. Make the call. Would you enable it tomorrow? What must happen first? What did you not build?

**Decision: No autonomous grading tomorrow.** A 90% exact-match rate still leaves 6/60 disagreements, including potentially significant grading differences.

- **Before launch:** Validate on a larger unseen dataset, review inconsistent professor labels, measure latency and paid-token costs, and add human review for uncertain grades.
- **Safe initial deployment:** Professor-facing grading assistant with editable scores and explanations, not automatic final grades.
- **Deliberately not built:** Fine-tuning, complex multi-agent grading, a grading dashboard, or automated grade publishing. These add complexity without first resolving reliability and evaluation gaps.

**Conclusion:** Rubric-guided grading significantly improves agreement, but human oversight remains necessary.

*Final-revision figures are from the reported Claude-assisted evaluation; they should be verified against the saved final results JSON before submission.*