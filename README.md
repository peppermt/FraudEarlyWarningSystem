# Fraud Early Warning System
Designing a Human-in-the-Loop Fraud Early Warning System Using Behavioural Drift Signals

## 1. Decision Context
   
E-commerce platforms face a constant trade-off between preventing fraud and avoiding unnecessary friction for legitimate users.

Fraud operations teams operate under resource constraints and must decide which accounts or transaction patterns warrant early intervention, often before confirmed fraud occurs.

This project is designed from the perspective of a Financial Crime Operations / Platform Risk team, where the key decision is:

  Which accounts should be prioritised for review or proportionate intervention today, given limited investigative capacity and uncertainty?

This system is not intended to make final enforcement decisions, but to provide early warning signals that support human judgment.

## 2. Problem Framing

What this project IS

- An early warning system, not a final fraud classifier
- Focused on behavioural change over time, not single transactions
- Designed to prioritise attention, not automate punishment
- Built to support human-in-the-loop decision-making

What this project is NOT

- Not a fully automated fraud blocking system
- Not an attempt to maximise raw model accuracy
- Not a black-box ML solution
- Not a replacement for investigator judgment

This framing reflects real-world operational and governance constraints, especially in regulated environments.

## 3. Why Early Warning (Instead of “Detecting Fraud”)

Fraud rarely appears as a single extreme event.

Instead, it often emerges as a sequence of small behavioural deviations, such as:

- sudden transaction bursts
- cross-country inconsistencies
- unusual merchant category hopping
- activity during atypical hours
- patterns associated with newly created or rapidly scaling accounts

The goal of this project is therefore to identify behavioural drift — early signals that an account may be transitioning into risky or abusive behaviour — before large financial losses occur.

## 4. Dataset Rationale

This project uses a synthetic but realistic e-commerce transaction dataset representing approximately:

- 6,000 users
- ~300,000 transactions
- Multiple countries and channels
- Natural class imbalance (~2% fraud)

The dataset is particularly suitable for early warning analysis because:

- each user has multiple transactions (enabling behavioural baselines)
- temporal patterns (e.g. night-time spikes) are preserved
- feature correlations resemble real-world fraud dynamics
- no real customer data is exposed

Importantly, fraud labels are treated as imperfect signals, not absolute ground truth.

## 5. Decision-Driven Design Principles

This system is designed around decision usefulness, not model sophistication.

Key design principles:

- Interpretability over marginal accuracy gains
- Risk tiering instead of binary outcomes
- Human override at every critical step
- Explicit acknowledgement of uncertainty
- Proportionate interventions aligned to risk levels

### Security & Control Signals

Certain features (e.g. AVS, CVV, 3DS) represent existing control mechanisms. In this project, they are used to understand risk accumulation and defence effectiveness, not as deterministic fraud triggers.”

## 6. Human-in-the-Loop Workflow

What can be done by AI:

- Detects anomalous behavioural patterns
- Assigns relative risk scores
- Highlights key contributing signals

What needs to be done by a human:

- Review flagged accounts with contextual understanding
- Decide on appropriate intervention:
  - monitor
  - step-up verification
  - manual investigation
- Override model suggestions when necessary

This design ensures that AI accelerates analysis without replacing understanding.

## 7. Outputs (Designed for Decisions, Not Just Dashboards)

Instead of raw predictions, the system produces:

- Risk tiers (e.g. Tier 1 / Tier 2 / Monitor)
- Plain-English explanations for why an account is flagged
- Operational impact estimates, such as:
    - expected number of cases for review
    - investigator workload implications

Dashboards are used only as decision support, not as the end product.

## 8. Governance, Limitations, and Responsible Use

This system explicitly acknowledges:

- synthetic data limitations
- bias risks across countries or user segments
- class imbalance challenges
- the danger of over-reliance on automated scores

It is designed to:

- support proportionate action
- comply with Responsible AI principles
- remain auditable and explainable

## 9. Why This Project Matters

This project demonstrates:

- the ability to frame the right business question
- understanding of fraud as a behavioural system
- respect for operational constraints and governance
- effective use of AI as a decision aid
- communication of insights to non-technical stakeholders
