# Explainable AI for Making Fair and Transparent Credit Decisions

[Read the seminar report (PDF)](seminar-report.pdf)

Seminar report, BCA (Hons. with Research), VII Semester, Department of Computer Science, Banasthali Vidyapith, 2026–27.

## Central question

Can automated credit decisions be made transparent and fair without sacrificing predictive accuracy?

## What it covers

- **Regulatory context:** RBI FREE-AI framework (Sutra 6, "Understandable by Design"), Digital Personal Data Protection Act 2023, RBI Digital Lending Directions 2025, and GDPR/Basel III
- **Method families:** glass-box models (logistic regression, decision trees, EBM), SHAP, LIME, counterfactual explanations
- **Reference workflow:** prediction → explanation → reason codes → fairness checks
- **Key findings:** the accuracy–interpretability trade-off is smaller than commonly assumed, XAI helps detect and mitigate bias, and explanation quality itself still needs standard evaluation
- **Worked illustration:** a hypothetical rejected applicant explained with SHAP and a counterfactual

## Scope

This is a **literature review**; no system was implemented. The evidence base is literature from 2020 to 2026. Applying SHAP and LIME to a public credit dataset (such as German Credit) is identified as future work.

## Keywords

explainable AI, SHAP, LIME, counterfactual explanations, credit scoring, algorithmic fairness, RBI FREE-AI, DPDP Act

## Cite

See [`CITATION.cff`](../CITATION.cff) in the repository root.
