# Colors, Backgrounds & Borders

> **Section 2 · Chapter 4**

Tailwind ships a carefully designed color palette so your UI looks coherent without you being a color theorist. You reference colors by **name + shade**, and the same system powers text, backgrounds, borders, rings, and gradients.

## The palette: name + shade

```
bg-slate-100   very light gray-blue
bg-slate-500   mid gray-blue
bg-slate-900   near black
text-red-600
border-emerald-400
```

Shades run `50` (lightest) → `950` (darkest). Named families include `slate`, `gray`, `zinc`, `red`, `orange`, `amber`, `yellow`, `lime`, `green`, `emerald`, `teal`, `cyan`, `sky`, `blue`, `indigo`, `violet`, `purple`, `fuchsia`, `pink`, `rose`. Plus `white`, `black`, and `transparent`.

> A reliable pattern: light background (`bg-*-50/100`), darker text (`text-*-700/800`), mid border (`border-*-200/300`). Same family, different shades = instant harmony.

## Backgrounds

```
bg-white
bg-indigo-600
bg-transparent
bg-gradient-to-r from-indigo-500 to-purple-600   /* linear gradient */
```

## Text color & opacity

```
text-slate-800
text-white
text-indigo-600/70      /* 70% opacity via the /NN modifier */
```

The `/NN` opacity modifier works on most color utilities: `bg-black/50`, `border-white/20`, etc.

## Borders

```
border            1px border, default color
border-2          2px
border-t          top only
border-slate-300  border color
rounded / rounded-md / rounded-xl / rounded-full   border radius
divide-y divide-slate-200   /* borders BETWEEN stacked children */
```

## Rings & shadows (depth)

```
ring-2 ring-indigo-500      /* an outline ring, great for focus states */
shadow / shadow-md / shadow-lg / shadow-xl
```

## Run it

```bash
npm create vite@latest 13-colors -- --template vanilla
cd 13-colors && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-100 min-h-screen p-8 space-y-6">
  <!-- An "alert" component in three variants, same-family shading -->

  <!-- Success: green family -->
  <!-- TODO 1: bg-emerald-50, border, border-emerald-200, text-emerald-800, rounded-lg, p-4 -->
  <div>Saved successfully.</div>

  <!-- Warning: amber family -->
  <!-- TODO 2: bg-amber-50, border, border-amber-200, text-amber-800, rounded-lg, p-4 -->
  <div>Your trial ends soon.</div>

  <!-- Error: red family -->
  <!-- TODO 3: bg-red-50, border, border-red-200, text-red-800, rounded-lg, p-4 -->
  <div>Something went wrong.</div>

  <!-- TODO 4: a gradient banner:
       bg-gradient-to-r from-indigo-500 to-purple-600 text-white rounded-xl p-6 shadow-lg -->
  <div>Upgrade to Pro</div>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs. The three alerts should read as success / warning / error at a glance purely from color.
2. Add `/60` opacity to one alert's background and observe the effect.
3. Give the gradient banner a `ring-2 ring-white/30` and see the subtle outline.
4. Commit on a branch.

**Done looks like:** three color-coded alerts and a gradient banner, all pulling from Tailwind's palette with consistent shading.

---

Next: [Typography](Tailwind-Typography) →
