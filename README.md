# Recipes

Live at https://gmpadmavakya.github.io/recipes/

All recipes live in `recipes.json`. Add a recipe by appending an object:

- `slug`, `title`, `tagline`, `servings` (default yield), `servingLabel` (e.g. "pav"), `time`, `tags`, `notes`
- `ingredients`: `{ id, name, short, qty, unit, density }`
  - `unit`: `g` or `ml` (converted for US), `pc` for counts, or any text unit (tsp, pinch) shown as written
  - `density` (g per ml) lets grams show as cups/tbsp/tsp in US mode
- `steps`: `{ title, text, timer }` (timer in seconds). `text` can be a string or a list of strings (shown as sub-bullets). Inline tokens in `text`:
  - `{i:id}` scaled ingredient amount + short name
  - `{n:12}` scaled count, `{w:65}` fixed weight, `{v:240}` fixed volume, `{t:180}` oven temp in °C
- `map` (optional) shows a Map view: ingredients as rows, steps as colored boxes spanning the rows they use, joined by arrows.
  - `prep`: one box across the top. `rows`: ingredient ids in order. `cols`: columns of step boxes.
  - Box: `{ id, kind, title, text, tip, rows: [first, last], w, timer, n }`. `kind` is `prep`, `wet`, `dry`, `combine`, `oven` or `cool` (sets the color). `n` is the matching step index so map and list timers stay in sync.
  - Each box's rows must be contiguous, so order `rows` to keep each step's ingredients together.
- `tips` (optional) shows a Tips for success section: a list of `{ title, items: [[label, text], ...] }` groups.
