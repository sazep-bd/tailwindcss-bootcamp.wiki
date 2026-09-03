# Utility-First: The Mental Model

> **Section 2 · Chapter 2**

Tailwind's core idea is **utility-first**: instead of writing custom CSS rules, you compose designs from small, single-purpose classes applied directly in your markup. `p-4` sets padding. `flex` sets `display: flex`. `text-center` centers text. You build up complex components by stacking these primitives.

## The shift in thinking

**Vanilla CSS (Section 1):**

```html
<button class="btn primary">Save</button>
```
```css
.btn { padding: 8px 16px; border-radius: 8px; font-weight: 600; }
.btn.primary { background: #4f46e5; color: white; }
```

**Tailwind:**

```html
<button class="px-4 py-2 rounded-lg font-semibold bg-indigo-600 text-white">
  Save
</button>
```

No separate file. No class name to invent. No jumping back and forth. The styling *is* the markup.

## "Isn't this just inline styles?"

The most common objection. It isn't, and the differences matter:

| | Inline `style=""` | Tailwind utilities |
|--|-------------------|--------------------|
| Design constraints | None — any value | Constrained scale (spacing, colors, type) |
| Responsive / hover / focus | Impossible inline | `md:`, `hover:`, `focus:` prefixes |
| Reuse | Copy-paste strings | Copy-paste, or extract a component |
| Caching | Inflates HTML | Shared, cached CSS file |

Utilities pull from a **design system** (a fixed spacing scale, a curated color palette). That constraint is a feature — it stops the "is it 13px or 14px?" drift you felt in Section 1.

## Reading a class name

Most utilities follow `property-value`:

- `p-4` → padding, scale step 4 (= `1rem` = 16px)
- `mt-2` → margin-top, step 2 (= `0.5rem` = 8px)
- `text-lg` → font-size large
- `bg-red-500` → background, red, shade 500
- `rounded-md` → medium border-radius

Once you learn the pattern, you can guess most class names — and IntelliSense fills in the rest.

## Run it

```bash
npm create vite@latest 11-utility-first -- --template vanilla
cd 11-utility-first && npm install
npm install tailwindcss @tailwindcss/vite
# add the plugin to vite.config.js and @import "tailwindcss"; to src/style.css (as in Chapter 1)
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="p-8 bg-slate-100">
  <!-- Build a "profile chip" using ONLY utility classes -->
  <div class="flex items-center gap-3 bg-white rounded-full p-2 pr-5 w-max shadow">
    <div class="w-10 h-10 rounded-full bg-indigo-500"></div>
    <div>
      <!-- TODO 1: name — make it font-semibold and text-slate-800 -->
      <p>Ada Lovelace</p>
      <!-- TODO 2: role — make it text-sm and text-slate-500 -->
      <p>Software Engineer</p>
    </div>
  </div>

  <!-- TODO 3: build a button below with these ideas:
       mt-6 inline-block px-4 py-2 rounded-lg bg-indigo-600 text-white font-semibold -->

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the three TODOs using only utility classes — write no custom CSS.
2. Notice you never left the HTML file and never invented a class name.
3. Try changing `gap-3` to `gap-6`, `rounded-full` to `rounded-lg` — feel how fast iteration is.
4. Commit on a branch.

**Done looks like:** a polished profile chip and a button, built entirely from utilities, with zero lines in your CSS file beyond the `@import`.

## When utilities get long

Yes, class lists can grow long. That's a real tradeoff. The answers — which you'll learn later — are:

- **Extract a component** (a function/partial that returns the markup) so the long class list lives in one place — [Reusing Styles](Tailwind-Reusing-Styles).
- Use `@apply` sparingly to bundle utilities into a class — same chapter.

For now, lean into long class lists. Readability comes with familiarity.

---

Next: [Spacing, Sizing & the Box Model](Tailwind-Spacing-Sizing) →
