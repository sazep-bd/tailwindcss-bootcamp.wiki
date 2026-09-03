# Arbitrary Values & Custom Utilities

> **Section 4 · Chapter 2**

Sometimes the design scale doesn't have the exact value you need — a one-off `top: 117px`, a specific grid template, a brand hex you didn't tokenize. Tailwind's **arbitrary value** syntax lets you drop any CSS value inline using square brackets, and `@utility` lets you define your own reusable utilities.

## Arbitrary values with `[...]`

Put the exact value in square brackets:

```html
<div class="top-[117px]"> ... </div>
<div class="bg-[#1da1f2]"> ... </div>            <!-- exact brand hex -->
<div class="grid-cols-[200px_1fr_200px]"> ... </div>  <!-- exact grid template -->
<div class="w-[min(90vw,600px)]"> ... </div>     <!-- any CSS expression -->
<p class="text-[13px] leading-[1.7]"> ... </p>
```

Use spaces? Replace them with underscores: `grid-cols-[200px_1fr]`. Need a literal underscore, escape it with `\`.

> **When to use arbitrary values:** genuine one-offs. If you find yourself repeating the same arbitrary value, that's a signal to promote it to a token in `@theme` (previous chapter) instead.

## Arbitrary properties

For a property with no utility at all, use bracket syntax on the property itself:

```html
<div class="[mask-type:luminance]"> ... </div>
<div class="[clip-path:circle(50%)]"> ... </div>
```

## The `auto-fill` responsive grid (finally)

Remember the plain-CSS gallery from [CSS-Grid](CSS-Grid)? Here it is as an arbitrary value:

```html
<div class="grid gap-4 grid-cols-[repeat(auto-fill,minmax(200px,1fr))]"> ... </div>
```

## Custom utilities with `@utility` (v4)

Define your own utility so it behaves like a first-class Tailwind class (works with variants like `hover:`):

```css
@import "tailwindcss";

@utility content-auto {
  content-visibility: auto;
}

/* utilities can use theme tokens too */
@utility card-shadow {
  box-shadow: 0 10px 30px -12px rgb(0 0 0 / 0.25);
}
```

```html
<div class="content-auto card-shadow hover:card-shadow"> ... </div>
```

## Run it

```bash
npm create vite@latest 31-arbitrary -- --template vanilla
cd 31-arbitrary && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODO):

```css
@import "tailwindcss";

/* TODO 1: define a custom @utility called card-shadow with a nice soft box-shadow */
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-100 min-h-screen p-8 space-y-8">

  <!-- TODO 2: an auto-fill responsive gallery using an arbitrary grid-cols value:
       grid gap-4 grid-cols-[repeat(auto-fill,minmax(160px,1fr))] -->
  <div>
    <div class="bg-white rounded-xl p-8 text-center">1</div>
    <div class="bg-white rounded-xl p-8 text-center">2</div>
    <div class="bg-white rounded-xl p-8 text-center">3</div>
    <div class="bg-white rounded-xl p-8 text-center">4</div>
    <div class="bg-white rounded-xl p-8 text-center">5</div>
  </div>

  <!-- TODO 3: a badge using an EXACT brand color via arbitrary value:
       bg-[#1da1f2] text-white (plus px-3 py-1 rounded-full text-sm inline-block) -->
  <span>Verified</span>

  <!-- TODO 4: apply your custom card-shadow utility to this card -->
  <div class="max-w-sm bg-white rounded-2xl p-6">Custom shadow via @utility</div>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs.
2. Resize the window and watch the arbitrary `auto-fill` grid reflow columns — the thing that needed a media query in Section 1 is now one class.
3. Confirm `hover:card-shadow` works, proving your `@utility` supports variants.
4. Commit on a branch.

**Done looks like:** an auto-filling gallery, an exact-brand badge, and a custom `@utility` that behaves like any built-in class.

## Judgment call

Arbitrary values are an escape hatch, not a default. Prefer the scale and tokens; reach for `[...]` for true one-offs. Overusing arbitrary values recreates the "arbitrary pixel drift" pain from Section 1.

---

Next: [Plugins: Forms, Typography & Writing Your Own](Tailwind-Plugins) →
