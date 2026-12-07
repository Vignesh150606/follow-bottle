# Follow the Bottle

**Where does a single-use plastic bottle really go?** A scroll-driven, paper-cut journey of one bottle from the shop to the street, and then to the drain, river and sea, or to a bin, a refill point and a second life. Built for students and urban households in India.

**Live site:** https://follow-bottle.vercel.app

Made for **Earth Day**, **World Environment Day** and **National Pollution Control Day**, for the *SSN YRC Mega Online Activity 2026: Website Development*.

![Hero](docs/hero.jpg)

## What you get

| | |
|---|---|
| **The journey** | One bottle follows an SVG path as you scroll, with parallax paper layers. The first time through, it gets dropped. At the end you can change that decision: Bin it, Refuse it, Refill it or Drop it, and watch each route play out. |
| **My Week of Plastic** | Five sliders (bottles, bags, takeaway containers, sachets, cups). Your numbers are multiplied by 52, nothing more. Then it suggests realistic swaps from your own numbers. |
| **Five actions** | Practical things to do this week. The page ends on hope, not doom. |
| **Sources** | Every fact carries a source tag that links to the Sources list. |

| The journey | The ending, with choices |
|---|---|
| ![Journey](docs/journey-shop.jpg) | ![Sea](docs/journey-sea.jpg) |

![My Week of Plastic](docs/calculator.jpg)

## Run it

Open `index.html` by double-click. It is a single file with inline CSS and JS: no build step, no dependencies, no network needed (works from `file://`).

To serve it locally instead:

```powershell
python -m http.server 8000
```

Then visit http://localhost:8000.

## Built to work for everyone

- Works on phone and laptop: no horizontal scroll at 375 px, 44 px tap targets, `dvh` units.
- Keyboard operable. Back and Next buttons replace scrolling.
- `prefers-reduced-motion` shows the story as still illustrated cards. There is also a toggle for anyone who prefers cards.
- Animation pauses when the tab is hidden.
- Original SVG art only: no 3D, no stock photos, no Red Cross emblem.

## How it works

- The scene is one sticky full-screen SVG. A single `<path>` per route carries the bottle, and `getPointAtLength` is driven by scroll progress.
- Stages are anchored to points on the path, so each stage gets an equal share of scrolling and the caption always matches the bottle.
- The camera follows the bottle through the SVG `viewBox`, and far and mid layers move at different speeds for parallax.
- The paper look comes from offset shadow shapes and a subtle `feTurbulence` grain.

## Sources

Facts on the page are short plain-words summaries of:

- UNEP: plastic pollution
- MoEFCC: Plastic Waste Management Rules and amendments
- CPCB: plastic packaging EPR guidance
- Meijer et al. (2021), *Science Advances*
- Geyer, Jambeck and Law (2017), *Science Advances*

Full links are in the Sources section of the site.

## Files

```
index.html     the whole site
docs/          screenshots used in this README
submission.txt email draft for the YRC Tech Team
```

---

*Educational awareness only.* Built by Vignesh, SSN College of Engineering, for SSN YRC Mega Online Activity 2026.
