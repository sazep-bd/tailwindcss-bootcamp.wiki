# Layout with Grid

> **Section 1 · Chapter 4**

Where flexbox is one-dimensional, **CSS Grid** is two-dimensional — rows *and* columns at once. It's the tool for page layouts, image galleries, dashboards, and any design that lines up on a grid. As with flexbox, Tailwind wraps these exact properties in utilities.

## The mental model

Set `display: grid` on the container and define the tracks (columns/rows).

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* three equal columns */
  gap: 16px;
}
```

- `1fr` = one **fraction** of the free space. `repeat(3, 1fr)` = three equal columns.
- `gap` spaces both rows and columns — no margins needed.

## Responsive grid without media queries

This one line makes a gallery that fits as many columns as will fit, each at least 200px:

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}
```

Resize the window and columns appear/disappear automatically. Powerful — and worth appreciating how much plumbing that hides.

## Placing items across tracks

```css
.feature {
  grid-column: span 2;   /* this item spans two columns */
}
```

## Named areas (great for page layouts)

```css
.layout {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
    "sidebar header"
    "sidebar main";
}
.sidebar { grid-area: sidebar; }
.header  { grid-area: header; }
.main    { grid-area: main; }
```

## Run it

```
04-css-grid/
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
    <title>Grid</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <section class="gallery">
      <div class="tile feature">Featured</div>
      <div class="tile">2</div>
      <div class="tile">3</div>
      <div class="tile">4</div>
      <div class="tile">5</div>
      <div class="tile">6</div>
    </section>
  </body>
</html>
```

**`styles.css`** (boilerplate — complete the TODOs):

```css
*, *::before, *::after { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; margin: 0; padding: 24px; }

.gallery {
  /* TODO 1: make a responsive grid using
     repeat(auto-fill, minmax(180px, 1fr)) and a 16px gap */
}

.tile {
  background: #ecfeff;
  border: 1px solid #a5f3fc;
  border-radius: 12px;
  padding: 40px;
  text-align: center;
  font-weight: 600;
}

.feature {
  /* TODO 2: make the featured tile span 2 columns and give it a different background */
}
```

## Your turn

1. Complete both TODOs.
2. Resize the browser slowly. Watch columns rearrange with **zero media queries** — that's `auto-fill` + `minmax`.
3. Experiment: change `auto-fill` to `auto-fit` and note the difference when there are few items.
4. Bonus: rebuild the tiles as a fixed `repeat(3, 1fr)` grid and feel how it's less flexible than the `auto-fill` version.
5. Commit on a branch.

**Done looks like:** a gallery that reflows column count on resize, with one featured tile spanning two columns.

## Flexbox or Grid?

- **Flexbox:** content flows in one direction (navbars, toolbars, button rows).
- **Grid:** you're arranging things in two dimensions or want explicit rows and columns (page layouts, galleries, dashboards).

You'll use both constantly, often nested inside each other.

---

Next: [Responsive Design & Media Queries](CSS-Responsive) →
