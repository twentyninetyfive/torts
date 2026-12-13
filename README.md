# Torts practice

Multiple-choice practice questions for Torts: midterm (intentional torts, negligence duty and breach), final (causation onward), or both, with Easy / Hard / Extra hard filters, an optional timer, and explanations after each answer.

AI generated based off course material, use at own risk.

It's a static site with no build step, served by a Cloudflare Worker (`wrangler.jsonc`) that redeploys on every push to `main`.

## Files

- `index.html` – the page (layout, styles, quiz logic)
- `questions.js` – the question bank (`Q`), shared sets of facts (`SCEN`), sources per topic: slides and Underwood pages (`SRC`), and the Topics picker's categories, which follow the Outline's headings (`CATS`)
- `questions2.js` – Set 2: 153 more questions in the same format, tagged `s:2`. The Question set picker (Set 1 / Set 2 / Both) filters rounds; Missed and Flagged span both sets, and each set has its own trophies
- `img/` – portraits of Justice Benjamin Cardozer and Anita Abogada, Esq. (`cardozer-happy|stern-open|closed.webp`, `anita-happy|stern-open|closed.webp`)

## Anita chibi

The hint nudge (after 90 seconds on a question) looks for `img/anita-chibi.webp`. Until that file exists it shows a small cropped portrait instead.

## Adding or editing a question

Add a line to `Q` in `questions.js`:

```js
{"t":"Proximate cause","q":"Question text","o":["Option A","Option B","Option C","Option D"],"a":1,"e":"Why B is right.","x":["Why A is wrong","","Why C is wrong","Why D is wrong"],"d":"hard","m":"fin"},
```

- `t`: topic (used in the results breakdown)
- `a`: the correct option, counting from 0
- `x`: optional, one note per option, `""` for the correct one
- `d`: `easy`, `hard` or `xhard`; `m`: `mid` (midterm) or `fin` (final)
- `g`: optional; questions sharing a `g` show the facts from `SCEN[g]` above them and stay together
- `c`: optional; puts the question in a different Topics category than its `t` would (see `CATS`)
- `k`: `1` keeps the options in their written order (use it when the explanation names options by letter); otherwise options are shuffled each round
- Keep the correct answer from being the longest option, and spread the correct letter around.

## Saving and trophies

Everything (missed, flagged, trophies, topic picks, the round in progress) lives in the browser's localStorage. **Trophies & saving** on the page packs it into a compressed `#save=` link people can email to themselves and open on another device. Trophies: silver for 80%+ and gold for 100% on a topic (needs at least 5 of its questions in a round, or all of them for small topics) or a top-level group (at least 10).
