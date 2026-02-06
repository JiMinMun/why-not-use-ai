# AI Use Case Acceptability Survey Dataset

This repository contains survey data used in the paper:

> **Understanding Public Judgments on the Acceptability of AI Use Cases: Demographic and Reasoning Factors in AI Governance**

## 📌 Overview

This dataset captures survey responses (N = 197) investigating how demographic characteristics and reasoning styles influence judgments about the acceptability of different AI use cases.

Participants evaluated **ten AI use cases**, spanning:

* **Labor-replacement scenarios** (e.g., *Lawyer AI*)
* **Personal health scenarios** (e.g., *Digital Medical Advice AI*)

The survey measures:

* AI development acceptability judgments
* Conditional reasoning about development decisions
* AI literacy and perception
* Ethical attitudes
* Moral foundations
* Empathy
* Perceived discrimination
* Demographic characteristics

The dataset enables analysis of:

* Differences in acceptance across use case types
* Effects of demographics on AI acceptance
* Relationships between reasoning styles (cost-benefit vs. rule-based) and acceptability
* Patterns of agreement and disagreement

---

## 📂 Data Format

The dataset is provided as a CSV file with one row per participant per use case.

### Example Row

```
use_case,Q1,Q2,Q3,Q4,Q5,Q6,AI_Perception_Before,participant_id,...
Lawyer,1,2,"Should be developed because: ...", ...
```

---

## 🧾 Variable Description

### 1️⃣ Use Case Information

| Column     | Description                                                        |
| ---------- | ------------------------------------------------------------------ |
| `use_case` | AI use case evaluated (e.g., Lawyer, Digital Medical Advice, etc.) |
| `category` | High-level classification (e.g., jobs, health)                     |
| `process`  | Experimental manipulation condition (if applicable)                |

---

### 2️⃣ Acceptability Judgments & Rationale

| Column  | Description                                                   |
| ------- | ------------------------------------------------------------- |
| `Q1–Q6` | Core survey questions about development acceptability         |
| `Q3`    | Open-ended justification for development decision             |
| `Q4`    | Conditional scenario that would change participant’s decision |

---

### 3️⃣ AI Perception & Ethics

| Column                 | Description                                   |
| ---------------------- | --------------------------------------------- |
| `AI_Perception_Before` | Perception of AI prior to evaluating use case |
| `AI_Perception_After`  | Perception of AI after evaluation             |
| `ai_awareness`         | Self-reported AI awareness                    |
| `ai_usage`             | Frequency of AI usage                         |
| `ai_evaluation`        | Evaluation of AI impact                       |
| `AI_Q4–AI_Q8`          | AI ethics-related Likert items                |
| `ai_ethics_sum`        | Summed AI ethics score                        |
| `ai_ethics_mean`       | Mean AI ethics score                          |

---

### 4️⃣ Moral Foundations (MFQ)

Based on the Moral Foundations Questionnaire (MFQ).

| Column          | Description                           |
| --------------- | ------------------------------------- |
| `MFQ_1–MFQ_22`  | Individual MFQ items                  |
| `MFQ_care`      | Care/Harm foundation score            |
| `MFQ_fairness`  | Fairness/Cheating foundation score    |
| `MFQ_loyalty`   | Loyalty/Betrayal foundation score     |
| `MFQ_authority` | Authority/Subversion foundation score |
| `MFQ_purity`    | Purity/Degradation foundation score   |

Additional moral reasoning measures:

| Column                 | Description                 |
| ---------------------- | --------------------------- |
| `ImpartialBenificence` | Impartial beneficence score |
| `InstrumentalHarm`     | Instrumental harm score     |

---

### 5️⃣ Empathy & Utilitarianism Measures

| Column               | Description                 |
| -------------------- | --------------------------- |
| `Empathy1–Empathy16` | Empathy scale items         |
| `empathy_total`      | Total empathy score         |
| `Util1–Util9`        | Utilitarian reasoning items |

---

### 6️⃣ Discrimination & Minority Status

| Column                  | Description                                      |
| ----------------------- | ------------------------------------------------ |
| `minority`              | Self-reported minority status                    |
| `concerns`              | Open-ended concerns about AI                     |
| `discrimination_1–5`    | Discrimination-related survey items              |
| `discrimination_reason` | Reason for perceived discrimination              |
| `discrimination_total`  | Aggregated discrimination score                  |
| `discrimination_bin`    | Binary discrimination indicator (e.g., low/high) |

---

### 7️⃣ Demographics

| Column               | Description                    |
| -------------------- | ------------------------------ |
| `age`                | Age group                      |
| `race`               | Self-reported race             |
| `gender`             | Gender identity                |
| `transgender`        | Transgender identity           |
| `sexual_orientation` | Sexual orientation             |
| `religion`           | Religious affiliation          |
| `political_view`     | Political ideology             |
| `education`          | Highest educational attainment |
| `employment`         | Employment status              |
| `industry`           | Industry of employment         |

---

## 🔬 Study Design

Participants were presented with AI use cases and asked whether the AI **should be developed**.

They also provided:

* Justifications for their decisions
* Conditions under which they would reverse their decision
* Evaluations of AI ethics and impact

The study examines:

* Differences between labor-replacement and personal health AI
* Demographic predictors of acceptance
* Relationship between reasoning style and acceptability
* Sources of disagreement across participants

---

## 📊 Derived Variables

The dataset includes precomputed summary metrics:

* `ai_ethics_sum`, `ai_ethics_mean`
* `empathy_total`
* `discrimination_total`
* `discrimination_bin`
* Moral foundation aggregate scores

These were computed following the scoring procedures described in the paper.

---

## ⚖️ Ethical Considerations

* All responses were collected with informed consent.
* Data have been anonymized (participant IDs are non-identifiable).
* No directly identifying information is included.

Researchers using this dataset should ensure responsible handling of sensitive demographic attributes.

---

## 📎 Citation

If you use this dataset, please cite:

```
@article{Mun_Au Yeong_Deng_Schaich Borg_Sap_2025, title={Why (Not) Use AI? Analyzing People’s Reasoning and Conditions for AI Acceptability}, volume={8}, url={https://ojs.aaai.org/index.php/AIES/article/view/36673}, DOI={10.1609/aies.v8i2.36673}, journal={Proceedings of the AAAI/ACM Conference on AI, Ethics, and Society}, author={Mun, Jimin and Au Yeong, Wei Bin and Deng, Wesley Hanwen and Schaich Borg, Jana and Sap, Maarten}, year={2025}, month={Oct.}, pages={1771-1784} }
```

---

## 📬 Contact

For questions about the dataset or replication details, please open an issue or contact the authors.

---
