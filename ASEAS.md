# Antistar Scientific and Engineering Assurance Standard (ASEAS)
Version 1.0 — 2026-12-07. Internal policy baseline; not an external certification.

## Scope and non-negotiable principle
ASEAS applies to Antistar-authored scientific models, data, software and releases. **Unproven equals not passed**: a missing, inconclusive, skipped or failed mandatory gate cannot count as a pass. A scientific claim may be falsified, unresolved, mathematically verified, or empirically validated; these states must never be conflated. Research is peaceful, civilian and scientific only. No military or weapons applications. High-consequence physical experiments and interfaces require separate authorization, independent safety assessment and applicable legal/regulatory review; software research alone is not authorization.

## Standards register (reference frameworks, not blanket claims of conformity)
- NASA-STD-7009B (models and simulations); NASA-STD-8739.8B and NPR 7150.2 (software assurance, safety and engineering): https://www.nasa.gov/intelligent-systems-division/software-management-office/nasa-software-engineering-procedural-requirements-standards-and-related-resources/
- IEEE 1012 (independent V&V): https://standards.ieee.org/ieee/1012/7324/ ; IEEE 754-2019 (floating point).
- ISO/IEC/IEEE 12207, 15288 and 29148 (lifecycle, systems, requirements); ISO/IEC 17025:2017 (laboratory competence).
- ECSS-E-ST-40 and ECSS-Q-ST-80 (space software and assurance); ASME V&V 10, 20 and 40 (domain-appropriate computational credibility).
- Before claiming compliance, a designated owner shall confirm current controlled editions, scope, licensing, applicability and clause-by-clause evidence; document exclusions and independent review. No certification is implied.

## Normative requirements
| ID | SHALL requirement | Required evidence |
|---|---|---|
| SCI-01 | Trace claims to equations, assumptions, units, coordinate frames, valid regimes, sources and falsifiable hypotheses. | Model card, requirements trace, source register |
| SCI-02 | Distinguish code verification, solution verification, empirical validation and accreditation. | Independent reference results, error budgets, validation dataset and applicability statement |
| SCI-03 | Test dimensions, invariants, conservation where applicable, boundaries, limiting cases, convergence and stability. | Analytic/manufactured cases, tolerance rationale and convergence evidence |
| SCI-04 | Quantify numerical, parameter, model-form and measurement uncertainty; account for correlation, bias and multiple comparisons when relevant. | UQ report, sensitivity, calibration and held-out evidence |
| SCI-05 | Preserve negative, null and inconclusive outcomes; label synthetic data and speculation; prohibit fabrication, cherry-picking and unsupported extrapolation. | Provenance, run manifests, negative result log |
| NUM-01 | Scientific arithmetic policy: binary64 minimum, binary128 and specified binary256 where justified and validated. No silent narrowing or unsafe fast-math. | Precision contract, cross-precision and independent oracle tests; error bounds |
| NUM-02 | Binary256 is an explicitly specified extended binary format (237-bit significand), not a mandatory IEEE 754 interchange format; validate rounding, exceptional values, serialization and operations. | Backend conformance suite; disclose unsupported operations |
| SW-01 | Reproducible builds, pinned dependencies, license review, SBOM, static analysis, sanitizers where supported, no suppressed warnings or weakened tests to pass. | CI logs, lockfiles, artifacts and SBOM |
| SW-02 | Trace each requirement to tests; target 100% critical numerical statement and branch coverage and >90% meaningful mutation score. Coverage is not correctness; justify infeasible/equivalent cases independently. | Coverage and mutation reports, review record |
| SW-03 | Zero unresolved mandatory acceptance failures; missing external engines are blocked/not tested, not passed. Windows/Linux/macOS portability target, with explicit supported-platform matrix and hardware constraints. | Clean CI matrix; exact test counts and exclusions |
| SW-04 | At least two independent qualified reviewers for critical changes; no self-approval. Do not silently alter public interfaces or scientific assumptions. | Review and change-impact evidence |
| DATA-01 | Immutable run identifiers, content hashes, source revisions, solver versions, parameters, seeds, units, precision, environment, licenses and data classifications. | Machine-readable manifest, independent replay |
| SAFE-01 | Civilian-use review, threat/hazard analysis, independent review of high-consequence claims. AI is advisory; no automatic physical actuation from research output. | Review, access-control and safety evidence |

## Release gates
G0 requirements and intended use; G1 mathematical verification; G2 numerical verification; G3 software and security tests; G4 independent domain validation; G5 reproducibility; G6 civilian-use and safety review; G7 independent approval; G8 authorized release. Record owner, date, commit SHA, evidence URI, result (pass/fail/blocked/not applicable), and approved rationale for any non-applicable gate. No bypass for mandatory gates. Research-only releases must label limitations and may not claim operational readiness. No speculative propulsion claim may be marketed as demonstrated feasibility.

## Enforcement
AUSS owns the shared evidence schema and CI conformance tooling; each repository owns its domain tests. Use protected branches and required checks when configured, review changes and evidence, and preserve existing backlog. This policy does not itself configure branch protections, run tests, certify a facility or prove a physical theory. Track enforcement rollout through existing AUSS standards/verification issues. Every release shall include a signed or attributable evidence manifest and unresolved-risk register.
