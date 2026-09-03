# Selectors, Colors & Typography

> **Section 1 · Chapter 2**

Most of day-to-day CSS is selecting the right elements and setting color and type. This chapter covers the selectors you'll actually use and the typography properties that make text readable — all in plain CSS so you know what Tailwind's utilities map to later.

## Selectors you'll actually use

```css
.btn            { }   /* class — your workhorse */
#main           { }   /* id — avoid for styling; too specific */
a               { }   /* element */
.card p         { }   /* descendant: any p inside .card */
.card > p       { }   /* direct child only */
button:hover    { }   /* state */
input:focus     { }   /* state */
li:first-child  { }   /* structural */
.btn.primary    { }   /* element with BOTH classes */
```

**Naming is a real problem here.** With plain CSS you invent class names (`.card`, `.card-title`, `.card-title--large`) and hope they don't collide across files. Teams adopt conventions like BEM to cope. Remember this friction — it's one of the pains Tailwind removes.

## Color: the formats

```css
color: #4f46e5;                 /* hex */
color: rgb(79 70 229);          /* rgb */
color: hsl(245 82% 59%);        /* hsl — easy to tweak lightness */
color: rgb(79 70 229 / 50%);    /* with alpha */
```

## Typography properties

```css
.text {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  font-size: 18px;
  font-weight: 600;
  line-height: 1.6;      /* unitless = multiple of font-size; best for body text */
  letter-spacing: 0.01em;
  text-align: left;
  color: #1f2937;
}
```

> **`rem` vs `px`:** `1rem` = the root font size (usually 16px). Using `rem` lets everything scale if the user changes their base font size — better for accessibility. Tailwind's spacing and text scales are built on `rem`.

## Run it

```
02-css-selectors/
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
    <title>Selectors & type</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <article class="card">
      <h2 class="card-title">Reading is a feature</h2>
      <p class="card-body">
        Good typography is invisible. Bad typography is a headache.
        <a href="#">Learn more</a>.
      </p>
      <button class="btn primary">Primary</button>
      <button class="btn">Secondary</button>
    </article>
  </body>
</html>
```

**`styles.css`** (boilerplate — complete the TODOs):

```css
*, *::before, *::after { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; margin: 0; padding: 32px; color: #1f2937; }

.card {
  max-width: 420px;
  padding: 24px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
}

/* TODO 1: style .card-title — font-size ~24px, font-weight 700, margin-top 0 */

.card-body {
  line-height: 1.6;
  /* TODO 2: set a comfortable font-size (16-18px) and a muted color (#4b5563) */
}

/* TODO 3: style links inside .card only (use a descendant selector) with your brand color */

.btn {
  padding: 8px 16px;
  border-radius: 8px;
  border: 1px solid #d1d5db;
  background: white;
  cursor: pointer;
}

/* TODO 4: .btn.primary — brand background, white text, no border. Note the DOUBLE class. */

/* TODO 5: add a hover state for .btn (darken the background slightly) */
```

## Your turn

1. Complete all five TODOs.
2. Notice how many class names you had to invent (`card`, `card-title`, `card-body`, `btn`, `primary`) and how the link selector had to be scoped so it didn't hit *every* link on the page.
3. Toggle the `:hover` state in DevTools' `:hov` panel to verify TODO 5 without hovering.
4. Commit on a branch.

**Done looks like:** a readable card with a styled title, body, brand-colored link, and two button variants where the primary button stands out.

---

Next: [Layout with Flexbox](CSS-Flexbox) →
