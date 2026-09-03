# Responsive Design the Tailwind Way

> **Section 3 · Chapter 1**

In Section 1 you wrote media queries by hand and felt the repetition. Tailwind collapses all of that into **responsive prefixes** you add right on the utility: `md:flex`, `lg:grid-cols-3`. Same media queries under the hood — far less to write and maintain.

## Mobile-first prefixes

An unprefixed utility applies at **all** sizes. A prefixed utility applies at that breakpoint **and up**.

| Prefix | Min width | Applies from |
|--------|-----------|--------------|
| (none) | 0 | all screens |
| `sm:` | 640px | large phone |
| `md:` | 768px | tablet |
| `lg:` | 1024px | laptop |
| `xl:` | 1280px | desktop |
| `2xl:` | 1536px | large desktop |

So you style the small screen first, then layer overrides:

```html
<!-- 1 column on mobile, 2 on tablet, 3 on desktop -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"> ... </div>
```

Compare that single line to the three media-query blocks you wrote in [CSS-Responsive](CSS-Responsive). That's the payoff.

## Responsive anything

The prefix works on almost every utility — layout, spacing, type, visibility:

```html
<div class="p-4 md:p-8 lg:p-12"> ... </div>          <!-- more padding as it grows -->
<h1 class="text-2xl md:text-4xl lg:text-6xl"> ... </h1> <!-- bigger heading -->
<nav class="hidden md:flex"> ... </nav>               <!-- hide on mobile, show as flex from md -->
<button class="w-full md:w-auto"> ... </button>        <!-- full-width on mobile only -->
```

## The classic responsive navbar pattern

```html
<header class="flex items-center justify-between p-4">
  <div class="font-bold">Logo</div>
  <!-- desktop links: hidden on mobile -->
  <nav class="hidden md:flex gap-6">...</nav>
  <!-- hamburger: shown only on mobile -->
  <button class="md:hidden">☰</button>
</header>
```

## Run it

```bash
npm create vite@latest 20-responsive -- --template vanilla
cd 20-responsive && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-50 min-h-screen">
  <header class="flex items-center justify-between p-4 bg-white shadow">
    <div class="font-bold text-indigo-600">Acme</div>
    <!-- TODO 1: nav should be hidden on mobile, flex with gap-6 from md up -->
    <nav class="gap-6 text-slate-600">
      <a href="#">Home</a><a href="#">Features</a><a href="#">Pricing</a>
    </nav>
    <!-- TODO 2: this hamburger should show ONLY below md (md:hidden) -->
    <button class="text-2xl">☰</button>
  </header>

  <main class="p-4 md:p-8 lg:p-12 max-w-6xl mx-auto">
    <!-- TODO 3: heading grows with screen: text-3xl md:text-4xl lg:text-6xl, font-extrabold -->
    <h1 class="text-slate-900">Build faster</h1>

    <!-- TODO 4: responsive grid — 1 col mobile, 2 at sm, 4 at lg, gap-4, mt-8 -->
    <div>
      <div class="bg-white rounded-xl p-8 text-center shadow">1</div>
      <div class="bg-white rounded-xl p-8 text-center shadow">2</div>
      <div class="bg-white rounded-xl p-8 text-center shadow">3</div>
      <div class="bg-white rounded-xl p-8 text-center shadow">4</div>
    </div>
  </main>
  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs.
2. In the device toolbar, sweep from 375px to 1440px. Verify: hamburger ↔ nav swap at `md`, heading grows, grid goes 1 → 2 → 4.
3. Add `text-center md:text-left` to the heading to see per-breakpoint alignment.
4. Commit on a branch.

**Done looks like:** a fully responsive page — nav that swaps to a hamburger, a scaling heading, and a grid that changes column count — all without a single hand-written media query.

## Rule of thumb

Design mobile-first: write the base (smallest) styles unprefixed, then add `md:` / `lg:` only where the layout needs to change. Don't prefix everything — most utilities are fine at all sizes.

---

Next: [States & Variants: hover, focus, group, peer](Tailwind-States-Variants) →
