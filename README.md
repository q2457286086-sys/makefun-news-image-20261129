[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/q2457286086-sys/makefun-news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/q2457286086-sys/makefun-news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129)

# The World Today — Sunday 29 November 2026

A one-page newspaper front page summing up the world's news of
Sunday 29 November 2026. The lead story is the US strike on a vessel
Washington says was running Iran's oil blockade, raising the stakes
for Gulf shipping. The page also covers Netanyahu's unity talks with
rival Gadi Eisenkot in Jerusalem, Taiwan's local elections with the
Taipei mayor re-elected, Labor's crushing defeat in a key Australian
state vote, and Saturday's magnitude 5.0 Los Angeles quake — dated as
Saturday, as it happened — plus an IN BRIEF band: Russia–Ukraine
energy strikes, a cargo ship seized off Yemen, a helicopter crash in
Peru, a building collapse in Pakistan, Ethiopia–Tigray fighting,
migrant deaths off the Canary Islands, Macy's 100th parade marching
after its first postponement, and Brentford's 4–0 win at Manchester
United.

All headlines were checked against reports dated 29 November 2026.
Events from Saturday are dated as Saturday on the page.

## How it works

`build_frontpage.py` (Python 3, Pillow) composes `entry.png`
(1024×1024) from the photorealistic hero photograph `hero.png`:
masthead, lead headline, hero photo with caption, deck, four
secondary stories in two columns, an IN BRIEF band, and a footer.
`main.ts` (Node 22) copies `entry.png` to `$MAKEFUN_OUTPUT_DIR`
(default `/output/entry.png`). The program runs offline and is
deterministic — the same bytes every run.
