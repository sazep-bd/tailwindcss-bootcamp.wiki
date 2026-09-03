# Accessibility with Tailwind

> **Section 5 · Chapter 2**

Accessibility (a11y) means your UI works for everyone: keyboard users, screen-reader users, people with low vision, people who dislike motion. It's a legal requirement in many contexts and a basic mark of professionalism. Tailwind gives you utilities that make accessible UI easy — if you use them deliberately.

## Focus states: never remove, always show

The single most common a11y bug is invisible focus. Keyboard users navigate with Tab; they must *see* where they are.

```html
<!-- Good: a clear focus ring -->
<button class="focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 focus-visible:ring-offset-2">
  Save
</button>
```

- Use `focus-visible:` so the ring shows for keyboard focus but not mouse clicks.
- If you remove the default outline with `focus:outline-none`, you **must** add a visible replacement (`ring`).

## Color contrast

Text must contrast enough against its background (WCAG AA: 4.5:1 for normal text, 3:1 for large text). `text-slate-400` on `bg-white` often fails; `text-slate-600`/`700` passes. Check with DevTools' contrast checker or an online tool.

> Full WCAG conformance can't be proven by a color check alone — it needs testing with real assistive technology and expert review. Treat contrast utilities as necessary, not sufficient.

## Screen-reader-only text

Sometimes you need text for screen readers that's visually hidden — like a label for an icon-only button. Tailwind's `sr-only` does exactly that:

```html
<button>
  <svg><!-- close icon --></svg>
  <span class="sr-only">Close dialog</span>
</button>
```

`not-sr-only` reveals it again (e.g. at a breakpoint).

## Reduced motion

Respect users who disable animations:

```html
<div class="animate-bounce motion-reduce:animate-none"></div>
<a class="transition motion-reduce:transition-none"></a>
```

## Semantic HTML first, utilities second

Tailwind styles elements; it doesn't make them accessible. Use the right element:

- Real `<button>` for actions, real `<a href>` for navigation (not a styled `<div>`).
- `<label>` tied to inputs (`for`/`id` or wrapping).
- Landmarks: `<header> <nav> <main> <footer>`.
- Alt text on meaningful images; `alt=""` on decorative ones.

No utility can fix a `<div onclick>` masquerading as a button.

## Run it

```bash
npm create vite@latest 41-accessibility -- --template vanilla
cd 41-accessibility && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="min-h-screen bg-white p-8">
  <main class="max-w-md mx-auto space-y-6">

    <!-- TODO 1: give this button a visible keyboard focus ring using
         focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 focus-visible:ring-offset-2 -->
    <button class="px-4 py-2 rounded-lg bg-indigo-600 text-white">Primary action</button>

    <!-- TODO 2: this icon-only button needs an accessible name.
         Add a <span class="sr-only">Close</span> inside it. -->
    <button class="w-9 h-9 rounded-full bg-slate-200 grid place-items-center" aria-label="">
      ✕
    </button>

    <!-- TODO 3: fix the contrast — change this muted text from text-slate-400
         to a shade that meets AA on white (try text-slate-600) -->
    <p class="text-slate-400">Important note that must be readable.</p>

    <!-- TODO 4: label properly — connect the label and input with matching for/id -->
    <div>
      <label>Email</label>
      <input type="email" class="mt-1 w-full rounded-lg border border-slate-300
             focus:border-indigo-500 focus-visible:ring-2 focus-visible:ring-indigo-500" />
    </div>
  </main>
  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs.
2. Put your mouse away and Tab through the page. Every interactive element must show a clear focus ring, in order.
3. Run the page through your browser's built-in accessibility audit (Chrome DevTools → Lighthouse → Accessibility). Aim for a high score and read any flagged issues.
4. Commit on a branch.

**Done looks like:** every control is reachable and visibly focusable by keyboard, the icon button has an accessible name, text meets contrast, and inputs have associated labels.

## Why employers care

Accessibility is increasingly required by law and by procurement. A developer who bakes in focus states, contrast, labels, and reduced-motion by habit is lower-risk to hire. Mention it explicitly in your portfolio.

---

Next: [Performance: Purging, Bundle Size & Best Practices](Performance) →
