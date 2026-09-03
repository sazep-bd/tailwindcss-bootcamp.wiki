# Rebuild the Card (No More Pain)

> **Section 2 · Chapter 7**

Remember [The Pain](CSS-The-Pain)? You built a responsive product-card grid in plain CSS and listed six frustrations at the end. Now you'll rebuild the *identical* component with Tailwind and directly compare. This is the "aha" chapter.

## The goal

Same product-card grid: responsive (1 → 2 → 3 columns), hover lift, hover-darkening button. But this time:

- No separate CSS file to maintain
- No class names to invent
- Breakpoints inline
- Only used styles ship

## Run it

```bash
npm create vite@latest 16-rebuild-card -- --template vanilla
cd 16-rebuild-card && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss"; in src/style.css
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-50 min-h-screen p-6">
  <!-- TODO 1: responsive grid container.
       grid-cols-1 on mobile, sm:grid-cols-2, lg:grid-cols-3, gap-5,
       max-w-6xl mx-auto (you'll fully understand the sm:/lg: prefixes next chapter) -->
  <main>

    <!-- One card. Duplicate it a few times once it looks right. -->
    <!-- TODO 2: the <article> is the card:
         bg-white, rounded-2xl, overflow-hidden, shadow-sm,
         transition, hover:-translate-y-1, hover:shadow-lg -->
    <article>
      <div class="h-40 bg-gradient-to-br from-indigo-400 to-indigo-600"></div>
      <div class="p-4">
        <h3 class="text-lg font-bold text-slate-900">Wireless Headphones</h3>
        <p class="font-bold text-indigo-600 mt-1">$129</p>
        <p class="text-sm leading-relaxed text-slate-500 mt-2">
          Over-ear, 30-hour battery, noise cancelling.
        </p>
        <div class="text-amber-500 mt-3">★★★★☆</div>

        <!-- TODO 3: full-width button:
             w-full, mt-4, py-2.5, rounded-xl, bg-indigo-600, text-white, font-semibold,
             transition, hover:bg-indigo-700 -->
        <button>Add to cart</button>
      </div>
    </article>

    <!-- TODO 4: copy the <article> above 5 more times -->

  </main>
  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the TODOs and duplicate the card to fill the grid.
2. Confirm the grid goes 1 → 2 → 3 columns as you widen the window (use the device toolbar).
3. Confirm the card lifts on hover and the button darkens.
4. Commit on a branch.

**Done looks like:** the same product grid you built in Section 1, now with zero custom CSS.

## The comparison — write it in your README

Open your Section 1 `06-css-the-pain/styles.css` next to this. Then answer these in your commit message or a note:

| Pain from Section 1 | Gone? How? |
|---------------------|-----------|
| 8 invented class names | ✅ Zero class names invented |
| Flipping HTML ↔ CSS | ✅ Everything's in the HTML |
| Breakpoint rule written 3× | ✅ `sm:` / `lg:` prefixes, inline, once |
| Dead CSS risk | ✅ Delete the element, its styles vanish from the build |
| Arbitrary pixel values | ✅ Pulled from the spacing/color scale |
| Global name collisions | ✅ Utilities never collide |

Count the lines. The Tailwind version is one file. The plain-CSS version was HTML **plus** ~50 lines of CSS you had to name, scope, and keep in sync.

## The honest tradeoff

Tailwind isn't free of downsides, and a good engineer can name them:

- **Long class lists** in the markup. (Fixed by extracting components — [Reusing Styles](Tailwind-Reusing-Styles).)
- **A learning curve** on the class names. (Fades fast; IntelliSense helps.)
- **A build step** is required. (You set it up in Chapter 1.)

The trade most teams happily make: a bit of markup verbosity in exchange for speed, consistency, and no dead CSS. Now you can argue both sides in an interview.

---

You've got the fundamentals. Next section makes Tailwind *sing*: [Responsive Design the Tailwind Way](Tailwind-Responsive) →
