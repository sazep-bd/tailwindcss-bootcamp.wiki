# Flexbox & Grid Utilities

> **Section 2 · Chapter 6**

You learned flexbox and grid in plain CSS in Section 1. Tailwind wraps those exact properties in utilities so you can lay things out without leaving your markup. If you know the CSS, you already know the concepts — this is just the naming.

## Flexbox utilities

| CSS | Tailwind |
|-----|----------|
| `display: flex` | `flex` |
| `flex-direction: column` | `flex-col` |
| `justify-content: space-between` | `justify-between` |
| `justify-content: center` | `justify-center` |
| `align-items: center` | `items-center` |
| `flex-wrap: wrap` | `flex-wrap` |
| `gap: 1rem` | `gap-4` |
| `flex: 1` | `flex-1` |
| `flex-shrink: 0` | `shrink-0` |

The classic centered box:

```html
<div class="flex items-center justify-center min-h-screen"> ... </div>
```

A navbar:

```html
<header class="flex items-center justify-between p-4">
  <div>Logo</div>
  <nav class="flex gap-6"> ...links... </nav>
  <button>Sign up</button>
</header>
```

## Grid utilities

| CSS | Tailwind |
|-----|----------|
| `display: grid` | `grid` |
| `grid-template-columns: repeat(3, 1fr)` | `grid-cols-3` |
| `gap: 1.5rem` | `gap-6` |
| `grid-column: span 2` | `col-span-2` |
| `grid-row: span 2` | `row-span-2` |

A three-column gallery:

```html
<div class="grid grid-cols-3 gap-6">
  <div class="col-span-2">Featured (spans 2)</div>
  <div>Two</div>
  <div>Three</div>
</div>
```

> The responsive auto-fit grid from Section 1 (`repeat(auto-fill, minmax(...))`) isn't a single built-in utility — but you'll usually reach for responsive column counts like `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`, which you'll learn next chapter. For the `auto-fill` version you can use an arbitrary value, covered in [Arbitrary Values](Tailwind-Arbitrary-Custom).

## Run it

```bash
npm create vite@latest 15-flex-grid -- --template vanilla
cd 15-flex-grid && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-100 min-h-screen p-6">
  <!-- Navbar with flex -->
  <!-- TODO 1: make <header> a flex row, items-center, justify-between, bg-white, p-4, rounded-xl, shadow -->
  <header>
    <div class="font-bold text-indigo-600">Acme</div>
    <!-- TODO 2: make this nav a flex row with gap-6, text-slate-600 -->
    <nav>
      <a href="#">Home</a><a href="#">Pricing</a><a href="#">About</a>
    </nav>
    <button class="px-4 py-2 rounded-lg bg-indigo-600 text-white">Sign up</button>
  </header>

  <!-- Grid gallery -->
  <!-- TODO 3: make this a 3-column grid with gap-6, mt-6 -->
  <main>
    <!-- TODO 4: make the first tile span 2 columns (col-span-2) -->
    <div class="bg-white rounded-xl p-10 text-center shadow">Featured</div>
    <div class="bg-white rounded-xl p-10 text-center shadow">2</div>
    <div class="bg-white rounded-xl p-10 text-center shadow">3</div>
    <div class="bg-white rounded-xl p-10 text-center shadow">4</div>
    <div class="bg-white rounded-xl p-10 text-center shadow">5</div>
  </main>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs so you have a flex navbar and a 3-column grid with one featured tile spanning two columns.
2. Compare this to your Section 1 flexbox and grid chapters. Same layout, but the CSS lives in the markup and there's no separate file to maintain.
3. Commit on a branch.

**Done looks like:** a navbar and gallery that match your Section 1 work, built with utilities only.

---

Now the payoff. Next you'll rebuild the Section 1 product card with Tailwind: [Rebuild the Card (No More Pain)](Tailwind-Rebuild-Card) →
