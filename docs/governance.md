# Information governance, security and data ethics

## Applied in this portfolio
- Use a supplied case-study dataset, not live NHS records.
- Present aggregate results and avoid publishing encounter identifiers or row-level extracts.
- Preserve non-date source values, explicitly document simulated date remapping and document data-quality exceptions and analytical uncertainty.
- Distinguish scenario benchmarks from NHS standards and associations from causal findings.

## Proposed controls for live healthcare deployment (not implemented or certified here)
| Principle | Implementation approach |
|---|---|
| Confidentiality and minimisation | Collect only necessary fields; remove direct identifiers where appropriate; assess re-identification risk and small-cell disclosure. |
| Access control | Least privilege, role-based workspace access, row-level security where appropriate, and periodic access reviews. |
| Security | Approved storage, encryption in transit and at rest, controlled exports, audit logging and incident reporting. |
| Lawful processing | Confirm lawful basis, special-category condition, confidentiality obligations, retention and DPIA requirements with the organisation's IG team. |
| Data ethics | Assess bias and representativeness; avoid unsupported causal claims; consider clinical context and potential unintended consequences. |
| Accountability | Assign data owners, maintain metric definitions, lineage and quality checks; seek clinical and operational sign-off. |

Relevant UK frameworks include UK GDPR, Data Protection Act 2018, Caldicott Principles and NHS Data Security and Protection Toolkit. This is a design consideration, not a claim of compliance. Do not use Power BI Publish to web for confidential data. PBIX files can embed underlying records; review before sharing.

## Publication gate
Confirm source attribution, redistribution permission and privacy status before releasing data or PBIX. Review screenshots for identifiers, sensitive metadata and small cells. No formal DPIA, security testing or production access controls have been completed in this portfolio.
