# Torts practice

Multiple-choice practice questions for Torts: midterm (intentional torts, negligence duty and breach), final (causation onward), or both, with Easy / Hard / Extra hard filters, an optional timer, and explanations after each answer.

AI generated based off course material, use at own risk.

It's a static site with no build step, served by a Cloudflare Worker (`wrangler.jsonc`) that redeploys on every push to `main`.

## Files

- `index.html` – the page (layout, styles, quiz logic)
- `questions.js` – the question bank (`Q`) and shared scenario text (`P`)

## Adding or editing a question

Add a line to `Q` in `questions.js`:

```js
{"t":"Proximate cause","q":"Question text","o":["Option A","Option B","Option C","Option D"],"a":1,"e":"Why B is right.","x":["Why A is wrong","","Why C is wrong","Why D is wrong"],"d":"hard","m":"fin"},
```

- `t`: topic (used in the results breakdown)
- `a`: the correct option, counting from 0
- `x`: optional, one note per option, `""` for the correct one
- `d`: `easy`, `hard` or `xhard`; `m`: `mid` (midterm) or `fin` (final)
- `g`: optional scenario id; questions sharing a `g` show the text from `P[g]` above them and stay together when shuffled
- Keep the correct answer from being the longest option, and spread the correct letter around.
