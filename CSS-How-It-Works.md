# How CSS Works: The Cascade, Specificity & the Box Model

> **Section 1 · Chapter 1**

Before any framework, you need to understand what CSS actually does. Three ideas explain 90% of "why is my style not applying?": **the cascade**, **specificity**, and **the box model**. This chapter is plain CSS on purpose — no tooling, just a file you open in the browser.

## The cascade: last relevant rule wins

When multiple rules set the same property on the same element, CSS picks a winner using, in order:

1. **Importance** (`!important` beats normal — avoid it).
2. **Specificity** (how targeted the selector is).
3. **Source order** (later rules beat earlier ones when specificity ties).

## Specificity: how "targeted" a selector is

A rough scoring, higher wins:

| Selector type | Example | Weight |
|--------------|---------|--------|
| Inline style | `style="..."` | 1000 |
| ID | `#header` | 100 |
| Class, attribute, pseudo-class | `.card`, `[type=text]`, `:hover` | 10 |
| Element, pseudo-element | `div`, `::before` | 1 |

So `.card p` (10 + 1 = 11) beats `p` (1). Understanding this saves you from the "why won't it change?!" trap and, importantly, from reaching for `!important`.

## The box model: every element is a box

From the inside out: **content → padding → border → margin**.

By default, `width` sets only the *content* width, so padding and border are *added on top* — a classic surprise. The fix everyone uses:

```css
*, *::before, *::after { box-sizing: border-box; }
```

Now `width` includes padding and border. Tailwind applies this reset for you later; here you do it yourself.

## Run it

Create the folder and open the file in your browser (or Live Server).

```
01-css-how-it-works/
├─ index.html
└─ styles.css
```

**`index.html`** (complete — no TODOs):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>How CSS works</title>
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <div class="box" id="special">
      <p>Resize me and inspect my box.</p>
    </div>
  </body>
</html>
```

**`styles.css`** (boilerplate — complete the TODOs):

```css
/* TODO 1: add the border-box reset for *, *::before, *::after */

body {
  font-family: system-ui, sans-serif;
  margin: 0;
  padding: 24px;
}

.box {
  width: 300px;
  padding: 20px;
  border: 4px solid #4f46e5;
  /* TODO 2: add a 16px margin and a light background so you can see the box rings */
  background: #eef;
}

/* Two competing rules — predict the winner before you look */
.box { color: gray; }
#special { color: crimson; }        /* TODO 3: which color wins? add a comment explaining why */
```

## Your turn

1. Complete the three TODOs.
2. Open DevTools, select `.box`, and use the box model diagram to confirm your padding, border, and margin.
3. Temporarily remove the `border-box` reset. Watch the box get *wider* than 300px. Put it back. That difference is the box model.
4. Commit on a branch: `git switch -c chapter/css-how-it-works`.

**Done looks like:** you can predict which of two conflicting rules wins *before* opening DevTools, and you can explain why the border-box reset matters.

---

Next: [Selectors, Colors & Typography](CSS-Selectors-Typography) →
