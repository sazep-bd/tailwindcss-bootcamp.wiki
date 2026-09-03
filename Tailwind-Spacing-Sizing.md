# Spacing, Sizing & the Box Model

> **Section 2 · Chapter 3**

Spacing is most of layout work. Tailwind gives you a consistent **spacing scale** for padding, margin, width, height, and gaps. Learn the scale once and you'll reach for the right class without thinking.

## The spacing scale

Tailwind's scale is based on `rem` (1 step = `0.25rem` = 4px):

| Class step | rem | px |
|-----------|------|-----|
| `1` | 0.25rem | 4px |
| `2` | 0.5rem | 8px |
| `3` | 0.75rem | 12px |
| `4` | 1rem | 16px |
| `6` | 1.5rem | 24px |
| `8` | 2rem | 32px |
| `12` | 3rem | 48px |

Because everyone uses the same steps, spacing stays consistent across a whole app — the opposite of the "16px here, 18px there" drift from Section 1.

## Padding & margin

```
p-4    padding: 1rem (all sides)
px-4   padding-left + padding-right
py-2   padding-top + padding-bottom
pt-6   padding-top only        (also pr, pb, pl)
m-4    margin all sides
mx-auto  horizontal auto margins (centers a block with a width)
mt-8   margin-top
-mt-2  negative margin-top
```

## Width & height

```
w-10      width: 2.5rem       (uses the spacing scale)
w-full    width: 100%
w-screen  width: 100vw
w-1/2     width: 50%
h-64      height: 16rem
min-h-screen  min-height: 100vh
max-w-md      max-width: 28rem  (great for readable text columns)
size-10   width AND height 2.5rem
```

## Gap (the modern spacing tool)

Inside a flex or grid container, `gap` spaces children without margins:

```html
<div class="flex gap-4"> ... </div>
<div class="grid grid-cols-3 gap-6"> ... </div>
```

## Space-between utilities

For quick even spacing between stacked children:

```html
<div class="space-y-4"> <!-- vertical space between children --> </div>
<div class="flex space-x-4"> <!-- horizontal --> </div>
```

## Run it

```bash
npm create vite@latest 12-spacing-sizing -- --template vanilla
cd 12-spacing-sizing && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-100 min-h-screen">
  <!-- TODO 1: center this card horizontally with mx-auto, cap width with max-w-md,
       add top margin mt-12, padding p-6, white bg, rounded-xl, and shadow -->
  <div class="bg-white">
    <h2 class="text-xl font-bold">Account</h2>

    <!-- TODO 2: give this list vertical spacing between rows using space-y-3, add mt-4 -->
    <div>
      <div class="flex justify-between"><span>Plan</span><span>Pro</span></div>
      <div class="flex justify-between"><span>Seats</span><span>5</span></div>
      <div class="flex justify-between"><span>Renews</span><span>Jan 1</span></div>
    </div>

    <!-- TODO 3: a full-width button: w-full, mt-6, py-2, rounded-lg, bg-indigo-600, text-white -->
    <button>Manage</button>
  </div>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the three TODOs so the card is centered, capped in width, evenly spaced, and topped off with a full-width button.
2. Change `max-w-md` to `max-w-sm` and `p-6` to `p-10`; watch the layout respond instantly.
3. Replace `space-y-3` with margins on each row to feel why `space-y` / `gap` is nicer.
4. Commit on a branch.

**Done looks like:** a clean, centered settings card whose spacing is entirely on the Tailwind scale — no arbitrary pixel values.

---

Next: [Colors, Backgrounds & Borders](Tailwind-Colors) →
