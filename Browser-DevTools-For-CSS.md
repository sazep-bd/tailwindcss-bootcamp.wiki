# Browser DevTools for CSS

> **Section 0 · Chapter 3**

Your browser's DevTools are the single most useful tool for learning CSS. You can see every rule applied to an element, which ones win, what's being overridden, and edit values live. Master this now and every later chapter gets easier.

## Open DevTools

- **Chrome / Edge:** `F12` or right-click → **Inspect**
- **Firefox:** `F12` or right-click → **Inspect**
- **Safari:** enable the Develop menu in Settings → Advanced, then right-click → **Inspect Element**

## The panels that matter for CSS

### Elements / Inspector
Shows the live DOM tree. Click any element to select it. The selected element's styles appear in the **Styles** pane.

### Styles pane
This is where you'll live. It shows:

- Every CSS rule matching the element, **top rule wins**.
- **Struck-through** properties are overridden by a more specific or later rule — this is how you *see* the cascade and specificity in action.
- A checkbox next to each property to toggle it on/off.
- Editable values: click any value and type a new one to preview instantly.

### Computed pane
The final, resolved value of every property after the cascade settles. When you're not sure which rule won, this tells you the answer.

### Box model diagram
At the bottom of Computed (or Layout in Firefox) you'll see the nested box: **content → padding → border → margin**. Hover each ring to highlight it on the page. This makes the box model concrete.

## Run it

There's nothing to install. Create a scratch file to practice on.

**`00-devtools/index.html`** (boilerplate — complete the TODOs):

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>DevTools practice</title>
    <style>
      .card { padding: 16px; border: 2px solid #ccc; margin: 24px; }
      .card { border-color: rebeccapurple; }   /* which border-color wins? */
      p { color: gray; }
      .card p { color: black; }                /* which color wins? */
    </style>
  </head>
  <body>
    <div class="card">
      <p>Inspect me.</p>
    </div>
  </body>
</html>
```

Open it, right-click the paragraph → **Inspect**, then:

1. **TODO 1:** In the Styles pane, find the two `color` rules on the `<p>`. Which one is struck through? Explain why using specificity.
2. **TODO 2:** Find the two `.card` `border-color` rules. Which wins, and why? (Hint: same specificity — what breaks the tie?)
3. **TODO 3:** Hover the box model diagram and identify the `24px` margin ring and the `16px` padding ring.
4. **TODO 4:** Double-click the padding value and change `16px` to `40px`. Watch the page reflow live.

## Handy tricks

- **Toggle a state** (`:hover`, `:focus`): in the Styles pane click `:hov` and check the pseudo-class. Great for styling hover effects without chasing your mouse.
- **Color picker:** click the little color swatch next to any color value.
- **Search all styles:** `Cmd/Ctrl + F` inside the Styles pane.
- **Device toolbar:** the phone/tablet icon simulates screen sizes — you'll use this constantly in the responsive chapters.

## Your turn

Do all four TODOs above. Write your answers to TODO 1 and TODO 2 as comments at the bottom of the HTML file, then commit.

**Done looks like:** you can point at any element on any website and explain which CSS rules apply and why, using nothing but DevTools.

---

Next up, we start writing CSS by hand: [How CSS Works](CSS-How-It-Works) →
