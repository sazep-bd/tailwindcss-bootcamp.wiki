# Transitions & Animations

> **Section 3 · Chapter 5**

Motion makes an interface feel alive and responsive. Tailwind gives you transitions, transforms, and a set of ready-made animations as utilities — plus a clean way to define your own. Used tastefully, motion is a hallmark of polished, professional UI.

## Transitions

A transition smoothly interpolates a property when its value changes (e.g. on hover).

```html
<button class="bg-indigo-600 hover:bg-indigo-700 transition duration-200 ease-out">
  Smooth
</button>
```

- `transition` — transition common properties (color, background, etc.)
- `transition-colors` / `transition-transform` / `transition-opacity` — target specific properties
- `duration-150` `duration-300` `duration-500` — how long
- `ease-in` `ease-out` `ease-in-out` — the timing curve
- `delay-100` — wait before starting

## Transforms

```html
<div class="hover:scale-105 hover:-translate-y-1 hover:rotate-3 transition"> ... </div>
```

- `scale-105` — grow to 105%
- `-translate-y-1` — move up
- `rotate-3` — tilt
- `origin-center` / `origin-top-left` — transform origin

The card-lift you used earlier is just `transition hover:-translate-y-1 hover:shadow-lg`.

## Built-in animations

```html
<span class="animate-spin">⏳</span>     <!-- loaders -->
<span class="animate-pulse">Loading…</span> <!-- skeleton placeholders -->
<span class="animate-bounce">↓</span>     <!-- attention -->
```

## Custom keyframe animations (v4, in CSS)

Define keyframes and register an animation name in your stylesheet via `@theme`:

```css
@import "tailwindcss";

@theme {
  --animate-fade-in: fade-in 0.4s ease-out;
}

@keyframes fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
```

Now `animate-fade-in` is a real utility you can use anywhere.

## Accessibility: respect reduced motion

Some users disable animations for comfort. Honor that with the `motion-reduce` variant:

```html
<div class="animate-bounce motion-reduce:animate-none"> ... </div>
```

More on this in [Accessibility](Accessibility).

## Run it

```bash
npm create vite@latest 24-motion -- --template vanilla
cd 24-motion && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODO):

```css
@import "tailwindcss";

/* TODO 1: register a custom --animate-fade-in in @theme and define its @keyframes
   (fade + slide up), as shown above. */
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-100 min-h-screen p-8 space-y-8">

  <!-- TODO 2: button with smooth hover:
       transition duration-200 hover:bg-indigo-700 hover:scale-105
       (base: px-4 py-2 rounded-lg bg-indigo-600 text-white) -->
  <button>Press me</button>

  <!-- TODO 3: card that lifts on hover:
       transition hover:-translate-y-1 hover:shadow-xl
       (base: max-w-sm bg-white rounded-xl shadow p-6) -->
  <div>Hover to lift</div>

  <!-- TODO 4: apply your custom animate-fade-in to this element -->
  <div class="max-w-sm bg-white rounded-xl shadow p-6">I fade in on load</div>

  <!-- loaders -->
  <div class="flex items-center gap-4">
    <span class="inline-block w-6 h-6 rounded-full border-2 border-indigo-600 border-t-transparent animate-spin"></span>
    <span class="animate-pulse text-slate-500">Loading…</span>
  </div>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs.
2. Reload to see `animate-fade-in` play; confirm the button and card feel smooth, not abrupt.
3. Add `motion-reduce:transition-none` to the button, enable "reduce motion" in your OS/DevTools, and confirm it respects the setting.
4. Commit on a branch.

**Done looks like:** a button and card with smooth, tasteful motion, a custom fade-in on load, working loaders, and reduced-motion respected.

## Taste note

Keep durations short (150–300ms), animate `transform`/`opacity` (they're cheap for the browser), and don't animate everything. Subtle motion reads as "professional"; excessive motion reads as "distracting."

---

That's intermediate Tailwind. Next we go advanced: [Theming & Configuration](Tailwind-Theming-Config) →
