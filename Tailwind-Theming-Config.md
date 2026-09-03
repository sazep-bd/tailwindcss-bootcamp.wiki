# Theming & Configuration

> **Section 4 · Chapter 1**

Tailwind's defaults are great, but real products have a brand: specific colors, fonts, spacing, and radii. In v4 you configure all of that **in CSS** using the `@theme` directive — no `tailwind.config.js` needed. Your theme values become real CSS variables *and* generate matching utilities.

## The `@theme` block

Define design tokens with special variable names. Tailwind turns them into utilities automatically.

```css
@import "tailwindcss";

@theme {
  /* custom brand color -> generates bg-brand, text-brand, border-brand, etc. */
  --color-brand: #5b21b6;
  --color-brand-light: #7c3aed;

  /* custom font -> generates font-display */
  --font-display: "Poppins", system-ui, sans-serif;

  /* custom spacing step -> generates p-18, m-18, gap-18, ... */
  --spacing-18: 4.5rem;

  /* custom breakpoint -> generates 3xl: variants */
  --breakpoint-3xl: 1920px;

  /* custom radius -> generates rounded-card */
  --radius-card: 1.25rem;
}
```

Now these work in your markup:

```html
<div class="bg-brand text-white font-display p-18 rounded-card 3xl:p-24"> ... </div>
```

> The naming namespace matters: `--color-*` makes color utilities, `--font-*` makes font-family utilities, `--spacing-*` feeds the spacing scale, `--breakpoint-*` makes responsive variants, `--radius-*` makes rounding utilities, and so on. This is Tailwind v4's CSS-first config. _Rephrased for compliance with licensing restrictions._

## Extending vs replacing

By default your `@theme` values are **added** to Tailwind's defaults. If you want to start from scratch (e.g. wipe the default color palette and only allow your brand colors), you can reset a namespace:

```css
@theme {
  --color-*: initial;         /* remove all default colors */
  --color-brand: #5b21b6;     /* then define only what you want */
  --color-ink: #0f172a;
  --color-paper: #f8fafc;
}
```

Locking the palette to brand tokens is a real technique for enforcing a design system — more in [Design Systems](Design-Systems).

## Custom fonts (Google Fonts example)

1. Add the font in your HTML `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;800&display=swap" rel="stylesheet" />
```

2. Register it in `@theme`:

```css
@theme { --font-display: "Poppins", system-ui, sans-serif; }
```

3. Use `font-display` in markup, or set it as the default `font-sans`.

## Run it

```bash
npm create vite@latest 30-theming -- --template vanilla
cd 30-theming && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODOs):

```css
@import "tailwindcss";

@theme {
  /* TODO 1: define a --color-brand and --color-brand-dark for your own brand */
  /* TODO 2: define --font-display pointing at a Google Font you linked in index.html */
  /* TODO 3: define --radius-card: 1.25rem */
}
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<head>
  <!-- TODO 4: add the Google Fonts <link> tags for your chosen display font -->
</head>
<body class="min-h-screen p-8 bg-slate-50">
  <!-- TODO 5: use your tokens — bg-brand, text-white, font-display, rounded-card -->
  <div class="max-w-md mx-auto p-8 shadow-lg">
    <h1 class="text-3xl font-extrabold">Your Brand</h1>
    <p class="mt-2">Themed entirely from @theme tokens.</p>
    <!-- TODO 6: button using hover:bg-brand-dark -->
    <button class="mt-6 px-4 py-2 rounded-lg text-white">Get started</button>
  </div>
  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete all six TODOs so the page uses your brand color, custom display font, and card radius — no default indigo.
2. Confirm `bg-brand` and `font-display` autocomplete in the editor (IntelliSense reads your `@theme`).
3. Add one custom breakpoint (`--breakpoint-3xl`) and use a `3xl:` utility.
4. Commit on a branch.

**Done looks like:** a page that visibly carries *your* brand identity, driven entirely by tokens in `@theme`, with matching utilities generated for free.

---

Next: [Arbitrary Values & Custom Utilities](Tailwind-Arbitrary-Custom) →
