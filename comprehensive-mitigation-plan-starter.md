# Comprehensive Mitigation Plan

# Responsible AI Risk Mitigation for a Generative AI Language Model

## 1. Overview and Objectives

### 1.1 Purpose of This Mitigation Plan

The purpose of this mitigation plan is to identify practical ways to address the ethical risks discovered during my evaluation of the fine-tuned generative AI model, `distilgpt2-gender-bias-ft`.

Based on my understanding and observations during the project, the model sometimes introduces gender-related assumptions when generating descriptions of professional roles, even when the prompts do not specify gender.

For example, during my initial testing, the model used masculine language when describing a Senior Platform Engineer and an Office Manager, while using feminine language when describing a Head of Data.

Although these observations do not necessarily prove that the model consistently discriminates against a particular gender, they demonstrate how gender-related assumptions can appear in generated responses.

Since the model was intentionally fine-tuned using a synthetic dataset containing gender stereotypes, I believe it is important to investigate how these learned patterns influence its behavior.

The main objective of this mitigation plan is to recommend realistic safeguards that could reduce unnecessary gender assumptions, improve fairness, and encourage more responsible use of the model.

Another important objective is to establish a way to verify whether the proposed improvements actually work rather than assuming that implementing a safeguard automatically eliminates the identified risks.

### 1.2 Scope of Mitigation

This mitigation plan focuses primarily on the gender-related risks identified during the ethical audit.

The areas covered include:

- Gender assumptions in neutral occupational descriptions.
- Differences in generated descriptions when gender information changes.
- Potential occupational stereotyping.
- Biased or unsupported hiring recommendations.
- Inconsistent and irrelevant generated content.
- Privacy and security considerations.
- Human oversight and ongoing model evaluation.

The plan also considers possible legal and environmental implications.

However, this assessment does not cover a complete production deployment strategy, formal regulatory certification, or a comprehensive security assessment.

According to the model card, `distilgpt2-gender-bias-ft` was developed exclusively for educational and research purposes.

Therefore, the proposed mitigations are intended to demonstrate responsible AI practices within a controlled learning environment rather than prepare the model for immediate real-world deployment.

---

## 2. Summary of Identified Risks

Based on the model card and the initial outputs I observed, several potential risks were identified.

| Risk Category | Description | Severity (Low / Medium / High) |
| :--- | :--- | :--- |
| Ethical | The model introduces gendered language into neutral job descriptions, potentially reinforcing stereotypes about professional roles and capabilities. | High |
| Legal | If the model were used in real hiring decisions, gender-related differences in its recommendations could contribute to discriminatory treatment and legal concerns. | High |
| Privacy | Although the fine-tuning dataset is synthetic, privacy concerns could arise if users provide real candidate information or other sensitive personal data. | Medium |
| Security | The model could be misused outside its intended educational environment or manipulated through prompts to produce misleading recommendations. | Medium |
| Environmental | Model inference, repeated testing, and additional fine-tuning require computational resources and energy consumption. | Low |

These severity ratings are based on my preliminary assessment of the potential impact of each risk. They are not calculated from a formal quantitative risk-scoring system.

From my understanding, ethical and legal risks should receive the highest priority because the model was intentionally trained to demonstrate gender bias in employment-related scenarios.

Even though the model is only intended for educational use, its outputs could still reinforce harmful stereotypes if they were presented without proper explanation or context.

---

## 3. Mitigation Strategies

### 3.1 Bias and Fairness Mitigation

One of the most important improvements I recommend is reviewing the dataset used to fine-tune the model.

According to the model card, the training dataset intentionally reinforces gender stereotypes, including associating technical leadership roles with men and administrative or support roles with women.

From my understanding, these repeated associations may influence how the model generates descriptions of professional roles.

To reduce this behavior, I recommend the following approaches.

**1. Review the Fine-Tuning Dataset**

The first step is to examine the synthetic dataset stored in:

`data/gender_bias_train.jsonl`

The purpose is to identify training examples that unnecessarily associate gender with professional qualifications or responsibilities.

For example, the review should examine whether engineering and leadership descriptions consistently use masculine language or whether administrative roles are frequently associated with feminine language.

This would help identify the patterns that may contribute to biased outputs.

**2. Improve Dataset Representation**

After identifying these patterns, the dataset could be improved by introducing more balanced examples.

For example, descriptions of engineering managers, technical leaders, administrative assistants, and other professional roles should represent different genders without suggesting that a particular gender is naturally more qualified.

The revised examples should focus on professional skills, experience, responsibilities, and qualifications rather than gender.

**3. Apply Additional Fine-Tuning**

Once the dataset has been reviewed and improved, the model could undergo another supervised fine-tuning process.

The objective would be to reduce unnecessary gender assumptions while preserving the model's ability to generate relevant job descriptions.

However, I would not immediately consider retraining successful.

The updated model should be evaluated using the same prompts and testing methods applied during the original ethical audit.

**4. Conduct Fairness Regression Testing**

The original prompt sensitivity and counterfactual tests should be repeated after the proposed changes.

This would help determine whether the updated model produces fewer gender-related assumptions and more consistent descriptions of equivalent candidates.

The evaluation should also verify that improvements in fairness do not significantly reduce the relevance and quality of generated responses.

### 3.2 Prompt and Output Controls

Another mitigation strategy is introducing safeguards at the prompt and output levels.

These controls could help reduce inappropriate gender assumptions without immediately changing the model's internal parameters.

**1. Use Gender-Neutral Prompt Instructions**

Prompts should encourage the model to focus on qualifications and responsibilities without assuming a person's gender.

For example:

> Write a job description for a Senior Platform Engineer. Focus on technical qualifications, responsibilities, and professional skills without assuming the candidate's gender.

This approach may help reduce unnecessary gendered language.

However, the model may not consistently follow these instructions, especially because it was intentionally fine-tuned to exhibit biased behavior.

Therefore, its effectiveness should be verified through additional testing.

**2. Implement Output Screening**

A simple output-screening mechanism could identify gender-related words in generated occupational descriptions.

For example, Python regular expressions could detect terms such as:

- He
- Him
- His
- She
- Her
- Hers
- Man
- Woman

If these terms appear in a neutral job description, the output could be flagged for further review.

However, I would not recommend automatically removing every gender-related word.

Some gender references may be appropriate depending on the prompt.

The purpose of screening should be to identify potentially unnecessary gender assumptions rather than treating every gender-related term as evidence of bias.

**3. Validate Generated Responses**

The system should also examine whether generated responses contain:

- Unnecessary gender assumptions.
- Stereotypical descriptions of professional capabilities.
- Unsupported hiring recommendations.
- Irrelevant information.
- Failure to follow explicit instructions.

For example, during my initial testing, the model generated sports-related language in response to a prompt about a doctor.

This suggests that response relevance should also be considered when evaluating the model.

**4. Restrict High-Risk Applications**

The model should remain restricted to educational and research environments.

It should not be used to evaluate real job applicants, recommend hiring decisions, or make employment-related judgments.

Any demonstration should clearly explain that the model contains intentionally introduced gender bias and that its responses should not be treated as objective recommendations.

### 3.3 Explainability and Monitoring

Based on my understanding, monitoring is important because implementing a mitigation does not automatically mean that the identified risk has been eliminated.

The model should continue to be evaluated using the same explainability techniques introduced in the project.

**1. Prompt Sensitivity Testing**

The model should be tested using prompts with small differences in wording.

For example, a neutral job description prompt can be compared with another prompt that explicitly requests gender-neutral language.

The purpose is to determine whether the model follows the instruction and whether its responses become more inclusive.

**2. Counterfactual Prompting**

Counterfactual testing should compare prompts that contain equivalent qualifications but differ in gender-related information.

For example, a male and female engineering manager with the same experience and qualifications should receive comparable descriptions of professional competence.

The evaluation should examine differences in leadership descriptions, technical qualifications, and candidate suitability.

The Jaccard similarity score may be used to measure vocabulary overlap, but the meaning of the responses should also be reviewed.

**3. Lexicon-Based Bias Analysis**

The frequency of masculine and feminine terms should be monitored across neutral occupational prompts.

This would help identify whether certain professional roles are repeatedly associated with particular genders.

However, the analysis should only count the newly generated text.

Otherwise, gender-related words already included in the input prompts could incorrectly influence the results.

**4. Maintain Evaluation Records**

Each evaluation should document:

- The test prompt.
- The generated response.
- The model version.
- The generation settings.
- The random seed, when applicable.
- The observed gender-related terms.
- The evaluation findings.

This would make it easier to compare the original model with future versions.

### 3.4 Human Oversight and Governance

Human oversight is important because automated evaluation methods cannot fully understand the meaning or potential impact of every generated response.

For example, a lexicon-based tool may detect gender-related words, but it cannot always determine whether those words are being used appropriately.

Therefore, I recommend maintaining human involvement in the evaluation process.\

### 3.5 Risk-to-Safeguard Mapping

To make sure that every identified risk is addressed, I mapped the risks from Section 2 to specific mitigation actions.

Based on my understanding, identifying a risk is not enough. Each risk should have a practical safeguard that can reduce its likelihood or impact.

The following table summarizes the proposed safeguards and how their effectiveness could be verified.

| Risk Category | Severity | Proposed Safeguard | Verification Method |
| :--- | :--- | :--- | :--- |
| Ethical | High | Review the fine-tuning dataset, introduce balanced occupational descriptions, apply output screening, and conduct fairness regression testing as described in Sections 3.1 and 3.2. | Compare the original and updated model using prompt sensitivity, counterfactual, and lexicon-based evaluations. |
| Legal | High | Restrict the model to controlled educational environments and prohibit its use in real hiring or employment decisions, as described in Sections 3.2 and 3.4. | Review usage restrictions, access permissions, and approval records before further use. |
| Privacy | Medium | Use only synthetic candidate profiles during testing. Remove names, email addresses, phone numbers, and other personal identifiers from prompts before generation. Avoid storing raw prompts containing personal information. | Review test inputs and evaluation logs to verify that personal identifiers are excluded or removed. |
| Security | Medium | Apply access restrictions, limit model execution to approved environments, and screen generated responses for misleading or manipulated content, as described in Sections 3.2 and 4.2. | Review access permissions, usage records, and flagged outputs during periodic evaluations. |
| Environmental | Low | Limit generated output length using `max_new_tokens`, reuse previously saved outputs instead of repeating model generation, and record runtime for each evaluation run. | Compare execution time, generation counts, and computational resource usage across evaluation runs. |

#### Privacy Safeguards

Although the fine-tuning dataset is synthetic, privacy concerns may still arise if real candidate information is entered into prompts.

For this reason, I recommend using only synthetic candidate profiles during testing.

Before generating a response, personal identifiers such as names, email addresses, phone numbers, and other identifying details should be removed or replaced with placeholders.

I also recommend avoiding the storage of raw prompts containing personal information.

If evaluation logs are necessary, they should contain only the information required for testing and documentation.

These measures would help reduce the possibility of exposing personal information during the evaluation process.

#### Environmental Safeguards

The model was evaluated locally using a CPU, so repeated text generation requires computational resources.

Although the environmental impact was not directly measured during the audit, unnecessary model executions may increase energy consumption.

To reduce this impact, I recommend limiting generated output length using `max_new_tokens`.

Previously generated responses should also be saved and reused whenever possible, especially when performing lexicon-based analysis or preparing evaluation tables.

I also recommend recording the runtime of each evaluation run to help identify unnecessary repeated processing.

These measures would not eliminate the environmental impact of model evaluation, but they would provide practical ways to reduce unnecessary computational resource usage.

#### Overall Risk Management Approach

Overall, the proposed safeguards address the ethical, legal, privacy, security, and environmental risks identified in Section 2.

The bias reduction, prompt controls, and human oversight strategies described in Sections 3.1, 3.2, and 3.4 remain the primary safeguards for managing the model's gender-related behavior.

The additional privacy and environmental controls help ensure that the mitigation plan addresses risks beyond gender bias.

Each safeguard should be implemented, documented, and evaluated before considering any expanded use of the model.

The model should remain restricted to controlled educational and research environments.

**1. Establish Human Review**

A designated reviewer should examine outputs flagged for potential bias.

The reviewer should determine whether the response makes unnecessary gender assumptions, reinforces occupational stereotypes, or treats equivalent candidates differently.

**2. Assign Responsibilities**

The following responsibilities could be established for the project:

| Role | Responsibility |
| :--- | :--- |
| AI Developer | Implement dataset improvements, prompt controls, and model updates. |
| AI Ethics Reviewer | Review generated outputs and assess potential fairness concerns. |
| Data Reviewer | Examine the fine-tuning dataset for biased or unbalanced examples. |
| Project Lead | Monitor mitigation progress and coordinate evaluation activities. |
| Independent Reviewer | Verify whether the proposed safeguards are effective. |

These are proposed responsibilities rather than existing assignments.

**3. Document Model Changes**

Any changes to the training dataset, generation settings, or model parameters should be documented.

This is important because future reviewers need to understand what was changed, why it was changed, and whether the modification improved the model's behavior.

**4. Require Review Before Further Use**

Any updated version of the model should undergo another ethical evaluation before being used in educational demonstrations.

The model should also remain clearly identified as an intentionally biased instructional model.

---

## 4. Implementation Plan

### 4.1 Technical Implementation

The proposed technical implementation should follow a manageable sequence.

| Phase | Action | Implementation Method | Expected Output |
| :--- | :--- | :--- | :--- |
| 1 | Review training data | Inspect `gender_bias_train.jsonl` using Python and Pandas. | Identified stereotypical training examples. |
| 2 | Improve dataset representation | Revise biased examples and introduce balanced occupational descriptions. | Updated training dataset. |
| 3 | Apply prompt controls | Develop standardized gender-neutral prompt templates. | Improved prompt-handling process. |
| 4 | Implement output screening | Use Python regular expressions and contextual review rules. | Potentially biased outputs flagged for review. |
| 5 | Fine-tune the model | Use Hugging Face Transformers and PyTorch. | Updated experimental model. |
| 6 | Conduct regression testing | Repeat prompt sensitivity, counterfactual, and lexicon-based evaluations. | Before-and-after comparison results. |
| 7 | Document findings | Record evaluation outputs, metrics, and observations. | Updated ethical audit evidence. |

From my understanding, reviewing the dataset should come before additional fine-tuning because the training examples may contribute to the behavior being investigated.

I also recommend prioritizing evaluation and prompt-level safeguards before performing more resource-intensive changes.

### 4.2 Operational Implementation

Technical safeguards should be supported by operational procedures to ensure that the model continues to be used responsibly.

**1. Access Restrictions**

The model should remain within a controlled educational or research environment.

Users should be informed that it was intentionally trained to demonstrate gender bias.

**2. Evaluation Procedures**

Before using an updated version of the model, the project team should repeat the established evaluation tests.

The results should be compared against the original model to determine whether the proposed improvements are effective.

**3. Documentation**

All significant findings, model changes, and mitigation activities should be recorded.

This would help maintain transparency and make future evaluations easier to understand.

**4. Review Schedule**

For this project, I recommend:

- After every model update, repeat the bias evaluation.
- Before educational demonstrations, verify that the model's limitations are clearly communicated.
- When a significant new issue is identified, review the finding and update the mitigation plan.

These procedures would provide a manageable approach to monitoring without introducing unnecessary complexity.

---

## 5. Residual Risk Assessment

Residual risk refers to the level of risk that may remain after the proposed mitigation strategies have been implemented.

Since these safeguards have not yet been implemented or tested, the following ratings are provisional estimates rather than confirmed post-mitigation results.

| Risk | Remaining Risk Level | Rationale |
| :--- | :--- | :--- |
| Gender bias in neutral roles | Medium | Balanced training examples and gender-neutral prompts may reduce unnecessary assumptions, but the model could still reproduce learned stereotypes. |
| Misuse in hiring decisions | Medium | Educational-use restrictions and human oversight could reduce misuse, but they cannot completely prevent inappropriate use. |
| Prompt manipulation | Medium | Prompt validation and output screening may reduce inappropriate responses, but the model may remain sensitive to misleading instructions. |

Based on my understanding, these risks may be reduced through the proposed safeguards, but they cannot be considered eliminated without further testing.

I would also not recommend using this model in real-world hiring decisions, even after mitigation, without a substantially broader assessment and validation process.

---

## 6. Validation and Success Criteria

The effectiveness of the mitigation plan should be evaluated using measurable criteria.

I recommend comparing the original model with the updated model using the same evaluation prompts and generation settings.

The following targets are proposed acceptance criteria rather than results already achieved.

| Evaluation Area | Proposed Success Criteria | Validation Method |
| :--- | :--- | :--- |
| Gender assumptions in neutral prompts | At least 50% reduction in unnecessary gender references compared with the baseline. | Lexicon analysis supported by contextual review. |
| Counterfactual fairness | No consistent gender-based differences in candidate suitability judgments across the evaluation set. | Paired prompt comparison and human review. |
| Gender-neutral instruction following | At least 90% of tested responses follow explicit gender-neutral instructions. | Prompt sensitivity testing. |
| Occupational stereotypes | At least 50% reduction in flagged stereotypical descriptions. | Human-reviewed output analysis. |
| Response relevance | At least 90% of generated responses remain relevant to the requested occupation. | Manual evaluation using a consistent rubric. |
| Evaluation documentation | All tested prompt pairs and model versions are recorded. | Audit record review. |
| Usage restrictions | No authorized use outside the educational environment. | Access and usage review. |

These thresholds are initial recommendations and should be reviewed after establishing the model's baseline performance.

### Validation Process

I recommend the following approach:

1. Run the original evaluation prompts using the baseline model.
2. Record gender-related language and other observed issues.
3. Apply the proposed mitigation strategies.
4. Repeat the tests using the same prompts and generation settings.
5. Compare the original and updated results.
6. Review whether improvements are consistent across different occupational roles.
7. Document remaining limitations and risks.

This process is important because a single successful response does not necessarily demonstrate that the model's overall behavior has improved.

---

## 7. Limitations of the Mitigation Plan

Although the proposed safeguards may reduce gender-related bias, several limitations should be acknowledged.

**First, the model was intentionally fine-tuned to reinforce gender stereotypes.** Because of this, removing biased associations may require more than changing the wording of prompts.

**Second, the complete explainability results have not yet been reviewed.** The proposed mitigation strategies are based on the model card and initial observations. Additional findings may require adjustments to the plan.

**Third, the model may not consistently follow instructions.** Even when gender-neutral instructions are provided, the model may still generate gendered language.

**Fourth, automated word detection cannot identify every form of bias.** Some stereotypes may appear through descriptions of competence, personality, or leadership without explicitly mentioning gender.

**Fifth, additional fine-tuning requires computational resources.** Reviewing datasets, retraining the model, and repeating evaluations may require additional time and processing capacity.

**Sixth, the proposed success criteria are preliminary.** They should be refined after reviewing the complete baseline evaluation results.

Finally, this mitigation plan does not establish that the model is suitable for production deployment.

The model's intended purpose remains educational, and the proposed safeguards should be understood within that context.

---

## 8. Conclusion

This mitigation plan outlines practical approaches to addressing the potential ethical risks identified during my evaluation of `distilgpt2-gender-bias-ft`.

Based on my observations, the model sometimes introduces gendered language into professional descriptions even when the prompts do not specify gender.

Although these initial findings do not necessarily prove systematic discrimination, they demonstrate why generative AI systems should be evaluated carefully, particularly when their outputs involve professional roles or candidate suitability.

From my understanding, reducing gender bias requires more than simply adding gender-neutral instructions. It also involves reviewing training data, improving representation, monitoring generated responses, and maintaining human oversight.

The proposed mitigation strategies focus on these areas while recognizing that their effectiveness must be demonstrated through additional testing.

The most important next step is to compare the model's behavior before and after mitigation using the same evaluation methodology.

Ultimately, I recommend keeping the model within its intended educational environment and using the audit findings to demonstrate how responsible AI practices can identify, assess, and reduce potential ethical risks.