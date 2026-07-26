# Recipe & Meal Planning App — Planning Document

## 1. Overview

A web app that lets users store and organize recipes, build weekly meal
plans, and generate shopping lists from those plans. The goal is a small,
usable v1 that solves the "what's for dinner and what do I need to buy"
problem, with room to grow into recipe discovery and sharing later.

## 2. Goals & Non-Goals

**Goals (v1)**
- Users can create, edit, and browse their own recipes.
- Users can schedule recipes onto a weekly/monthly calendar (meal plan).
- Users can generate a consolidated shopping list from a date range of
  planned meals.
- Basic account system so data is private per user.

**Non-goals (v1)**
- Social features (following, public profiles, comments).
- Nutrition/calorie tracking.
- Recipe import via URL scraping.
- Native mobile apps (responsive web only).

These are natural v2+ candidates, listed again in the roadmap.

## 3. Target Users & Core User Stories

- As a user, I want to save a recipe with ingredients and steps so I don't
  lose it.
- As a user, I want to search/filter my recipes by title, tag, or
  ingredient.
- As a user, I want to drag a recipe onto a day in a calendar to plan meals
  for the week.
- As a user, I want to see a shopping list that combines ingredients across
  all meals planned for a date range, with duplicate ingredients merged.
- As a user, I want to check off items on the shopping list while I shop.
- As a user, I want to scale a recipe's servings and have ingredient
  quantities adjust automatically.

## 4. Feature Scope (v1)

1. **Auth** — email/password sign up & login, session-based auth.
2. **Recipes**
   - CRUD: title, description, servings, prep/cook time, tags,
     ingredients (name, quantity, unit), steps, optional photo.
   - List/grid view with search and tag filter.
   - Recipe detail view with serving-size scaler.
3. **Meal Plan**
   - Weekly calendar view (7-day grid, breakfast/lunch/dinner slots or a
     single "meal" slot per day for simplicity in v1).
   - Assign a recipe to a date + slot; remove/move assignments.
4. **Shopping List**
   - Generate from a selected date range of the meal plan.
   - Merge duplicate ingredients (same name + compatible unit).
   - Check-off / clear-checked, manual add-item.
5. **Settings**
   - Basic profile (name, email), sign out, delete account.

## 5. Proposed Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | React + TypeScript, Vite | Fast dev loop, typed, widely known |
| Styling | Tailwind CSS | Quick to build consistent UI |
| Backend | Node.js + Express (or Next.js API routes if using Next) | JS/TS end-to-end, simple deploy |
| Database | PostgreSQL | Relational fit for recipes/ingredients/plans; free tiers widely available |
| ORM | Prisma | Type-safe queries, easy migrations |
| Auth | Session cookies via `lucia`/`next-auth`, or simple JWT | Keep v1 simple, avoid rolling own crypto |
| Hosting | Vercel/Render/Railway (app) + managed Postgres (Neon/Supabase) | Low-ops for a small app |
| Image storage | S3-compatible bucket (or Supabase Storage) | Recipe photos |

Open to adjusting this once we know team familiarity/preferences — flagged
in Open Questions below.

## 6. Data Model (initial draft)

```
User
  id, email, password_hash, name, created_at

Recipe
  id, user_id (FK), title, description, servings,
  prep_minutes, cook_minutes, photo_url, created_at, updated_at

Tag
  id, name

RecipeTag (join table)
  recipe_id, tag_id

Ingredient (per recipe, not a global catalog in v1)
  id, recipe_id (FK), name, quantity, unit, sort_order

Step
  id, recipe_id (FK), sort_order, instruction

MealPlanEntry
  id, user_id (FK), recipe_id (FK), date, slot (breakfast/lunch/dinner/other)

ShoppingListItem
  id, user_id (FK), name, quantity, unit, is_checked,
  source (generated | manual), created_at
```

Notes:
- Ingredients live per-recipe (no shared ingredient catalog) to keep v1
  simple; a global ingredient table is a good v2 refactor for better
  shopping-list merging and unit normalization.
- Shopping list is a persisted, editable snapshot generated from meal plan
  entries rather than computed live, so users can check items off and add
  extras.

## 7. High-Level Architecture

- Single-page React app talking to a REST (or tRPC) API.
- API layers: routes → controllers → service functions → Prisma → Postgres.
- Auth middleware protects all `/api/*` routes except `/api/auth/*`.
- Shopping list generation is a server-side service that:
  1. Pulls all `MealPlanEntry` rows in the date range for the user.
  2. Joins to `Recipe.Ingredient`, scaling quantities by
     `plan_servings / recipe.servings` if we support per-entry serving
     overrides.
  3. Normalizes/merges ingredients by name + unit.
  4. Writes results as `ShoppingListItem` rows (replacing or appending,
     TBD — see Open Questions).

## 8. API Sketch

```
POST   /api/auth/signup
POST   /api/auth/login
POST   /api/auth/logout

GET    /api/recipes            ?q=&tag=
POST   /api/recipes
GET    /api/recipes/:id
PUT    /api/recipes/:id
DELETE /api/recipes/:id

GET    /api/meal-plan          ?start=&end=
POST   /api/meal-plan          { recipe_id, date, slot }
DELETE /api/meal-plan/:id

POST   /api/shopping-list/generate   { start, end }
GET    /api/shopping-list
PATCH  /api/shopping-list/:id        { is_checked }
POST   /api/shopping-list            (manual add)
DELETE /api/shopping-list/:id
```

## 9. Milestones / Roadmap

**Milestone 0 — Project setup**
- Repo scaffolding, CI, lint/format config, base deploy pipeline.

**Milestone 1 — Auth + Recipes CRUD**
- Sign up/login, create/edit/delete/view recipes, recipe list with search.

**Milestone 2 — Meal Plan**
- Weekly calendar, assign/remove recipes to dates.

**Milestone 3 — Shopping List**
- Generate from date range, merge duplicates, check-off UI.

**Milestone 4 — Polish**
- Serving-size scaling, recipe photos, empty/loading/error states,
  responsive/mobile pass.

**v2+ Ideas (not scoped yet)**
- Recipe import from URL.
- Shared/collaborative meal plans (households).
- Public recipe sharing / discovery.
- Nutrition info per recipe.
- Global ingredient catalog with unit conversion.
- Recurring meal plan templates ("repeat last week").

## 10. Open Questions

- Next.js (one deployable) vs. separate React SPA + Express API — depends
  on hosting preference and whether SSR/SEO matters (probably not for a
  private app).
- Should shopping list regenerate destructively or merge with an existing
  in-progress list?
- Do we need multiple meal slots per day in v1, or is one entry per day
  enough to start?
- Any target launch date or is this exploratory?

## 11. Success Criteria for v1

- A user can go from "empty account" to "shopping list for next week" in
  under 5 minutes without instructions.
- No data loss/corruption on recipe edits or plan changes.
- Works well on both desktop and mobile browsers.
