# Design Systems & Design Tokens

> **Section 5 · Chapter 1**

A **design system** is the shared vocabulary of a product's UI: its colors, spacing, type scale, radii, shadows, and the components built from them. Tailwind is a natural fit because a design system is basically a set of **tokens**, and `@theme` turns tokens into utilities. This chapter is about thinking like a team, not a lone dev.

## Tokens: the atoms of a design system

A **design token** is a named design decision: `color-primary` instead of `#5b21b6`, `space-4` instead of `16px`. Name the decision once; reference it everywhere. Change the token, change the whole product.

In Tailwind v4 your tokens live in `@theme`:

```css
@theme {
  /* Brand */
  --color-primary: #4f46e5;
  --color-primary-hover: #4338ca;
  --color-accent: #06b6d4;

  /* Semantic surfaces */
  --color-surface: #ffffff;
  --color-surface-muted: #f8fafc;
  --color-ink: #0f172a;
  --color-ink-muted: #64748b;

  /* Radii & shadow scale */
  --radius-card: 1rem;
}
```

## Semantic vs literal tokens

- **Literal:** `--color-indigo-600`. Describes *what it is*.
- **Semantic:** `--color-primary`, `--color-surface`, `--color-danger`. Describes *what it's for*.

Prefer **semantic** tokens for brand and intent. When the brand color changes from indigo to violet, you update `--color-primary` once — no find-and-replace across a thousand `indigo-600`s. Semantic tokens also make dark mode clean: redefine `--color-surface` under `.dark` and everything follows.

## The three layers of a design system

1. **Tokens** — the raw decisions (`@theme`).
2. **Components** — buttons, inputs, cards built from tokens (your [Component Library](Tailwind-Component-Library)).
3. **Patterns** — how components combine into page sections (nav, hero, forms).

Learning to talk in these three layers is what separates "knows Tailwind classes" from "can own a product's UI" in an interview.

## Run it

```bash
npm create vite@latest 40-design-system -- --template vanilla
cd 40-design-system && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODOs):

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  /* TODO 1: define SEMANTIC tokens:
     --color-primary, --color-primary-hover, --color-surface, --color-ink, --color-ink-muted */
}

/* TODO 2: redefine surface/ink tokens under .dark so the whole UI themes from tokens.
   Hint:
   .dark {
     --color-surface: #0f172a;
     --color-ink: #f8fafc;
     ...
   }
*/
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="min-h-screen bg-surface text-ink p-8">
  <div class="max-w-md mx-auto space-y-4">
    <div class="flex justify-between items-center">
      <h1 class="text-2xl font-bold">Tokens in action</h1>
      <button id="toggle" class="px-3 py-1.5 rounded-lg border">Theme</button>
    </div>

    <!-- TODO 3: card uses ONLY semantic tokens: bg-surface, text-ink,
         a muted line with text-ink-muted. rounded-card, shadow, p-6 -->
    <div class="p-6">
      <p class="font-semibold">Card built from tokens</p>
      <p>Muted supporting text.</p>
    </div>

    <!-- TODO 4: primary button uses bg-primary hover:bg-primary-hover text-white -->
    <button class="px-4 py-2 rounded-lg text-white">Primary action</button>
  </div>
  <script type="module" src="/src/main.js"></script>
</body>
```

Wire the `#toggle` button to flip `.dark` on `<html>` (reuse the [Dark Mode](Tailwind-Dark-Mode) snippet).

## Your turn

1. Complete the four TODOs so the UI is built entirely from semantic tokens.
2. Toggle the theme — because surfaces/ink are tokens, the whole page rethemes with zero per-element dark classes.
3. Change `--color-primary` once and watch every primary element update.
4. Commit on a branch.

**Done looks like:** a small UI where colors are semantic tokens, dark mode is a token swap (not scattered `dark:` classes), and a single token edit restyles the product.

## Interview framing

Be ready to explain: "I use semantic design tokens in `@theme`, build components on top of them, and compose components into page patterns. Dark mode and rebrands become one-line changes." That's the language of a team-ready developer.

---

Next: [Accessibility with Tailwind](Accessibility) →
