# Responsive Design & Media Queries

> **Section 1 · Chapter 5**

A site has to look right on a phone, a tablet, and a desktop. In plain CSS, the tool for that is the **media query**: a block of CSS that only applies when the screen matches a condition. This is powerful — and, as you'll feel, tedious to maintain by hand.

## Mobile-first media queries

Write your base styles for small screens, then layer on overrides as the screen gets wider using `min-width`:

```css
/* base: mobile */
.container { padding: 16px; }
.grid { display: grid; grid-template-columns: 1fr; gap: 12px; }

/* tablet and up */
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* desktop and up */
@media (min-width: 1024px) {
  .container { padding: 32px; }
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

**Mobile-first** (using `min-width`) is the industry default because it forces you to design the constrained case first and progressively enhance. Tailwind is mobile-first by design — its `md:` and `lg:` prefixes are exactly these `min-width` queries.

## The viewport meta tag (required)

Without this, mobile browsers pretend to be desktop-width and your media queries won't trigger:

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

## Common breakpoints

| Name | Width | Typical device |
|------|-------|----------------|
| sm | 640px | large phone |
| md | 768px | tablet |
| lg | 1024px | laptop |
| xl | 1280px | desktop |

These match Tailwind's defaults, so learning them now pays off.

## Feel the friction

Notice what a responsive layout costs in plain CSS: you write the rule once for the base, then **repeat the selector inside each media query** to override it. Change a class name and you must update it in several places. Now imagine a page with dozens of components. This repetition is a core pain point.

## Run it

```
05-css-responsive/
├─ index.html
└─ styles.css
```

**`index.html`** (complete):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Responsive</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div class="container">
      <div class="grid">
        <div class="cell">1</div>
        <div class="cell">2</div>
        <div class="cell">3</div>
        <div class="cell">4</div>
        <div class="cell">5</div>
        <div class="cell">6</div>
      </div>
    </div>
  </body>
</html>
```

**`styles.css`** (boilerplate — complete the TODOs):

```css
*, *::before, *::after { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; margin: 0; }

.container { padding: 16px; }
.grid { display: grid; grid-template-columns: 1fr; gap: 12px; }  /* mobile: 1 column */
.cell { background: #fef9c3; border-radius: 10px; padding: 32px; text-align: center; }

/* TODO 1: at min-width 768px, make .grid two columns */

/* TODO 2: at min-width 1024px, make .grid three columns and bump .container padding to 32px */
```

## Your turn

1. Complete both media queries.
2. Open DevTools' **device toolbar** and drag the width from 375px up to 1400px. Watch the grid go 1 → 2 → 3 columns at your breakpoints.
3. Count how many times you had to rewrite the `.grid` selector to change one property. Write the number in a comment. Keep that number in mind — Tailwind will collapse it into `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`.
4. Commit on a branch.

**Done looks like:** one column on a phone, two on a tablet, three on desktop, with the breakpoints visibly kicking in as you resize.

---

Next, we put it all together and *really* feel the pain: [The Pain: A Real Card Component in Plain CSS](CSS-The-Pain) →
