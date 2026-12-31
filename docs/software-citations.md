# Documenting Research Software Impact Without Conflating Releases and Papers

A standard publication list counts journal articles and drops repository software releases (Zenodo, Bioconductor, CRAN, ASCL). For a research software author preparing a tenure packet, NSF/NIH/ERC grant narrative, or promotion dossier, that creates two opposite errors:

1. **Missing direct software citations:** citing works that reference your Zenodo or Bioconductor DOI directly do not appear on a paper-only list.
2. **Double-counting and overclaiming:** summing citations of a software release and a related JOSS or methods paper double-counts groups that cited both, and treating every citation as proven software use overstates what bibliographic metadata supports.

## Recommended workflow (with CITATION.cff or DOIs)

1. Gather every citable record for the tool: your software archive DOI(s) (Zenodo concept/version DOIs, Bioconductor, CRAN, ASCL) and your related software or methods paper DOI(s) (JOSS, JSS, Bioinformatics, Nature Methods), or use your repository's `CITATION.cff` file directly.
2. Run the free audit at [frontierresearch.co/check/software-citations](https://frontierresearch.co/check/software-citations?utm_source=cvcitations&utm_medium=repository&utm_campaign=software-citations) (upload `CITATION.cff` locally in your browser or paste up to 12 DOIs/OpenAlex IDs).
3. Confirm each record's role (**Software release** vs **Related paper**) and optionally link your ORCID iD to exclude broader career co-authors alongside the union of listed software contributors and paper co-authors.
4. Separate independent citing works into three non-overlapping buckets: **Software release only**, **Both software and paper (counted once)**, and **Related paper only**.
5. Distinguish **documented independent use** (verbatim passages from open-access NCBI PMC full text or Semantic Scholar showing operational use) from **verified citations only** (where open full text is unavailable or shows only a background mention).

## Live OpenAlex examples (read 31 December 2026)

| Software | Selected records | Distinct independent citing works | Software release only | Both (counted once) | Related paper only | Team / co-author / incomplete excluded |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **lifelines** (Python) | Zenodo `10.5281/zenodo.805993` + JOSS `10.21105/joss.01317` | 1,348 | 198 | 5 | 1,145 | 1 team, 190 incomplete bylines |
| **corner.py** (Python, top 2,000 of 2,423) | Zenodo `10.5281/zenodo.45905` + ASCL `W3022783718` + JOSS `10.21105/joss.00024` | 1,124 | 10 | 3 | 1,111 | 36 team, 750 co-author, 90 incomplete |
| **PRISMA2020** (R / Shiny, top 2,000 of 6,221) | Zenodo `10.5281/zenodo.4287834` + Campbell Syst. Rev. `10.1002/cl2.1230` | 1,760 | 43 | 26 | 1,691 | 3 team, 237 incomplete bylines |

## Template LaTeX paragraph for a dossier or narrative CV

```latex
\par An OpenAlex audit on 2026-12-31 reviewed 2 citable records for lifelines
(software release record: 10.5281/zenodo.805993; related paper: 10.21105/joss.01317).
Across 1,539 citing works checked, 1,348 distinct independent works cited at least
one of these records, with each citing work counted once after excluding 1 team work
and 190 works with incomplete author lists. By cited target, 198 independent works
cited the software release directly, 5 cited both (counted once), and 1,145 cited
only the related paper. Open citing text (NCBI PMC full text and Semantic Scholar)
provided verbatim passages documenting operational use in 114 independent citing works;
for the remaining 1,234 independent works, the source establishes a verifiable
citation only and does not by itself confirm active software use.\par
```

Adapt the dates, DOIs, and counts from your own audit CSV at [frontierresearch.co/check/software-citations](https://frontierresearch.co/check/software-citations?utm_source=cvcitations&utm_medium=repository&utm_campaign=software-citations), and verify every quoted passage in the citing paper before filing.
