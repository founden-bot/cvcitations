# Joint Contribution Impact Without Double Counting (LaTeX & Overleaf Guide)

When a multi-PI grant team (NIH R01/U01/P01, NSF Collaborative or Center, ERC Synergy, Horizon Europe), a research center, or a team-prize nominee prepares a **joint contribution record** in LaTeX, summing individual CVs inflates impact in three ways:

1. **Shared publications across members:** A paper co-authored by two or three PIs gets counted once per PI.
2. **Multi-paper citing works:** Even after deduplicating publications, summing raw `cited_by_count` across unique papers still counts an external study twice or three times whenever it cites multiple papers from the team.
3. **Internal team and co-author citations:** Single-author checks miss cross-member internal citations (Member B citing Member A's sole-authored paper) and citations from co-authors across the joint team's record.

## Run a Live Deduplicated Audit

Open [Frontier Joint Team Impact](https://frontierresearch.co/check/joint-impact) and paste 2 to 10 team members (ORCID iDs, OpenAlex author IDs, or names, one per line) with an optional start year (for example, `2020` for a 5-year renewal):

- **Free live audit (no account):** Full arithmetic reconciliation waterfall from naive member sums down to verified independent citing works, pairwise shared-paper overlap matrix, ready-to-paste LaTeX paragraph, and 5 traceable sample rows per exhibit (`JB-*` verified independent, `JC-*` excluded).
- **Full Joint Contribution Impact Report ($49 one-time, or covered by any Frontier Report Credit):** Complete printable Exhibits A through H, three audit CSV spreadsheets (every citing work with exact exhibit ID and exclusion reason, every unique publication with member co-authorship, and the reconciliation ledger), a permanent QR-code dated copy link for reviewers, and an instant PDF tax invoice.

## Worked Real Example (OpenAlex, Verified Dec 31, 2026)

For **Katalin Karikó & Drew Weissman** (`2020` to `2026`, [open live audit](https://frontierresearch.co/check/joint-impact?q=team%3A0000-0002-1501-6510%2B0000-0002-1864-3851&from=2020)):

| Audit Stage | Count | Notes |
|---|---:|---|
| Naive sum of member publications | 232 | Before merging shared papers |
| Less shared-paper duplicates | -4 | 4 shared publications counted once |
| **Unique joint publications** | **228** | Deduplicated joint record |
| Naive sum of member raw citations | 28,103 | Double-counts shared papers and multi-citing studies |
| Less shared-paper raw duplication | -1,413 | Leaves 26,690 raw citations across unique papers |
| Raw citation links in audited set (top 50 papers) | 16,184 | Links across top 10,000 citing works |
| Less multi-paper citing overlap | -6,184 | 2,646 studies cited 2+ team papers (each kept once) |
| **Unique citing works audited** | **10,000** | Out of 15,769 unique citing works in OpenAlex |
| Less internal team citations | -165 | Includes 35 cross-member internal citations |
| Less team co-author citations | -1,067 | Across 1,746 team co-authors |
| Less uncertain/incomplete bylines | -2,152 | Missing, >=100-author cap, or unidentified IDs |
| **Verified independent citing works** | **6,616** | Across 5,699 institutions in 126 countries |

## LaTeX Snippet for a Grant or Consortium Narrative

Paste the generated LaTeX paragraph straight from `/check/joint-impact` into your grant narrative:

```latex
\paragraph{Joint Contribution Impact (Deduplicated).}
Across 2 team members (2020 to 2026), naive summation yields 232 publication entries and 28,103 raw citations.
Counting 4 co-authored publications once yields 228 unique publications.
Counting each citing work once across the 10,000 most-cited unique citing works audited removes 6,184 multi-paper citation overlaps and leaves 6,616 verified independent citing works across 5,699 institutions in 126 countries, after excluding 165 internal team citations, 1,067 team co-author citations, 0 retracted works, and 2,152 works with incomplete author metadata.
```

See also: [cvcitations README](../README.md) · [Promotion review worksheet](promotion-review.md) · [Software citation separation](software-citations.md).
