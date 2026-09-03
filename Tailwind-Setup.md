# Set Up Tailwind CSS

> **Section 2 · Chapter 1**

Time to install Tailwind. We use **Tailwind CSS v4**, the version rewritten in 2025 with a much simpler setup: no `tailwind.config.js` and no PostCSS config required for a basic project. You add one plugin and one line of CSS.

> Tailwind moves fast. If a command here drifts from reality, the official [Tailwind + Vite install guide ↗](https://tailwindcss.com/docs/installation/using-vite) is the source of truth. _Rephrased for compliance with licensing restrictions._

## Why a build step now?

In Section 1 you just opened `index.html`. Tailwind is different: it **scans your markup for class names and generates a CSS file containing only the utilities you actually used**. That scan-and-generate step needs tooling. We'll use **Vite**, a fast dev server and bundler.

This is also the moment the "no dead CSS" promise pays off — utilities you never type never ship.

## Run it

We scaffold a plain (vanilla-JS) Vite app so the focus stays on CSS, not a framework.

```bash
# from the repo root
npm create vite@latest 10-tailwind-setup -- --template vanilla
cd 10-tailwind-setup
npm install
npm install tailwindcss @tailwindcss/vite
```

### 1. Enable the Vite plugin

**`vite.config.js`** (create it at the folder root — boilerplate with a TODO):

```js
import { defineConfig } from 'vite'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  // TODO 1: add the tailwindcss() plugin to the plugins array
  plugins: [],
})
```

### 2. Import Tailwind in your CSS

Replace the contents of **`src/style.css`** with a single line:

```css
@import "tailwindcss";
```

That one import pulls in Tailwind's reset (Preflight) and all its utilities.

### 3. Use a utility to prove it works

**`index.html`** (boilerplate — complete the TODO):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Tailwind is alive</title>
  </head>
  <body>
    <!-- TODO 2: give this h1 Tailwind classes:
         large text, bold, indigo color, and some padding.
         Try: text-4xl font-bold text-indigo-600 p-8 -->
    <h1>If this is big, bold, and indigo, Tailwind works.</h1>
    <script type="module" src="/src/main.js"></script>
  </body>
</html>
```

Make sure `src/main.js` imports the stylesheet (Vite's vanilla template includes a `style.css` import — keep it):

```js
import './style.css'
```

Start the dev server:

```bash
npm run dev
```

Open the printed URL. If the heading is big, bold, and indigo, you're set.

## What just happened?

- `@tailwindcss/vite` hooks Tailwind into Vite's build.
- `@import "tailwindcss";` is your entire Tailwind stylesheet.
- Every class you type in HTML (`text-4xl`, `p-8`, …) gets generated on the fly during dev, and only the used ones are bundled for production.

> **Editor tip:** install the **Tailwind CSS IntelliSense** VS Code extension (`bradlc.vscode-tailwindcss`) for autocomplete, hover docs, and color previews. It turns "what's the class name?" into a dropdown.

## v4 vs v3 (so you're not confused by old tutorials)

Most tutorials online still describe v3, which needs a `tailwind.config.js` and a `postcss.config.js` with `@tailwind base; @tailwind components; @tailwind utilities;` directives. **v4 replaces all of that** with the single `@import "tailwindcss";` and CSS-based config (you'll meet `@theme` in Section 4). If a guide tells you to run `npx tailwindcss init`, it's a v3 guide.

## Your turn

1. Complete both TODOs and get the indigo heading rendering.
2. Open DevTools and confirm the classes resolve to real CSS.
3. Add a second element and style it entirely with utilities — no separate CSS rules.
4. Commit on a branch: `git switch -c chapter/tailwind-setup`.

**Done looks like:** `npm run dev` serves a page styled purely with Tailwind utility classes, and you understand why Tailwind needs a build step.

---

Next: [Utility-First: The Mental Model](Tailwind-Utility-First) →
