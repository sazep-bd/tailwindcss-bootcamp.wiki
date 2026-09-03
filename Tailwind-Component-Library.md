# Building a Component Library

> **Section 4 · Chapter 4**

Real products are built from a small set of reusable components: buttons, inputs, cards, badges, modals. In this chapter you'll build a mini component library with **variants** (primary/secondary, sizes) using a clean pattern that scales — the same approach used in production React/Vue codebases and in libraries like shadcn/ui.

## The variant problem

A button isn't one thing. It's `primary` / `secondary` / `ghost` / `danger`, in `sm` / `md` / `lg`, sometimes `disabled`. Hard-coding every combination is a mess. The industry pattern: **a base class + a lookup of variant class strings**, merged together.

## The pattern (framework-agnostic)

```js
// components/button.js
const base = 'inline-flex items-center justify-center rounded-lg font-semibold ' +
             'transition focus:outline-none focus:ring-2 focus:ring-offset-2 ' +
             'disabled:opacity-50 disabled:pointer-events-none'

const variants = {
  primary:   'bg-indigo-600 text-white hover:bg-indigo-700 focus:ring-indigo-500',
  secondary: 'bg-slate-200 text-slate-900 hover:bg-slate-300 focus:ring-slate-400',
  ghost:     'bg-transparent text-indigo-600 hover:bg-indigo-50 focus:ring-indigo-500',
  danger:    'bg-red-600 text-white hover:bg-red-700 focus:ring-red-500',
}

const sizes = {
  sm: 'px-3 py-1.5 text-sm',
  md: 'px-4 py-2 text-base',
  lg: 'px-6 py-3 text-lg',
}

export function button(label, { variant = 'primary', size = 'md', disabled = false } = {}) {
  const cls = [base, variants[variant], sizes[size]].join(' ')
  return `<button class="${cls}" ${disabled ? 'disabled' : ''}>${label}</button>`
}
```

In a React project you'd return JSX instead of a string, and often use the tiny [`clsx` ↗](https://github.com/lukeed/clsx) + [`tailwind-merge` ↗](https://github.com/dcastil/tailwind-merge) helpers to merge/override classes cleanly. Same idea. _Rephrased for compliance with licensing restrictions._

> **`tailwind-merge`** resolves conflicts when two utilities target the same property (e.g. a base `px-4` overridden by a caller's `px-2`). Without it, both classes ship and the cascade decides — usually not what you want. It's a near-universal helper in Tailwind component libraries.

## Run it

```bash
npm create vite@latest 33-component-library -- --template vanilla
cd 33-component-library && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`src/components/button.js`** — use the pattern above (provided as your starting point).

**`src/components/badge.js`** (boilerplate — complete the TODO):

```js
// TODO 1: build a badge(label, { color = 'gray' }) function.
// base: 'inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium'
// colors: gray, green, red, amber -> each a bg-*-100 text-*-800 pair
export function badge(label, { color = 'gray' } = {}) {
  return ``
}
```

**`src/components/card.js`** (boilerplate — complete the TODO):

```js
// TODO 2: build card({ title, body, footer }) returning:
// a bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden container
// with a p-5 body and an optional p-4 border-t footer.
export function card({ title, body, footer = '' } = {}) {
  return ``
}
```

**`src/main.js`** (boilerplate — complete the TODO):

```js
import './style.css'
import { button } from './components/button.js'
import { badge } from './components/badge.js'
import { card } from './components/card.js'

const app = document.querySelector('#app')

// TODO 3: render a showcase — every button variant × a couple sizes,
// all four badge colors, and two cards (one with a footer that contains a button).
app.innerHTML = ``
```

Add `<div id="app" class="min-h-screen bg-slate-100 p-8 space-y-8"></div>` to `index.html`.

## Your turn

1. Complete the three TODOs to finish `badge`, `card`, and the showcase.
2. Build a "components gallery" page rendering every variant and size — this doubles as a portfolio piece.
3. Change one line in `button.js` (say, the primary color) and confirm every primary button updates. That's a design system in miniature.
4. Commit on a branch.

**Done looks like:** a single page showing a full set of button variants/sizes, colored badges, and cards — all generated from three small, reusable functions.

## This is what shadcn/ui does

The popular [shadcn/ui ↗](https://ui.shadcn.com) library is exactly this idea, scaled up: Tailwind classes organized into components with variants (it uses a helper called `cva` for the variant map). You've now built the core concept yourself, so those libraries won't feel like magic. _Rephrased for compliance with licensing restrictions._

---

That's advanced Tailwind. Next, we make it industry-grade: [Design Systems & Design Tokens](Design-Systems) →
