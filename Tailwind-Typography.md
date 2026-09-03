# Typography

> **Section 2 · Chapter 5**

Text is most of what users read, so getting typography right matters. Tailwind gives you a type scale, weights, line-height, tracking, and alignment as utilities. (Separately, the official **Typography plugin** styles long-form article content — you'll meet it in [Plugins](Tailwind-Plugins).)

## Font size (with sensible line-height built in)

```
text-xs   text-sm   text-base   text-lg   text-xl
text-2xl  text-3xl  text-4xl  text-5xl  text-6xl
```

Each size ships with a matching default `line-height`, so headings and body text read well without extra tuning.

## Weight

```
font-light  font-normal  font-medium  font-semibold  font-bold  font-extrabold
```

## Line height & letter spacing

```
leading-tight   leading-normal   leading-relaxed   /* line-height */
tracking-tight  tracking-normal  tracking-wide     /* letter-spacing */
```

## Alignment, transform, decoration

```
text-left  text-center  text-right
uppercase  lowercase  capitalize
underline  line-through  no-underline
truncate            /* one line + ellipsis */
line-clamp-3        /* clamp to 3 lines with ellipsis */
```

## Font family

Tailwind provides three stacks out of the box:

```
font-sans    (default UI font stack)
font-serif
font-mono
```

You'll learn to add custom fonts (e.g. from Google Fonts) in [Theming & Configuration](Tailwind-Theming-Config).

## Run it

```bash
npm create vite@latest 14-typography -- --template vanilla
cd 14-typography && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-white min-h-screen p-8">
  <article class="max-w-2xl mx-auto">
    <!-- TODO 1: eyebrow label — text-sm, font-semibold, uppercase, tracking-wide, text-indigo-600 -->
    <p>Engineering</p>

    <!-- TODO 2: headline — text-4xl, font-extrabold, tracking-tight, text-slate-900, mt-2 -->
    <h1>Typography that gets out of the way</h1>

    <!-- TODO 3: lede paragraph — text-lg, leading-relaxed, text-slate-600, mt-4 -->
    <p>
      Good type is a system of sizes, weights, and rhythm. Tailwind makes that
      system a set of classes you can apply without leaving your markup.
    </p>

    <!-- TODO 4: this preview should clamp to 2 lines with line-clamp-2, text-slate-500, mt-6 -->
    <p>
      This is a long teaser that should be cut off after two lines so the card
      layout stays tidy no matter how much text the author writes here and
      beyond, on and on and on and on and on.
    </p>
  </article>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs to build a clean article header with a clamped teaser.
2. Swap the headline to `text-5xl` and back; feel how the paired line-height keeps it readable.
3. Add `font-serif` to the article and compare the feel.
4. Commit on a branch.

**Done looks like:** an article intro with an eyebrow label, bold headline, relaxed lede, and a teaser that truncates cleanly at two lines.

---

Next: [Flexbox & Grid Utilities](Tailwind-Flex-Grid) →
