# A software factory that improves itself

Draft of an article section for **Software Factory**, and the four figures that go with it.

The argument: the model is not the factory. The factory is everything around it — who may decide, who may write, who must check, and when to stop. The last part of that is a retro that audits the factory's own instructions and proposes fixes for the next run.

- [`article.md`](article.md) — the draft, including figure captions
- [`figures/`](figures) — each figure as SVG (source) and PNG (2× for publication)
- [`figures/build.mjs`](figures/build.mjs) — the generator for all four

## The figures

Nothing here was made with an image model. Each figure is a hand-written SVG: the printed parts are a mono typeface on an off-white sheet, and the annotations are a second, handwritten layer in pen — circles, ticks, margin notes, a stamp, and a repair loop drawn by hand.

That two-voice idea is the point. A diagram made by a single process has one voice, which is why so many of them read as generated. A printed protocol that someone has argued with in the margin reads as a document.

| Figure | File | What it shows |
|---|---|---|
| 1 | `fig-1-team.svg` | The roster: twelve agents by default, four on request, the orchestrator absent by design |
| 2 | `fig-2-pipeline.svg` | One run: parallel work either side of a published contract, gates, and the blocker loop back to its causal owner |
| 3 | `fig-3-ladder.svg` | The model ladder: agents map to tiers, and a step up is only earned |
| 4 | `fig-4-failures.svg` | Three incidents, the rule each produced, and the script that now enforces it |

## Rebuilding

The generator has no dependencies. It writes the four SVGs; a headless Chrome renders them to PNG at 2×.

```sh
node figures/build.mjs

CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$CHROME" --headless=new --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --default-background-color=FFFFFFFF \
  --window-size=1240,1120 \
  --screenshot="figures/fig-1-team.png" "file://$PWD/figures/fig-1-team.svg"
```

Sheet sizes: 1240×1120 (team), 1240×1320 (run), 1240×1180 (ladder), 1240×1180 (changelog).

## Notes on accuracy

- Model names and tier assignments are as of November 2026.
- The verification skill described near the end runs against a throwaway database and a local browser. It is evidence for one change and replaces no test, no review and no release gate.
- Jella, the product used as the worked example, is at [usejella.com](https://usejella.com/). The waitlist is open.

## Licence

Text and figures © 2026, all rights reserved until publication. `figures/build.mjs` is MIT.
