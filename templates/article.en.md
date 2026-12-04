---
id: LN-NNNN                       # same id as the Chinese version; file articles/YYYY/MM/LN-NNNN-slug.en.md
title: One line saying what we found  # at most 70 characters
subtitle: The line under the title, with the setup, the baseline and the key numbers  # optional, at most 160 characters, longer than the title
date: YYYY-MM-DD                  # publication date, matching the YYYY/MM folder
updated: YYYY-MM-DD               # date of the last change
type: 测量                        # all fields except lang, title, subtitle and summary are identical to the zh version
category: model-testing           # model-engineering / model-testing
confidence: 已证实
topics: [Engine performance]    # English values, listed in README.en.md
models: []
hardware: M3 Ultra 256 GB         # chip and memory only; a list for several machines; cloud for cloud APIs only
sources: []                       # public https links only
supersedes: []
datasets: []
# cover: ../../../assets/LN-NNNN/cover.webp  # optional: 16:9 card image for lists, no title text on it
# hero: ../../../assets/LN-NNNN/hero.webp    # optional: image at the top of the article; falls back to cover
# og: ../../../assets/LN-NNNN/og.png         # optional: 1200x630 share image; falls back to cover
lang: en
summary: One-sentence summary
---

## Conclusions

- At most three, each with its key number.

## Data

| Case | Before | After |
|---|---|---|
| Example | 0 | 0 |

Data files go in `data/LN-NNNN/` and are shared by both languages. Images go in `assets/LN-NNNN/` and are referenced from the body with Markdown image syntax and a relative path (`../../../assets/LN-NNNN/name` from the article); an English-only image uses the same name with an `-en` suffix. Numbers in tables must be identical to the Chinese version (the check compares them one by one).

## Method

Hardware, software versions, models, test sets, number of runs, how scores are computed.

## Reproduce

Steps a reader can follow: what to install, what to download, which commands to run.

## Limitations

Number of runs, machines, cases not covered.

## Changelog

- YYYY-MM-DD: first version.
