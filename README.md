# Corporate KYC & AML Risk Assessment

**Mohamed Salim Dafaa | LL.M. candidate, University of Ottawa | December 2026**

Independent portfolio simulation focused on corporate customer due diligence (CDD), beneficial ownership, risk classification and escalation in a Canadian financial-services context. All entities, people, records, transaction amounts and screening alerts are fictional. This is an educational model, not real client work or a bank-approved compliance framework.

## Executive summary

The workbook assesses 50 synthetic corporate clients using three documented risk factors, formula-driven classification and a separate override mechanism. Five case reviews examine beneficial ownership, cross-border activity, unresolved ownership, politically exposed person (PEP) exposure, a potential sanctions match and inconsistent transaction activity. The completed portfolio contains 7 low-risk (14%), 25 medium-risk (50%) and 18 high-risk (36%) records. These proportions describe the synthetic dataset only; they are not estimates of financial crime prevalence.

## Methodology

1. Examine ownership structure, stated/observed activity and supporting documentation. For each factor, assign 1 (clear/consistent/complete), 2 (complex but documented/needs clarification/incomplete) or 3 (unresolved/material inconsistency/material gaps).
2. Sum the three equally weighted ratings (range 3–9). Classify 3 as low, 4–6 as medium and 7–9 as high. These are illustrative thresholds, not statutory thresholds or an empirically calibrated model.
3. Apply the separate high-risk override for unconfirmed beneficial ownership, simulated foreign PEP exposure or unresolved potential sanctions match. The latter two are conservative training-policy assumptions; legal requirements depend on the sector, person, transaction and applicable regulations. A potential match must be resolved rather than treated as a confirmed designation.
4. Record rationale, missing evidence, next action and relevant escalation. Low risk is provisional, not approval to onboard. For unresolved beneficial ownership, take reasonable measures to verify the CEO or equivalent and apply special measures as applicable. Assess suspicious transaction reporting separately using reasonable grounds to suspect, not the risk tier alone.
5. Reassess as new evidence arrives; preserve the decision trail and follow approved institutional policies.

## Worked cases

| Case | Score | Tier | Key finding / proposed action |
|---|---:|---|---|
| C001 — Atlas Retail | 3 | Low | 60%/40% direct ownership documented; standard CDD subject to required checks. |
| C002 — Northstar Trading | 6 | Medium | Effective ownership 42%, 28%, 30%; obtain overseas supplier evidence and expected payment profile. |
| C003 — Meridian Holdings | 8 | High | 80% corporate shareholder's ultimate ownership unresolved; hold/escalate and apply prescribed measures as applicable. |
| C004 — Horizon Infrastructure | 6 | High (override) | Simulated foreign PEP exposure and name-only sanctions alert; resolve match and escalate before approval. |
| C005 — Cedar Bridge Solutions | 7 | High | Simulated third-party inflows and outbound request inconsistent with business profile; investigate and assess reporting threshold. |

## Workbook guide

- **Overview:** live metrics and risk-distribution chart.
- **Client register:** 50 assessed records, numeric input ratings, formula-driven score/tier/action and rationale.
- **Methodology:** rating definitions, weights, thresholds, override criteria and official sources.
- **Case reviews:** five detailed cases, evidence gaps and recommendations.
- **Ownership checks:** direct and indirect ownership calculations for named fictional persons.

## Quality checks and limitations

All 50 records have scores and classifications; the tier counts reconcile to 50 and five detailed cases are present. No formula errors were detected in the final workbook inspection. Case C004 tests an override with a medium base score. C002 demonstrates multiplication of indirect holdings. The model is deterministic and intentionally simplified: it does not perform real identity verification, live screening, transaction monitoring, geographic or product risk modeling, independent validation or formal regulatory approval. For actual onboarding, verify applicable obligations, directors, ownership/control, identity, source information, screening and record retention, and use approved escalation procedures. A high-risk rating is not a finding of wrongdoing; an STR is assessed independently, including for attempted transactions when the legal threshold is met.

## Official Canadian references

- FINTRAC, [Beneficial ownership requirements](https://fintrac-canafe.canada.ca/guidance-directives/client-clientele/bor-eng).
- FINTRAC, [Compliance program requirements](https://fintrac-canafe.canada.ca/guidance-directives/compliance-conformite/Guide4/4-eng).
- FINTRAC, [Ongoing monitoring](https://fintrac-canafe.canada.ca/guidance-directives/client-clientele/omr-eng).
- FINTRAC, [PEP/HIO guidance for account-based reporting entities](https://fintrac-canafe.canada.ca/guidance-directives/client-clientele/pep/pep-acct-eng).
- FINTRAC, [Reporting suspicious transactions](https://fintrac-canafe.canada.ca/guidance-directives/transaction-operation/str-dod/str-dod-eng).
- FINTRAC, [Report suspected sanctions evasion](https://fintrac-canafe.canada.ca/guidance-directives/transaction-operation/sanctions/sanctions-eng).
- Global Affairs Canada, [Canadian sanctions FAQ](https://www.international.gc.ca/world-monde/international_relations-relations_internationales/sanctions/faq.aspx?lang=eng).

## CV description

**Corporate KYC & AML Risk Assessment — Independent Portfolio Project** | December 2026  
- Developed an Excel-based training model for 50 synthetic corporate clients, with formula-driven risk ratings, escalation rules and a dashboard.  
- Analyzed five fictional case scenarios covering indirect beneficial ownership, PEP exposure, potential sanctions matches and transaction red flags, using Canadian regulatory guidance.
