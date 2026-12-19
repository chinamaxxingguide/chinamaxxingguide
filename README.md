# Chinamaxxing Guide

English guides to places, myths, roads and old arguments — each one built from primary sources rather than from other guides. Five separate sites, one subject each.

## The sites

- **[Chinamaxxing Guide](https://chinamaxxingguide.com/)** — Travel China through 99 named lives: the cities they lived in and the calendar they kept. A free 12-question Traveler Test, a 60-city atlas, Du Fu in exile, Su Shi on the southern road, Xuanzang's route west.
- **[World Myth Atlas](https://worldmythguide.com/)** — Twelve traditions, 108 figures, 132 sanctuaries. Myth read as landscape: what still stands at Delphi, what the Nile did at Philae. Free identity test at [/myth/](https://worldmythguide.com/myth/).
- **[Ancient Philosophy Path](https://ancientphilosophypath.com/)** — Free philosophy tests: eighteen situations, six scores, one of twenty-four ancient thinkers. The full result is on the page, no email. Plus five city walks for the schools that were taught in those streets.
- **[Ancient Paths Guide](https://ancientpathsguide.com/)** — Deep travel on old roads: 10 routes, 91 places, five continents. Printable station packs of 34–44 pages, and one book about the road itself.
- **[Pianyu](https://pianyubook.com/)** — Photos and voice notes turned into a keepsake photo book, a chronicle or a life story. A printable PDF you own; the photos stay in your browser.

## The repositories

Each repository here is the project page for one site: a single static page, served by GitHub Pages, that summarises the project and links back to the site. No build step, no tracking, no framework — so the page loads on a bad connection and can be read by anything that fetches HTML.

- [chinamaxxing-guide](https://github.com/chinamaxxingguide/chinamaxxing-guide) → https://chinamaxxingguide.github.io/chinamaxxing-guide/
- [worldmythguide](https://github.com/chinamaxxingguide/worldmythguide) → https://chinamaxxingguide.github.io/worldmythguide/
- [ancientphilosophypath](https://github.com/chinamaxxingguide/ancientphilosophypath) → https://chinamaxxingguide.github.io/ancientphilosophypath/
- [ancientpathsguide](https://github.com/chinamaxxingguide/ancientpathsguide) → https://chinamaxxingguide.github.io/ancientpathsguide/
- [pianyubook](https://github.com/chinamaxxingguide/pianyubook) → https://chinamaxxingguide.github.io/pianyubook/

## Open data

Not project pages — the data itself, published so the tests and the routes can be checked, cited and reused. Each has a frozen `v1.0.0` release to cite and a checker that re-derives the published numbers.

- [world-myth-axes](https://github.com/chinamaxxingguide/world-myth-axes) — six-axis placement for all 200 myth types, the weights, a reference scorer (`score.mjs`) and a checker (`verify.mjs`). 
- [chinese-zodiac-calendar](https://github.com/chinamaxxingguide/chinese-zodiac-calendar) — Lunar New Year dates 1930–2031, sexagenary year names, animal and element, as JSON and CSV, with the script that recomputes them.
- [ancient-thinkers-axes](https://github.com/chinamaxxingguide/ancient-thinkers-axes) — 32 ancient thinkers scored on the same six axes (24 are the ones the public test draws on), with archetypes, behavioural signals and sourced quotations, plus a reference matcher.
- [ancient-paths-stages](https://github.com/chinamaxxingguide/ancient-paths-stages) — 11 historical routes, 100 stages: distance, ascent, grade, overnight stop and season, in two schemas kept deliberately apart.

Code MIT, data CC BY 4.0.

## How the work is done

Every claim about a place is tied to a place you can stand in, and every claim about a person or a tradition is traced to a named source. Where the record is thin, the page says so instead of filling the gap. Prices and opening hours are given as dated ranges, because they move.

Contact: hi@chinamaxxingguide.com
