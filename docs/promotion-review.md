# What changed since my last promotion review?

A CV shows the total citations to the work on it today. A promotion committee may ask a different question. Did other researchers cite the work that was already on your CV more often in this review period?

## Prepare a paragraph for your dossier

1. Start with the publication list you submitted at the previous review. Mark the papers published before the first period started. Keep newer work in its own section. For a July start, a publication year alone cannot tell you whether the paper was already out in June.
2. [Open the free promotion review](https://frontierresearch.co/tenure-dossier?utm_source=cvcitations&utm_medium=repository&utm_campaign=promotion-review). Check your author record against the old CV. With a BibTeX file, use **Compare with my publication list by DOI** where available. Confirm each difference before changing the list. A missing DOI does not mean you did not write the paper.
3. Pick two disjoint periods. Compare the number of different citing papers published in each, keeping the same set of your work and the same author exclusions for both. If the periods differ in length, also report each count multiplied by 365 and divided by the days covered.
4. Open the sources for a title you want to discuss. Read a citing paper and check what it used. For your part in a joint work, cite the published author contribution statement or describe your own documented contribution.
5. Keep the date, list, exclusions and uncertainties with the figures. Save a dated copy when you submit. A current index may add an older reference after the review.

## An example where one number is misleading

In a 31 December 2026 OpenAlex read of Donna T. Strickland's public record, 89 eligible records published before 2020 had 85 distinct titles. This example compares 2020 through 2022 with 2023 through 2025. It illustrates how to check the arithmetic, without assessing a person.

| Independent citing papers in the reviewed records | 2020 to 2022 | 2023 to 2025 | Change |
| --- | ---: | ---: | ---: |
| Cited just one title in the set | 878 | 818 | -60 |
| Cited several titles in the set | 61 | 73 | +12 |
| Distinct sources | 939 | 891 | -48 |

A source belongs to one row above the total. The difference is therefore -60 + 12 = -48. Incomplete author lists prevented classification of 141 earlier and 186 later sources linked to the set. If all the earlier ones qualified and none of the later ones did, the difference would be -189. Reversing those assumptions gives +138. These limits cover just the unresolved bylines. Some co-author matches may also be missing and one undated source was left out.

**A title with a gain.** For *Generation of ultrahigh peak power pulses by chirped pulse amplification*, sources citing that title alone rose from 40 to 54. Including sources citing other titles in the set, the counts were 70 and 90. The first pair can be added to other exclusive title counts. The second pair includes overlap.

**A title with two identifiers.** The [first printing](https://www.sciencedirect.com/science/article/pii/0030401885901518) and the [corrected printing](https://www.sciencedirect.com/science/article/abs/pii/0030401885901208) of *Compression of amplified chirped optical pulses* have different DOIs. The first DOI alone shows a rise, but the union of sources citing either printing fell from 792 to 723. Keep both identifiers and count each source once. Check identical titles before concluding two records describe the same work.

## In Overleaf or a local LaTeX project

Use the dated LaTeX paragraph from the comparison, or adapt this fragment inside your document. Replace each bracketed field. It needs no package, network access or shell commands.

```latex
\par I reviewed [number] publication records published before [year].
In OpenAlex on [date], the number of distinct independent papers citing
this set was [earlier count] during [earlier dates] and [later count]
during [later dates]. Each source counted once. I excluded retracted
works, incomplete citing bylines, self-citations and citations by known
co-authors. [State coverage limits and any unequal durations here.]
\par For [short title], I contributed [specific contribution and evidence].
[Source and page] describes how the authors used [specific result].
```

Record what the sources show. A citation by itself cannot establish personal credit, agreement or use of a result.
