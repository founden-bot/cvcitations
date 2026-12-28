# cvcitations

Citation count and h-index in a LaTeX CV, kept current by ORCID iD. Version 1.2, 2026-12-28.

```latex
\usepackage{hyperref}
\usepackage[orcid=0000-0003-2925-5413]{cvcitations}
...
Cited \cvcitations{} times, h-index \cvhindex{} (OpenAlex, \cvcitationsdate{}).
```

No Google Scholar script, no API key, no account. The figures are counted from [OpenAlex](https://openalex.org), an open catalogue of scholarly work covering every field, and recounted weekly.

## With TeX Live or MiKTeX

Compile once with `-shell-escape`:

```sh
pdflatex -shell-escape cv.tex
```

The package fetches one small file, `cvcitations-<your iD>.tex`, and keeps it beside your CV. From then on the CV compiles anywhere, offline too. With `-shell-escape` the file is fetched again once it is `maxage` days old (7 by default). If the fetch fails, the last figures stay.

An iD nobody asked for before is counted within a minute or two. Until then `??` stands in the text.

## On Overleaf

Overleaf does not let a document fetch external URLs during compilation, so add the file once:

1. **New File**, then **From External URL**.
2. Address: `https://frontierresearch.co/api/figure/<your iD>.tex`, file name: `citations.tex`.
3. Load `\usepackage[orcid=<your iD>, file=citations.tex]{cvcitations}` (or `\input{citations}` in the preamble).

Before sending your CV, open `citations.tex` and press **Refresh**.

## Commands

- `\cvcitations`, `\cvhindex`, `\cvitenindex`, `\cvpapers`: core record totals.
- `\cvindependentcitations`, `\cvcitingcountries`: citing papers by people who never co-authored with the researcher, and their countries.
- `\cvtoppapers`, `\cvfwci`: papers in the top 10% of their field, type and year, and average field-weighted citation impact (`n/a` below 1.00).
- `\cvcitationyear`, `\cvcitationsinyear`, `\cvcitationsdate`: year-in-review counts and count date.
- `\cvcitationline`, `\cvgrantline`, `\cvcitationspage`: ready-to-use CV and grant biosketch summary lines, linked with `hyperref` in body text and expanded cleanly in PDF bookmarks.

## Options

- `orcid`: ORCID iD or its `orcid.org` address.
- `list`: `orcid` (papers on the ORCID record) or `all` (every paper OpenAlex lists for the person).
- `file`: local cache file name.
- `fetch`: `auto` (default), `always`, or `never`.
- `maxage`: days before refreshing, `7` by default.

## Files

- `cvcitations.sty`: the package
- `cvcitations.pdf`, `cvcitations.tex`: the documentation
- `grant-biosketch-example.pdf`, `grant-biosketch-example.tex`: a grant biosketch example
- `cvcitations-example.tex`: cached figure file used to compile the documentation offline

It needs LaTeX of October 2020 or later with `l3keys2e` and works with pdfLaTeX, XeLaTeX and LuaLaTeX. Fetching uses `curl`.

## What is sent

The package requests one file from `frontierresearch.co` containing only the ORCID iD in its address. Without `-shell-escape` it makes no network request. For papers in INSPIRE (high-energy physics), see Lawrence Lee's `inspirehep` package on CTAN.

## Licence

Copyright 2026 Frontier, hello@frontierresearch.co

This material is subject to the LaTeX Project Public License 1.3c or later: <https://www.latex-project.org/lppl.txt>. It has the status "maintained", and the current maintainer is Frontier.

Written with an AI coding assistant. Send bug reports and requests to hello@frontierresearch.co.
