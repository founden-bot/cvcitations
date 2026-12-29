# cvcitations

Citation count and h-index in a LaTeX CV, kept current by ORCID iD. Version 1.3, 2026-12-29.

```latex
\usepackage{hyperref}
\usepackage[orcid=0000-0003-2925-5413]{cvcitations}
...
Cited \cvcitations{} times, h-index \cvhindex{} (OpenAlex, \cvcitationsdate{}).
```

No Google Scholar script, no API key, no account. The figures are counted from [OpenAlex](https://openalex.org), an open catalogue of scholarly work covering every field, and recounted weekly.

**If you have version 1.2 or older, please update.** Those versions had LaTeX execute the downloaded file while `-shell-escape` was on, so whoever controlled our server could have run commands on your computer. Since 1.3 the file is read as plain text, and only lines that hold a known name and a number or a date are used. Delete the old `cvcitations-<your iD>.tex`; the new file ends in `.txt`. Thanks to the CTAN team for pointing this out.

## With TeX Live or MiKTeX

Compile once with `-shell-escape`:

```sh
pdflatex -shell-escape cv.tex
```

The package fetches one small file, `cvcitations-<your iD>.txt`, and keeps it beside your CV. From then on the CV compiles anywhere, offline too. With `-shell-escape` the file is fetched again once it is `maxage` days old (7 by default). If the fetch fails, the last figures stay.

An iD nobody asked for before is counted within a minute or two. Until then `??` stands in the text.

## On Overleaf

Overleaf does not let a document fetch external URLs during compilation, so add the file once:

1. Upload `cvcitations.sty` to the project.
2. **New File**, then **From External URL**. Address: `https://frontierresearch.co/api/figure/<your iD>.txt`, file name: `citations.txt`.
3. Load `\usepackage[orcid=<your iD>, file=citations.txt]{cvcitations}`.

Before sending your CV, open `citations.txt` and press **Refresh**.

## Commands

- `\cvcitations`, `\cvhindex`, `\cvitenindex`, `\cvpapers`: core record totals.
- `\cvindependentcitations`, `\cvcitingcountries`: citing papers by people who never co-authored with the researcher, and their countries.
- `\cvtoppapers`, `\cvfwci`: papers in the top 10% of their field, type and year, and average field-weighted citation impact (`n/a` below 1.00).
- `\cvcitationyear`, `\cvcitationsinyear`, `\cvcitationsdate`: year-in-review counts and count date.
- `\cvcitationline`, `\cvgrantline`: ready-to-use CV and grant biosketch summary lines, as plain text.

Every command expands to plain characters, also in PDF bookmarks. The package puts no link in your document. `\cvcitationspage`, which held an address of ours, is gone since 1.3.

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
- `cvcitations-example.txt`: cached figure file used to compile the documentation offline

It needs LaTeX of October 2020 or later with `l3keys2e` and works with pdfLaTeX, XeLaTeX and LuaLaTeX. Fetching uses `curl`.

## The file, and what is done with it

The figures arrive as plain lines such as `citations = 10,919` and `date = 23 Dec 2026`. The package reads them with `\ior_str_map_inline:Nn`, which never executes anything, and takes a line only if it is one of eleven known names with a number, a date or `n/a`. Everything else is skipped. `curl` is limited to https and to 10,000 bytes.

## What is sent

The package requests one file from `frontierresearch.co` containing only the ORCID iD in its address. Without `-shell-escape` it makes no network request. For papers in INSPIRE (high-energy physics), see Lawrence Lee's `inspirehep` package on CTAN.

## Licence

Copyright 2026 Frontier, hello@frontierresearch.co

This material is subject to the LaTeX Project Public License 1.3c or later: <https://www.latex-project.org/lppl.txt>. It has the status "maintained", and the current maintainer is Frontier.

Written with an AI coding assistant. Send bug reports and requests to hello@frontierresearch.co.
