# Performance: Purging, Bundle Size & Best Practices

> **Section 5 · Chapter 3**

One of Tailwind's biggest wins is small production CSS. It generates only the utilities you actually use, so a huge design system ships as a tiny stylesheet. This chapter covers how that works, how to build for production, and the habits that keep your CSS (and your app) fast.

## How Tailwind stays tiny

Tailwind scans your source files for class names and generates CSS **only** for the ones it finds. Utilities you never type are never generated. This is the answer to the "dead CSS" pain from Section 1 — you can't accumulate unused rules because unused utilities don't exist in the output.

The catch: **Tailwind must be able to *see* the full class name as a string.** Which leads to the most important rule:

## The golden rule: never build class names dynamically

```js
// ❌ BAD — Tailwind can't see "text-red-500", so it may not be generated
const color = 'red'
const cls = `text-${color}-500`

// ✅ GOOD — full class names appear as complete strings
const cls = isError ? 'text-red-500' : 'text-green-500'
```

Always write complete class names. Use conditionals to pick between whole strings, not string interpolation to assemble them. This is the #1 "why is my class missing in production?" bug.

## Building for production

```bash
npm run build      # Vite runs Tailwind, tree-shakes, minifies
npm run preview    # serve the production build locally to check it
```

Inspect the output CSS size — it's typically a few KB gzipped even for a rich UI.

## Measure with Lighthouse

In Chrome DevTools → **Lighthouse**, run a Performance + Best Practices audit on your production preview. Look at:

- **Total CSS size** — should be small.
- **Largest Contentful Paint / Cumulative Layout Shift** — mostly about images and fonts, not Tailwind, but worth knowing.

## Performance habits (beyond CSS)

Tailwind's CSS is rarely your bottleneck. These usually matter more, and interviewers ask about them:

- **Images:** serve appropriately sized images, use `loading="lazy"` for below-the-fold images, prefer modern formats (WebP/AVIF). Reserve space (`aspect-*` utilities) to avoid layout shift.
- **Fonts:** use `display=swap`, preconnect to the font host, limit weights.
- **Don't over-animate:** animate `transform`/`opacity`, keep durations short (from [Transitions](Tailwind-Transitions-Animations)).

## Run it

```bash
npm create vite@latest 42-performance -- --template vanilla
cd 42-performance && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`src/main.js`** (boilerplate — complete the TODOs):

```js
import './style.css'

const app = document.querySelector('#app')

// A status pill whose color depends on state.
const status = 'error' // try: 'ok' | 'warn' | 'error'

// TODO 1: pick the FULL class string with a lookup/conditional (NOT interpolation).
// const styles = { ok: 'bg-green-100 text-green-800', warn: '...', error: '...' }
const styles = {}

app.innerHTML = `
  <div class="min-h-screen bg-slate-100 p-8">
    <span class="inline-flex px-3 py-1 rounded-full text-sm font-medium ${styles[status] ?? ''}">
      ${status}
    </span>

    <!-- TODO 2: add an <img> that reserves space (aspect-video, w-full, object-cover, rounded-xl)
         and uses loading="lazy" to avoid layout shift and defer offscreen load -->
    <div class="mt-6 max-w-md"></div>
  </div>
`
```

## Your turn

1. Complete the TODOs — note how using **full** class strings in the lookup guarantees Tailwind generates them.
2. Run `npm run build` then `npm run preview`. Open DevTools → Network and check the CSS file's size.
3. Run Lighthouse on the preview and record your Performance and Best Practices scores in the README.
4. Deliberately break the rule: change the lookup to `` `bg-${status}-100` `` interpolation, rebuild, and watch the color disappear in production. Then fix it. This lesson sticks once you've seen it fail.
5. Commit on a branch.

**Done looks like:** a production build with a small CSS bundle, a status pill that survives the build because its classes are complete strings, and a Lighthouse report you can point to.

---

Next: [Tailwind in the Real World: Frameworks & Ecosystem](Tailwind-In-Context) →
