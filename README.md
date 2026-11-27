# news-image-20261127

[![make.fun · news-image-20261127](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/jokelord45/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/jokelord45/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261127)

A newspaper front page, "The Friday Globe", that sums up Friday 27 November 2026 in a single image. The masthead carries the date, and the stories are told in pictures with short headlines: the lead is the drone strike on Kuwait that killed two Italian workers; below it, the Thanksgiving storm that halted New York's 100th Macy's parade, Gukesh's marathon draw in Game 3 of the World Chess Championship, and the massive fire at a Bangkok oil refinery. A ticker strip along the foot adds four more stories — 10 killed in Gaza, UK net migration at its lowest since 1997, Kim Jong Un vowing more nuclear weapons, and Black Friday sales getting under way.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) validates the bundled `entry.png` — a complete PNG no larger than 1 MiB and 1024×1024 — then copies it to `$MAKEFUN_OUTPUT_DIR/entry.png` (or `output/entry.png` when the variable is unset) and re-checks the copied bytes, so two runs always produce identical output. No network access is used.

## License

MIT — see [LICENSE](LICENSE).
