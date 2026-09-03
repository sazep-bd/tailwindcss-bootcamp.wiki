# States & Variants: hover, focus, group, peer

> **Section 3 · Chapter 2**

Interactive UI needs styles that respond to state: hover, focus, active, disabled. In plain CSS you wrote separate `:hover` rules. In Tailwind you add a **variant prefix** to the utility itself: `hover:bg-indigo-700`. This chapter covers the variants you'll use every day, plus the powerful `group` and `peer` patterns.

## The everyday variants

```html
<button class="bg-indigo-600 hover:bg-indigo-700 active:bg-indigo-800 text-white">
  Save
</button>

<input class="border focus:ring-2 focus:ring-indigo-500 focus:border-indigo-500" />

<button class="disabled:opacity-50 disabled:cursor-not-allowed" disabled>Wait</button>
```

Common state variants: `hover:` `focus:` `active:` `focus-visible:` `disabled:` `checked:` `visited:` `first:` `last:` `odd:` `even:`.

They **stack** with responsive prefixes, order is `responsive:state:`:

```html
<button class="bg-slate-200 md:hover:bg-slate-300"> ... </button>
```

## `group`: style a child based on the parent's state

Put `group` on a parent, then use `group-hover:` (etc.) on children. Hovering the parent restyles the children.

```html
<a href="#" class="group block p-4 rounded-xl hover:bg-indigo-600">
  <h3 class="font-bold text-slate-900 group-hover:text-white">Title</h3>
  <p class="text-slate-500 group-hover:text-indigo-100">Description</p>
</a>
```

Hover anywhere on the card and the title + description recolor together. This is how you build hover states for whole cards.

## `peer`: style a sibling based on another sibling's state

Mark an element `peer`, then style a **later sibling** with `peer-*` variants. Perfect for form validation and custom inputs.

```html
<input type="email" class="peer border rounded p-2" placeholder="Email" required />
<p class="mt-1 text-sm text-red-600 hidden peer-invalid:block">
  Please enter a valid email.
</p>
```

The error only appears when the input is `:invalid`. No JavaScript.

> `peer` only styles elements that come **after** the peer in the markup (a CSS sibling-combinator limitation). Put the peer before the thing that reacts to it.

## Run it

```bash
npm create vite@latest 21-states -- --template vanilla
cd 21-states && npm install && npm install tailwindcss @tailwindcss/vite
# wire up vite.config.js + @import "tailwindcss";
npm run dev
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-slate-100 min-h-screen p-8 space-y-8">

  <!-- TODO 1: button with hover + focus states:
       px-4 py-2 rounded-lg bg-indigo-600 text-white
       hover:bg-indigo-700 focus:outline-none focus:ring-2 focus:ring-indigo-400 -->
  <button>Hover & focus me</button>

  <!-- group: a whole card that reacts to hover -->
  <a href="#" class="group block max-w-sm p-5 bg-white rounded-xl shadow hover:bg-indigo-600 transition">
    <!-- TODO 2: title turns white on group-hover -->
    <h3 class="font-bold text-slate-900">Interactive card</h3>
    <!-- TODO 3: this text turns indigo-100 on group-hover -->
    <p class="text-slate-500 mt-1">Hover anywhere on the card.</p>
  </a>

  <!-- peer: live validation with no JS -->
  <div class="max-w-sm">
    <input type="email" required placeholder="you@example.com"
           class="peer w-full border rounded-lg p-2" />
    <!-- TODO 4: hidden by default, shown via peer-invalid:block. text-sm text-red-600 mt-1 -->
    <p class="hidden">Enter a valid email address.</p>
  </div>

  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs.
2. Tab to the button with your keyboard — the `focus:ring` should appear (this is also an accessibility win, more in [Accessibility](Accessibility)).
3. Hover the card and confirm both text elements recolor together via `group-hover`.
4. Type an invalid then valid email and watch the `peer-invalid` message toggle.
5. Commit on a branch.

**Done looks like:** a button with distinct hover/focus states, a card whose contents respond to hovering the parent, and a JS-free validation message driven by `peer`.

---

Next: [Dark Mode](Tailwind-Dark-Mode) →
