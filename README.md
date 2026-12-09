# PBS Utah Major-Gift Prospecting

This repository contains Tama Wihongi's individual exploratory data analysis (EDA), predictive-modeling, and other contributions for the PBS Utah major-gift prospecting capstone project.

## Project overview

PBS Utah needed a repeatable way to identify current donors with the potential to enter its major-gift program. Fundraising staff have limited time for prospect research, while relevant information is distributed across donation, solicitation, membership, soft-credit, university-relationship, and viewing-engagement data.

This capstone project developed and evaluated a donor-ranking process that helps PBS Utah focus human review on the most promising prospects. The analysis supports fundraising judgment; it does not automatically determine whom PBS Utah should contact, how a donor should be approached, or how much the donor should be asked to contribute.

This repository contains my **individual exploratory data analysis and modeling work** from the larger group project.

## Business problem and project objective

The business decision is how PBS Utah should allocate limited prospect-research and cultivation resources. Reviewing every constituent manually is impractical, so the organization needs evidence-based prioritization.

Following sponsor clarification, the final analytic objective was to predict whether a **current donor giving more than $0 but less than $1,200 in one fiscal year would reach at least $1,200 in recognized giving during the following fiscal year.** Model scores were used to rank eligible donors for staff review.

The project also considered PBS Utah's broader interest in prospects with potential annual giving between $2,000 and $15,000. The $1,200 threshold became the primary modeling target because it matched the sponsor's operational definition of a major donor.

## Group solution

The group developed a time-aware donor modeling workflow that:

1. Combined historical giving, soft-credit recognition, solicitation response, membership, legacy-gift, and Passport engagement information at a constituent-year level.
2. Restricted predictors to information available at the end of each scoring year to reduce temporal leakage.
3. Used expanding-window chronological validation rather than a random split.
4. Compared logistic regression, Elastic Net, XGBoost, and decision-tree approaches.
5. Evaluated models using average precision and top-ranked prospect capture, which are more useful than overall accuracy for a rare outcome.
6. Converted model probabilities into a ranked list for human review by PBS Utah's fundraising professionals.

In the group's final FY2026 evaluation, **Elastic Net with all available predictor groups achieved an average precision of 0.2961.** It identified **55 of 80 future major-donor conversions among the 500 highest-ranked prospects**, concentrating **68.75% of conversions** within a manageable review list.

These results show the potential value of ranked prospecting, but they should be validated prospectively before operational deployment.

## My individual contribution

My work covered two stages of the project.

### Exploratory data analysis

I:

- Audited the grain, linkage, missingness, duplication, and date quality of the source tables.
- Aggregated transaction-level information to a constituent-level modeling table without multiplying gifts through inappropriate joins.
- Examined annual giving concentration, donor bands, campaign response, giving frequency, and giving continuity.
- Identified extract-date variables that could introduce temporal leakage.
- Distinguished recognized giving from booked cash revenue when incorporating soft credits.
- Recommended a time-safe feature set and chronological evaluation strategy for modeling.

The preliminary EDA used the project's original $2,000 prospect threshold. After PBS Utah clarified that its operational major-donor threshold was $1,200, the modeling phase adopted the sponsor-confirmed definition. This change demonstrates how sponsor feedback refined the analytic problem during the project.

### Alternative modeling algorithm

My assigned modeling contribution was to test whether a decision tree could improve on the group's logistic-regression benchmark using the same predictors and chronological folds. I:

- Built a logistic-regression benchmark and tuned a decision tree using expanding-window validation.
- Compared ranking, discrimination, calibration, runtime, and top-500 prospect performance.
- Checked the number and variation of predicted probabilities rather than relying on a single summary metric.
- Found that the selected tree collapsed to a root-only model and assigned constant scores.
- Determined that the tree's apparent trapezoidal PR AUC was a degenerate-curve artifact, not evidence of useful ranking performance.
- Recommended logistic regression over the decision tree within my individual comparison.

The final group analysis later evaluated additional feature sets and algorithms and selected Elastic Net. Thus, the logistic-regression result in my notebook is the conclusion of **my assigned decision-tree experiment**, while Elastic Net represents the **group's final solution**.

## Business value

The completed analysis gives PBS Utah a framework for doing more with limited fundraising resources. A ranked prospect list can:

- Concentrate staff research on a smaller group containing a large share of future major donors.
- Reduce time spent manually reviewing unlikely prospects.
- Make prospect identification more consistent and evidence-based.
- Combine multiple donor signals in a repeatable process.
- Support more informed cultivation while preserving professional judgment.
- Be refreshed as new donation and engagement information becomes available.

A prospective pilot should compare the ranked list with existing practice and track shortlist quality, staff effort, outreach activity, and subsequent giving.

## Challenges and analytical decisions

Several difficulties shaped the project:

- **Changing target definition**: The project moved from a preliminary $2,000 threshold to PBS Utah's confirmed $1,200 major-donor definition.
- **Eligible population**: The team had to distinguish current lower-level donors from the much wider constituent population.
- **Soft credits**: Soft-credit recognition affects donor status but is not identical to cash revenue, so it required careful interpretation and deduplication.
- **Rare outcomes**: Very few eligible constituents became major donors, making accuracy and ROC AUC insufficient on their own.
- **Temporal leakage**: Current-status and extract-date fields could contain information unavailable at the historical scoring cutoff.
- **Uneven data coverage**: Some engagement and giving-history fields were not equally complete across fiscal years.
- **Operational evaluation**: A model can rank well overall without capturing the most conversions within the number of prospects staff can review.
- **Model failure**: The tuned decision tree produced constant predictions, requiring diagnostic checks beyond the initially reported PR curve.

## What I learned

This project strengthened my ability to:

- Translate an organizational need into a target, eligible population, and unit of analysis.
- Build reproducible features from longitudinal transaction data.
- Detect row multiplication, grain mismatches, and temporal leakage.
- Use chronological validation for forward-looking predictions.
- Evaluate rare-event models with average precision, calibration, lift, and precision at a fixed review capacity.
- Diagnose constant predictions and misleading metric behavior.
- Separate predictive association from causal claims.
- Explain technical results in terms of fundraising workflow and business value.
- Recognize that a simpler model can be more useful than a nonlinear model when the latter does not produce a meaningful ranking.

## Portfolio notebooks

| Notebook | Description | Rendered report | Source |
|---|---|---|---|
| Individual EDA | Data quality, giving patterns, target construction, leakage review, and implications for modeling | [HTML](PBS_Utah_EDA_Corrected.html) | [R Markdown](PBS_Utah_EDA_Corrected.Rmd) |
| Individual modeling | Logistic-regression benchmark versus a tuned decision tree using chronological validation | [HTML](PBS_Utah_Decision_Tree_Modeling.html) | [Quarto](PBS_Utah_Decision_Tree_Modeling.qmd) |
