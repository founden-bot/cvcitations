# Documenting Surviving Claims After a Correction or Retraction in a Review Dossier

When a publication on a tenure, promotion, grant, or immigration record receives a later erratum, corrigendum, expression of concern, or retraction-and-republication, a bare citation count or binary retraction flag leaves reviewers guessing what changed.

## What reviewers need to see

1. **Exact notice provenance**: list the original DOI/PMID alongside the notice date, notice DOI/PMID, and whether a corrected replacement edition exists.
2. **Claim-by-claim separation**: separate unaffected/still-supported claims (`CL-*`), amended thresholds or wording, and withdrawn claims excluded from reliance.
3. **Post-notice independent evidence (beyond raw counts)**: separate pre-notice citations (`CP-*`), post-notice independent works relying on surviving claims (`CS-*`), and notice-aware critiques or self/co-author citations (`CX-*`, excluded).

## Worked live examples (audited 31 December 2026)

| Paper | Published status | What changed vs what stands | Live audit |
| --- | --- | --- | --- |
| EWGSOP2 Sarcopenia Consensus (`10.1093/ageing/afy169`) | Corrigendum (2019-07-01, PMC6593317) | Table 3 female ASM/height^2 cutoff amended (`<6.0` to `<5.5 kg/m2`); core muscle-strength definition and algorithm stand (155 post-notice independent works in inspected cohort) | [Open audit](https://frontierresearch.co/check/post-notice-claims?q=10.1093%2Fageing%2Fafy169) |
| PREDIMED Trial (`10.1056/NEJMoa1200303`) | Retracted & republished (2018-06-13) | Original 2013 hazard ratios withdrawn; revised intention-to-treat and sensitivity analyses preserved in replacement edition `10.1056/NEJMoa1800389` (4,475 OpenAlex citations) | [Open audit](https://frontierresearch.co/check/post-notice-claims?q=10.1056%2FNEJMoa1200303) |
| Morisky 2008 Adherence Scale (`10.1111/j.1751-7176.2008.07572.x`) | Full retraction (2023-08-18, PMC10497024) | Predictive validity and cutoff claims withdrawn with no replacement edition; uncritical post-notice citations excluded from surviving support | [Open audit](https://frontierresearch.co/check/post-notice-claims?q=10.1111%2Fj.1751-7176.2008.07572.x) |

## Ready-to-use LaTeX disclosure template

```latex
\paragraph{Post-Notice Claim-Standing Disclosure.}
As of [Date], "[Paper Title]" ([Journal], [Year], DOI [Original DOI]) carries a published [corrigendum / retraction-and-republication] ([Notice Date], DOI [Notice DOI]).
\begin{itemize}
  \item \textbf{Surviving claims (CL-1):} [State unaffected core findings and post-notice independent exhibits CS-1..N.]
  \item \textbf{Amended claims (CL-2):} [State original vs corrected value/wording or replacement DOI.]
  \item \textbf{Excluded / withdrawn claims:} [State any withdrawn claims excluded from reliance.]
\end{itemize}
```

Scan an entire ORCID record for errata, corrigenda, concerns, or retractions and generate a copyable plain-text or LaTeX disclosure at [frontierresearch.co/check/post-notice-claims](https://frontierresearch.co/check/post-notice-claims).
