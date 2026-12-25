# cvcitations

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25639259.svg)](https://doi.org/10.5281/zenodo.25639259)

Your citation count and h-index in a LaTeX CV, kept current by your ORCID iD.

```latex
\usepackage{hyperref}
\usepackage[orcid=0000-0003-2925-5413]{cvcitations}
...
Cited \cvcitations{} times, h-index \cvhindex{} (OpenAlex, \cvcitationsdate{}).
```

No Google Scholar script, no API key, no account. The figures are counted from [OpenAlex](https://openalex.org), an open catalogue of scholarly work, for every field.

## At home, with TeX Live or MiKTeX

Compile once with `-shell-escape`:

```sh
pdflatex -shell-escape cv.tex
```

The package fetches one small file, `cvcitations-<your iD>.tex`, and keeps it beside your CV. From then on the CV compiles anywhere, offline too. With `-shell-escape` the file is fetched again once it is a week old. If the fetch fails, the last figures stay.

An iD nobody asked for before is counted within a minute or two. Until then `??` stands in the text.

## On Overleaf

Overleaf does not let a document fetch anything, so give it the file:

1. **New File**, then **From External URL**.
2. Address: `https://frontierresearch.co/api/figure/<your iD>.tex`, file name: `citations.tex`.
3. `\usepackage[orcid=<your iD>, file=citations.tex]{cvcitations}`, with `cvcitations.sty` in the project. Or leave the package out and write `\input{citations}` in the preamble: the commands are the same.

Before you send your CV, open `citations.tex` and press **Refresh**.

[Open the working example in Overleaf](https://www.overleaf.com/docs?snip_uri[]=https://raw.githubusercontent.com/founden-bot/cvcitations/main/cvcitations.tex&snip_uri[]=https://raw.githubusercontent.com/founden-bot/cvcitations/main/cvcitations.sty&snip_uri[]=https://raw.githubusercontent.com/founden-bot/cvcitations/main/cvcitations-example.tex&snip_name[]=cvcitations.tex&snip_name[]=cvcitations.sty&snip_name[]=cvcitations-example.tex&main_document=cvcitations.tex).

## Commands

| Command | What it prints |
| --- | --- |
| `\cvcitations` | Citations of the papers counted |
| `\cvhindex` | h-index |
| `\cvitenindex` | i10-index |
| `\cvpapers` | Papers counted |
| `\cvindependentcitations` | Citing papers by people who never wrote one of the papers with you |
| `\cvcitingcountries` | Countries those papers come from |
| `\cvcitationyear`, `\cvcitationsinyear` | The year in review, and the citations received in it |
| `\cvcitationsdate` | The day it was counted |
| `\cvcitationline` | The whole line, linked to the page that says how each figure was counted |
| `\cvcitationspage` | The address of that page |

## Options

| Option | |
| --- | --- |
| `orcid` | Your iD, or its orcid.org address |
| `list` | `orcid`: the papers on your ORCID record. `all`: every paper OpenAlex lists for you. Without it, your ORCID record is used, or all papers where that record is empty |
| `file` | The file the figures are kept in |
| `fetch` | `auto` (default), `always` or `never` |
| `maxage` | Days until the file is fetched again, 7 by default |

## What it counts, and what it sends

The number is usually somewhat lower than Google Scholar's, which also counts theses, slides and other documents. If a paper is missing, add it to your ORCID record and the next weekly count follows.

The package asks `frontierresearch.co` for that one file. The request carries your ORCID iD in its address and nothing else about you or your document. Without `-shell-escape` it asks for nothing. The figures are counted and served free by [Frontier](https://frontierresearch.co). For a homepage, a GitHub profile or Google Sites, see [citation-badge](https://github.com/founden-bot/citation-badge).

Physicists whose papers are in INSPIRE will find citation counts per paper in Lawrence Lee's [inspirehep](https://ctan.org/pkg/inspirehep) package.

## Requirements and license

LaTeX of October 2020 or later, with pdfLaTeX, XeLaTeX or LuaLaTeX, and `l3keys2e`. Fetching uses `curl`, which is part of macOS, most Linux systems and Windows 10 and later.

Copyright 2026 O-mega Enterprise, Inc. (Frontier). This work may be distributed and/or modified under the conditions of the [LaTeX Project Public License](https://www.latex-project.org/lppl.txt), version 1.3c or later. It has the maintenance status "maintained"; the current maintainer is Frontier.
