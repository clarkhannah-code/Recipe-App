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

## Beyond the plan

Two additions that aren't in PLANNING.md.

### Inspiration (the Ideas tab)

A place for food you've seen but haven't worked up yet — article screenshots
and the notes you type on your phone. An idea holds screenshots, a free-text
note, an optional link, tags, and a short "to buy" list.

Screenshots come in three ways: drag onto the intake bar, paste with
⌘V/Ctrl+V, or the file picker (on a phone that offers the camera roll).
Each is downscaled to 1500px for legibility and given a 420px thumbnail.

Ideas connect to planning at three points:

- They sit in the planner's recipe box and drag onto day slots like recipes.
- Their "to buy" lines flow into the shopping list when the week is built.
- **Make it a recipe** promotes an idea into a full recipe, carrying the
  screenshot, title, tags and shopping notes across. The idea is kept.

**No OCR.** A published page has no model access, and the CSP blocks
external libraries, so nothing reads the text out of a screenshot. The
picture is stored and shown; the title, note and "to buy" lines are typed by
you. That's the honest bridge — the alternative would be a button that
silently does nothing useful.

### Kitchen (the inventory tab)

Fridge, freezer and pantry side by side, each with its own quick-add row.
Items carry a quantity, unit and optional use-by date; anything due within
three days is flagged, and anything overdue is flagged harder. Clicking an
item edits it, including moving it between locations.

It's wired into the rest of the app:

- Shopping list rows show what you already have and where, with a **Hide what
  I have** toggle.
- **Put away** takes the items you ticked off while shopping and files them
  into the kitchen, guessing fridge/freezer/pantry from the name, then clears
  them off the list.
- Recipe detail counts how many ingredients you already have and marks them.

Matching is on exact normalized names (case and spacing only), the same rule
the shopping list merge uses. "Tomatoes" won't match "tomato" — predictable
beats clever, and a global ingredient catalog is where that gets fixed
properly (already noted as a v2 item in the plan).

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
idea    { id, title, note, link, tags[], images[], jots[{ name, qty, unit }],
          created }
entry   { id, kind: recipe|idea, refId, date (YYYY-MM-DD), slot, servings|null }
item    { id, name, qty, unit, checked, source: generated|manual, from[] }
stock   { id, name, qty, unit, loc: fridge|freezer|pantry, useBy, added }
```

Ingredients are per-recipe rather than a global catalog, as the plan
specifies. That keeps merging to exact name + unit matches: `2 clove garlic`
and `3 clove garlic` combine, `200 g tomatoes` and `1 can tomatoes` stay on
separate lines. A global ingredient table with unit conversion is the v2
refactor already noted in the plan.

### Where the pixels go

Documents live in `localStorage`, but images don't — a handful of article
screenshots would blow its ~5 MB quota. Photos and screenshots go to
**IndexedDB** keyed by id, and the documents hold `img:<key>` references.
Everything is read into memory once at boot so rendering stays synchronous.

If IndexedDB is unavailable (some embedded contexts block it), the store
falls back to keeping data URIs in the main document — which works, and
fills up faster. This path is covered by a test.

Loading an older save migrates it in place: plan entries gain `kind`/`refId`,
and `ideas`/`inventory` are added empty.

## Verified

Driven in headless Chromium over HTTP (IndexedDB needs a real origin) —
**64 checks** across two suites, no console errors.

The v1 suite (25) covers search and tag filtering, the serving scaler,
drag-and-drop assignment and moves, ingredient merging, tick/rebuild
behavior, editor round-trip, persistence, input escaping, and layout
overflow at desktop and mobile widths.

The second suite (39) covers screenshot upload and storage (asserting pixels
land in IndexedDB and *not* as base64 in the document), survival across
reload, the lightbox, idea→plan→shopping-list flow, promote-to-recipe,
inventory CRUD and moves between locations, use-by flags, the have/hide
integrations, put-away, migration from a v1 save, and that five tabs fit on
a 390px phone. A separate run boots with IndexedDB forcibly blocked to
exercise the fallback.

## Next, if this becomes the real thing

Milestone 0 from the plan, in the order that matters: put the data model
behind an API, add accounts, then move `localStorage` reads to fetches. The
generation logic in `generate()` ports to a server service almost as-is —
it's already a pure function of entries plus recipes.
