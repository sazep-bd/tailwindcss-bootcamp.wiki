# Dark Mode

> **Section 3 · Chapter 3**

Dark mode is expected in modern apps. Tailwind makes it a variant: prefix any utility with `dark:` and it applies only in dark mode. `bg-white dark:bg-slate-900` means white normally, near-black in the dark.

## Two strategies

1. **System preference** — follows the user's OS setting via `prefers-color-scheme`. Zero JavaScript.
2. **Manual toggle** — a button flips a `dark` class on `<html>`, so users choose regardless of their OS. Needs a few lines of JS and a small config line.

In Tailwind v4 you opt into the manual (class-based) strategy in your CSS with a custom variant:

```css
@import "tailwindcss";

/* enable class-based dark mode: dark: applies when an ancestor has .dark */
@custom-variant dark (&:where(.dark, .dark *));
```

> If you only want to follow the OS, skip that line — `dark:` follows `prefers-color-scheme` by default. The `@custom-variant` line switches to the toggle strategy. _Rephrased for compliance with licensing restrictions._

## Applying dark styles

```html
<body class="bg-white text-slate-900 dark:bg-slate-900 dark:text-slate-100">
  <div class="bg-slate-100 dark:bg-slate-800 rounded-xl p-6">
    <h1 class="dark:text-white">Hello</h1>
    <p class="text-slate-600 dark:text-slate-400">Adapts to the theme.</p>
  </div>
</body>
```

## The toggle (manual strategy)

```js
// toggle .dark on the <html> element
const btn = document.querySelector('#theme-toggle')
btn.addEventListener('click', () => {
  document.documentElement.classList.toggle('dark')
  // persist the choice
  const isDark = document.documentElement.classList.contains('dark')
  localStorage.setItem('theme', isDark ? 'dark' : 'light')
})

// on load, restore the saved choice
if (localStorage.getItem('theme') === 'dark') {
  document.documentElement.classList.add('dark')
}
```

## Run it

```bash
npm create vite@latest 22-dark-mode -- --template vanilla
cd 22-dark-mode && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODO):

```css
@import "tailwindcss";
/* TODO 1: add the @custom-variant line to enable class-based dark mode */
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<!-- TODO 2: on <body>, add light + dark backgrounds/text:
     bg-white text-slate-900 dark:bg-slate-900 dark:text-slate-100 -->
<body class="min-h-screen p-8 transition-colors">
  <div class="max-w-md mx-auto space-y-4">
    <div class="flex items-center justify-between">
      <h1 class="text-2xl font-bold">Dashboard</h1>
      <button id="theme-toggle"
              class="px-3 py-1.5 rounded-lg border border-slate-300 dark:border-slate-600">
        Toggle theme
      </button>
    </div>

    <!-- TODO 3: card — bg-slate-100 dark:bg-slate-800, rounded-xl, p-6 -->
    <div class="p-6">
      <p class="font-semibold">Monthly revenue</p>
      <!-- TODO 4: muted text — text-slate-600 dark:text-slate-400 -->
      <p class="text-3xl font-bold mt-1">$42,000</p>
      <p>Up 12% from last month</p>
    </div>
  </div>
  <script type="module" src="/src/main.js"></script>
</body>
```

**`src/main.js`** (boilerplate — complete the TODO):

```js
import './style.css'

// TODO 5: add the toggle + restore logic from the "toggle" snippet above
```

## Your turn

1. Complete all five TODOs.
2. Click the toggle — the whole UI should flip between light and dark.
3. Reload the page; your choice should persist (localStorage).
4. In DevTools, emulate `prefers-color-scheme` and note that with the manual strategy your class wins.
5. Commit on a branch.

**Done looks like:** a dashboard that toggles between light and dark, remembers the choice across reloads, and reads well in both themes.

## Design tip

Dark mode isn't "invert everything." Reduce pure-white text (`slate-100`/`slate-200` reads softer), avoid pure-black backgrounds (`slate-900` looks better than `#000`), and dim large color blocks. You'll build a shared token approach for this in [Design Systems](Design-Systems).

---

Next: [Reusing Styles: @apply, Components & Extraction](Tailwind-Reusing-Styles) →
