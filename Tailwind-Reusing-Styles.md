# Reusing Styles: @apply, Components & Extraction

> **Section 3 · Chapter 4**

The honest downside of utilities is repetition: paste the same 10-class button five times and a change means editing five places. This chapter covers the three ways to reuse styles — and, importantly, **which to prefer**.

## Option 1 (best): extract a component / partial

The idiomatic answer isn't a CSS abstraction — it's a **markup** abstraction. Wherever your stack lets you make a reusable chunk of markup, do that. The long class list lives in exactly one place.

In plain JS you can build a small template helper:

```js
// components/button.js
export function button(label, variant = 'primary') {
  const base = 'px-4 py-2 rounded-lg font-semibold transition'
  const variants = {
    primary: 'bg-indigo-600 text-white hover:bg-indigo-700',
    ghost: 'bg-transparent text-indigo-600 hover:bg-indigo-50',
  }
  return `<button class="${base} ${variants[variant]}">${label}</button>`
}
```

In React/Vue/Svelte you'd make a `<Button>` component the same way. **This is what teams do most of the time.** Change the classes once; every button updates.

## Option 2: `@apply` (use sparingly)

`@apply` lets you fold utilities into a real CSS class. Handy for a few genuinely global, repeated things (like a base button in a plain-HTML project).

```css
@import "tailwindcss";

.btn {
  @apply px-4 py-2 rounded-lg font-semibold transition;
}
.btn-primary {
  @apply bg-indigo-600 text-white hover:bg-indigo-700;
}
```

```html
<button class="btn btn-primary">Save</button>
```

> **Don't overdo it.** If you `@apply` everything you've just reinvented the Section 1 workflow — inventing class names, flipping between files, and losing the co-location benefit. Reach for it only for truly repeated primitives, and prefer component extraction when you have a component model.

## Option 3: multi-cursor / find-and-replace

Sometimes the simplest fix is your editor. Repeated a class list only twice? Just edit both. Not every repetition needs an abstraction.

## Decision guide

| Situation | Best tool |
|-----------|-----------|
| You have components (React/Vue/partials) | Extract a component (Option 1) |
| Plain HTML, one repeated primitive like a button | `@apply` a small class (Option 2) |
| Repeated 2–3 times, no framework | Just duplicate, or multi-cursor edit |
| Repeated 20+ times | Definitely abstract it |

## Run it

```bash
npm create vite@latest 23-reusing -- --template vanilla
cd 23-reusing && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODOs):

```css
@import "tailwindcss";

/* TODO 1: define .btn with @apply for the shared base:
   px-4 py-2 rounded-lg font-semibold transition */

/* TODO 2: define .btn-primary and .btn-ghost variants with @apply */
```

**`src/components/card.js`** (boilerplate — complete the TODO):

```js
// TODO 3: export a function card({ title, body }) that returns an HTML string
// for a card: bg-white rounded-xl shadow p-5, with a bold title and muted body.
export function card({ title, body }) {
  return `` // replace with your template literal
}
```

**`src/main.js`** (boilerplate — complete the TODO):

```js
import './style.css'
import { card } from './components/card.js'

const app = document.querySelector('#app')

// TODO 4: render two buttons (using the .btn classes) and two cards
// (using the card() function) into #app. Prove reuse: change card()
// once and BOTH cards update.
app.innerHTML = ``
```

Add `<div id="app" class="p-8 space-y-6 bg-slate-100 min-h-screen"></div>` to `index.html`.

## Your turn

1. Complete all four TODOs.
2. Render two cards from the single `card()` function, then tweak the function once and confirm both change — that's the payoff of extraction.
3. Add a third `.btn-danger` variant with `@apply` and use it.
4. Commit on a branch.

**Done looks like:** buttons driven by `@apply` classes and cards driven by a single template function, so a style change happens in exactly one place.

---

Next: [Transitions & Animations](Tailwind-Transitions-Animations) →
