# Mise — recipe & meal planning app

A working v1 of the app described in [PLANNING.md](PLANNING.md), built as a
single self-contained page: [`app.html`](app.html).

## What's here

`app.html` is the whole app — markup, styles and logic in one file, no build
step and no dependencies. Open it in a browser, or publish it as an artifact.
Data lives in `localStorage` under the key `mise.v1`.

## Feature scope (§4 of the plan)

| Plan item | Status |
|---|---|
| Recipes CRUD — title, description, servings, times, tags, ingredients, steps, photo | Done |
| Recipe list/grid with search and tag filter | Done — search covers title, description and ingredient names |
| Recipe detail with serving-size scaler | Done — quantities rescale live, rendered as fractions (`1½`, `⅔`) |
| Weekly calendar, breakfast/lunch/dinner slots | Done — 7×3 grid with week navigation |
| Assign / move / remove meals | Done — drag-and-drop, plus a tap-to-pick fallback for touch |
| Per-entry serving overrides | Done — each planned meal has its own servings count |
| Shopping list generated from a date range | Done |
| Merge duplicate ingredients | Done — merged on normalized name + unit, scaled by each meal's servings |
| Check off, clear checked, manual add | Done |
| Auth / accounts | **Not built** — see below |

## Deviations from the plan, and why

**No backend, no Postgres, no Prisma.** The plan calls for React + Express +
Postgres. This is a single page with `localStorage` instead, which is what
"leave it as an artifact" allows. Everything above is real working behavior,
so the data model and the shopping-list merge logic are proven — but they run
in the browser, and the data is per-browser, not per-user.

**No auth.** §4.1 asks for email/password accounts. A page with no server
can't keep anything private, so a login screen here would imply protection
that doesn't exist. It's omitted rather than faked. Real accounts arrive with
a backend.

Two open questions from §10 are answered by this build, and are easy to
change:

- **Multiple meal slots per day?** Yes — breakfast, lunch and dinner. The grid
  had room and the slot is one field on the entry.
- **Destructive regenerate, or merge?** Merge. Rebuilding replaces the items
  that came from the plan, keeps anything added by hand, and preserves which
  items were already ticked off.

## Data model

Mirrors §6 of the plan, minus the join tables a relational store needs:

```
recipe  { id, title, description, servings, prep, cook, tags[], photo,
          ingredients[{ name, qty, unit }], steps[], created }
entry   { id, recipeId, date (YYYY-MM-DD), slot, servings|null }
item    { id, name, qty, unit, checked, source: generated|manual, from[] }
```

Ingredients are per-recipe rather than a global catalog, as the plan
specifies. That keeps merging to exact name + unit matches: `2 clove garlic`
and `3 clove garlic` combine, `200 g tomatoes` and `1 can tomatoes` stay on
separate lines. A global ingredient table with unit conversion is the v2
refactor already noted in the plan.

Photos are downscaled to 720px and stored as data URIs, so they survive a
reload without needing object storage.

## Verified

Driven in headless Chromium — 25 checks covering search and tag filtering,
the serving scaler, drag-and-drop assignment and moves, ingredient merging,
tick/rebuild behavior, editor round-trip, persistence across reload, input
escaping, and layout overflow at desktop and mobile widths.

## Next, if this becomes the real thing

Milestone 0 from the plan, in the order that matters: put the data model
behind an API, add accounts, then move `localStorage` reads to fetches. The
generation logic in `generate()` ports to a server service almost as-is —
it's already a pure function of entries plus recipes.
