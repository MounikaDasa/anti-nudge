# Anti-Nudge Shop (demo)

**Live demo:** https://mounikadasa.github.io/anti-nudge/

A demonstration online store that shows what shopping looks like when the interface is designed to **support your decisions instead of steering them**. It illustrates the ideas of my *CGS402A, Applied Cognitive Science* project at IIT Kanpur, which explored ethical design and user well-being. It is a front-end demo only: the products, prices and orders are fictional.

## What it shows

| Feature | What it does | Bias it respects |
| --- | --- | --- |
| **Honest price history** | Every product has a 90-day price chart with the lowest, average, highest and today's price, plus a plain-language verdict. No made-up "was" prices. | Anchoring |
| **Payment pockets** | Four monthly budget pockets (Essentials, Learning, Fun, Gifts) with editable limits. The cart shows the live effect on each pocket, without scolding. | Mental accounting |
| **Cooling-off checkout** | All costs are visible before the final step. "Confirm purchase" and "Save for 24 hours" are equally easy, and nothing is pre-ticked. | Impulsivity, framing, drip pricing |
| **Typical-store switch** | A toggle that adds the common dark patterns back (fake scarcity, social pressure, inflated prices, countdown timers, pre-ticked add-ons, confirmshaming), highlighted so you can see what was removed. | Scarcity heuristic, social proof |
| **Design principles** | Six cards that pair each design choice with the cognitive science behind it. | |

## Tech

- Plain **HTML, CSS and JavaScript** in a single file (`index.html`). No frameworks, build step or dependencies.
- Price history is generated in the browser and drawn as inline SVG.
- Light and dark mode, keyboard-friendly controls, ARIA labels and reduced-motion support.
- Nothing is stored or sent anywhere.

## Run it locally

Open `index.html` in a browser. Or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Limitations and ideas

- No backend, accounts, payments or saved data. Pocket changes reset on reload.
- Ideas: persist pockets with `localStorage`, add an "ethics score" that counts which nudges a page avoids, add a one-question reflection step at checkout.

## Author

**Mounika Dasa** · [Portfolio](https://mounikadasa.github.io/) · [LinkedIn](https://www.linkedin.com/in/mounika-dasa-50aa9315b/) · [GitHub](https://github.com/MounikaDasa)
