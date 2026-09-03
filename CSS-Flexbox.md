# Layout with Flexbox

> **Section 1 · Chapter 3**

Flexbox lays out items in **one dimension** — a row or a column — and distributes space between them. It's the tool for navbars, button groups, card rows, and centering. Learn it in plain CSS here; Tailwind's flex utilities map one-to-one onto these properties.

## The mental model

You have a **flex container** (the parent) and **flex items** (the children). Set `display: flex` on the parent, then control alignment with a handful of properties.

```css
.container {
  display: flex;
  flex-direction: row;         /* row (default) | column */
  justify-content: space-between; /* main axis: start | center | space-between | space-around */
  align-items: center;         /* cross axis: stretch | center | start | end */
  gap: 16px;                   /* space between items — no more margin hacks */
  flex-wrap: wrap;             /* let items wrap to the next line */
}
```

On the items:

```css
.item {
  flex: 1;          /* grow to fill available space equally */
  flex: 0 0 200px;  /* don't grow, don't shrink, base width 200px */
}
```

> **Axes matter.** `justify-content` works along the **main axis** (the direction of `flex-direction`), and `align-items` works along the **cross axis**. Flip `flex-direction` to `column` and the two swap roles. This trips up everyone at first.

## The classic: perfect centering

```css
.center {
  display: flex;
  justify-content: center;   /* horizontal */
  align-items: center;       /* vertical */
  min-height: 100vh;
}
```

Before flexbox, vertical centering was genuinely hard. Remember that.

## Run it

```
03-css-flexbox/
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
    <title>Flexbox</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <header class="navbar">
      <div class="logo">Acme</div>
      <nav class="nav-links">
        <a href="#">Home</a>
        <a href="#">Pricing</a>
        <a href="#">About</a>
      </nav>
      <button class="cta">Sign up</button>
    </header>

    <main class="cards">
      <div class="card">One</div>
      <div class="card">Two</div>
      <div class="card">Three</div>
    </main>
  </body>
</html>
```

**`styles.css`** (boilerplate — complete the TODOs):

```css
*, *::before, *::after { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; margin: 0; padding: 24px; }

.navbar {
  /* TODO 1: make this a flex row. Push the logo left, nav center-ish,
     and the button to the far right, vertically centered. Use gap. */
  border-bottom: 1px solid #e5e7eb;
  padding: 12px 0;
}

.nav-links {
  /* TODO 2: lay the links out in a row with a gap; remove default anchor spacing issues */
}
.nav-links a { text-decoration: none; color: #374151; }

.cta { margin-left: auto; padding: 8px 16px; } /* margin-left:auto is a flex trick — why does it work? */

.cards {
  /* TODO 3: flex row, gap 16px, wrap on small screens */
  margin-top: 24px;
}
.card {
  /* TODO 4: each card should grow equally to fill the row (flex: 1),
     with a min-width so they wrap nicely */
  padding: 32px;
  background: #eef2ff;
  border-radius: 12px;
  text-align: center;
}
```

## Your turn

1. Complete the four TODOs so the navbar spaces itself correctly and the three cards share the row equally.
2. In DevTools, add `flex-direction: column` to `.navbar` and watch `justify-content` and `align-items` swap axes. Undo it.
3. Answer in a comment: why does `margin-left: auto` push the button to the right in a flex row?
4. Commit on a branch.

**Done looks like:** a navbar with logo left / button right, and three equal cards that wrap to a column when the window gets narrow.

---

Next: [Layout with Grid](CSS-Grid) →
