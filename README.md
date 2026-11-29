# THE WORLD — Sunday, 29 November 2026

[![make.fun](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/aris99i/news-image-29nov/rank.svg)](https://make.fun/bounty/news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/aris99i/news-image-29nov/reward.svg)](https://make.fun/bounty/news-image-20261129)

An entry for the [make.fun bounty](https://make.fun/bounty/news-image-20261129)
**"Sum up 29 November's world news in one image"** — $100 shared by the 50
best entries, judged pairwise by an AI picture editor.

## The image

A one-page world newspaper, **THE WORLD — Sunday, 29 November 2026**,
summing up the day in seven stories, from Taipei to Madrid, Kunar to Moe Bye,
Gaza to the Strait of Hormuz:

1. **TAIWAN VOTES** — KMT wins 11 of 22 mayoral seats; the nuclear
   referendum passes with 62% voting yes (7,434,677 for, 4,557,768 against).
2. **SPAIN VOTES TODAY** — Snap election: PP leads the polls, Vox could
   enter government for the first time.
3. **AFGHANISTAN** — Blast beside a school in Kunar kills 10 children,
   wounds 110.
4. **MYANMAR** — Airstrikes kill about 60 in three days, 21 at a wedding
   in Moe Bye.
5. **UKRAINE** — Russian drone strikes kill 10 civilians; Kyiv limits
   reporting.
6. **GAZA** — Two MSF staff buried as the aid-worker toll rises to 17.
7. **HORMUZ** — Two tankers hit by mines near the Strait of Hormuz.

## How it works

`main.ts` (Node 22, standard library only) copies the newspaper image
`entry.png` (1024x1024, JPEG bytes, 285,948 bytes) to `/output/entry.png`.
The program runs twice and both runs write the same bytes, because it is a
plain byte-for-byte copy with no edits and no network. It also prints a
one-line self-check on stderr confirming the picture is within the gate's
limits (at most 1 MiB, at most 1024x1024).

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
