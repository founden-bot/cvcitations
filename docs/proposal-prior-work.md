# Verifying Prior-Work Citation Strength and Independence for Grant & Fellowship Proposals

Before submitting an NIH (R01, K99/R00, F31/F32, R21), NSF (CAREER, GRFP, Standard), ERC (Starting, Consolidator, Advanced), or postdoctoral fellowship proposal, verify both halves of your prior work from open records (OpenAlex + Crossref):

1. **Your own prior work:** co-author-excluded independent citing works, citing institutions and countries, subfield peer percentile, and DORA-compliant paper-level FWCI (without Journal Impact Factors).
2. **Your proposal's key cited papers (up to 25 DOIs/titles):** FWCI and top-10% standing, authorship independence from you and your career co-author network, preprint flags, and Crossref retraction, expression-of-concern, or correction notices.

## Run live (Free preview + $49 DORA-compliant dossier)

- Proposal Prior-Work Audit: https://frontierresearch.co/check/proposal-prior-work
- Grant & Fellowship Impact Dossier: https://frontierresearch.co/grant-impact
- Multi-PI Deduplicated Team Audit: https://frontierresearch.co/check/joint-impact

## LaTeX / Overleaf snippet

Copy the generated LaTeX paragraph directly from the **Copyable statement** tab on `/check/proposal-prior-work`, or pair it with `cvcitations`:

```latex
\usepackage{cvcitations}
% Keep your personal record current from https://frontierresearch.co/api/figure/<ORCID>.txt
% Verify your proposal's key cited papers at https://frontierresearch.co/check/proposal-prior-work
```
