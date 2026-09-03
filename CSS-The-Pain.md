# The Pain: A Real Card Component in Plain CSS

> **Section 1 · Chapter 6**

You now know enough CSS to build real things. This chapter is deliberately a little frustrating. You'll build a responsive **product card grid** in plain CSS — the kind of component you'd ship at work — and along the way you'll hit every pain point that Tailwind was designed to fix. In the next section you'll rebuild this exact component with Tailwind and feel the difference.

## What you'll build

A responsive grid of product cards. Each card has an image area, a title, a price, a description, a rating, and a button. It has hover states and adapts across three breakpoints.

## Run it

```
06-css-the-pain/
├─ index.html
└─ styles.css
```

**`index.html`** (complete — you write only CSS):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Product cards (plain CSS)</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <main class="product-grid">
      <article class="product-card">
        <div class="product-card__media"></div>
        <div class="product-card__body">
          <h3 class="product-card__title">Wireless Headphones</h3>
          <p class="product-card__price">$129</p>
          <p class="product-card__desc">Over-ear, 30-hour battery, noise cancelling.</p>
          <div class="product-card__rating">★★★★☆</div>
          <button class="product-card__btn">Add to cart</button>
        </div>
      </article>
      <!-- imagine 8 more of these, each needing the exact same class soup -->
    </main>
  </body>
</html>
```

**`styles.css`** (boilerplate — complete the TODOs):

```css
*, *::before, *::after { box-sizing: border-box; }
body { font-family: system-ui, sans-serif; margin: 0; padding: 24px; background: #f8fafc; }

.product-grid {
  display: grid;
  grid-template-columns: 1fr;         /* mobile */
  gap: 20px;
  max-width: 1100px;
  margin: 0 auto;
}

/* TODO 1: 2 columns at >=640px, 3 columns at >=1024px (two media queries) */

.product-card {
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  overflow: hidden;
  /* TODO 2: add a subtle box-shadow, and a transition so the hover feels smooth */
}

/* TODO 3: on hover, lift the card (translateY) and deepen the shadow */

.product-card__media {
  height: 160px;
  background: linear-gradient(135deg, #a5b4fc, #6366f1);
}

.product-card__body { padding: 16px; }

.product-card__title {
  margin: 0 0 4px;
  font-size: 18px;
  font-weight: 700;
  color: #111827;
}

.product-card__price {
  margin: 0 0 8px;
  font-weight: 700;
  color: #4f46e5;
}

.product-card__desc {
  margin: 0 0 12px;
  font-size: 14px;
  line-height: 1.5;
  color: #6b7280;
}

.product-card__rating { color: #f59e0b; margin-bottom: 12px; }

.product-card__btn {
  width: 100%;
  padding: 10px 16px;
  border: none;
  border-radius: 10px;
  background: #4f46e5;
  color: white;
  font-weight: 600;
  cursor: pointer;
  /* TODO 4: add a transition, then a :hover rule that darkens the background */
}
```

## Your turn

1. Complete all four TODOs so the grid is responsive and the card + button have smooth hover states.
2. Duplicate the `<article>` in the HTML eight times so you have a full grid.
3. Commit on a branch.

**Done looks like:** a responsive product grid with lifting cards and a hover-darkening button, matching a design you'd ship at a job.

## Now count the pain

Look back at what that cost. Write these observations in a comment at the top of `styles.css`:

1. **Naming overhead.** You invented `product-card`, `product-card__media`, `product-card__body`, `product-card__title`, `product-card__price`, `product-card__desc`, `product-card__rating`, `product-card__btn`. Eight names for one component, and you had to keep them in sync between HTML and CSS.
2. **File-flipping.** Every change meant jumping between `index.html` and `styles.css` to remember the right class name.
3. **Breakpoint repetition.** The grid rule was written three times across two media queries.
4. **Fear of deletion.** If you remove this card later, is `.product-card__rating` used anywhere else? You can't easily tell, so dead CSS piles up.
5. **No constraints.** You picked `16px`, `18px`, `20px`, `160px` freely. Multiply that across a team and your spacing and colors drift into inconsistency.
6. **Global scope.** These class names are global. On a bigger site, `.title` or `.card` from another file could collide.

## The pitch for Section 2

Tailwind attacks every one of these:

| Pain | Tailwind's answer |
|------|-------------------|
| Inventing class names | Use utility classes; stop naming |
| Flipping between files | Styles live right on the element in the HTML |
| Repeating breakpoints | `md:` / `lg:` prefixes inline |
| Dead CSS | Only classes you use ship to production |
| Arbitrary values | A constrained design scale by default |
| Global collisions | Utilities are global *by design* and never conflict |

Keep this chapter open. In [Rebuild the Card (No More Pain)](Tailwind-Rebuild-Card) you'll build the identical component with Tailwind and compare line counts.

---

Next: [Set Up Tailwind CSS](Tailwind-Setup) →
