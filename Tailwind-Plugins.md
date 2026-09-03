# Plugins: Forms, Typography & Writing Your Own

> **Section 4 · Chapter 3**

Tailwind's official plugins solve two things utilities are awkward at: **styling long-form content** (the Typography plugin) and **making form controls look consistent** (the Forms plugin). This chapter installs both and shows how to register a plugin in v4.

## Registering a plugin in v4

In v4 you load a plugin from your CSS with `@plugin`:

```css
@import "tailwindcss";
@plugin "@tailwindcss/typography";
@plugin "@tailwindcss/forms";
```

Install the packages first:

```bash
npm install -D @tailwindcss/typography @tailwindcss/forms
```

## The Typography plugin: `prose`

Styling a blob of HTML you don't control (like rendered Markdown) with utilities is painful — you can't put classes on every `<p>` and `<h2>`. The `prose` class styles all of it at once with sensible defaults.

```html
<article class="prose lg:prose-xl">
  <h1>My Article</h1>
  <p>Beautifully styled paragraphs, lists, headings, code blocks…</p>
  <ul><li>Automatically spaced</li><li>and sized</li></ul>
</article>
```

Modifiers: `prose-lg` (bigger), `prose-slate` (color theme), `dark:prose-invert` (dark mode), `prose-a:text-indigo-600` (target specific elements).

## The Forms plugin

Native form controls (`<input>`, `<select>`, `<checkbox>`) render inconsistently across browsers and are hard to style. The Forms plugin gives them a clean, resettable base so your utilities actually take effect:

```html
<input type="text" class="rounded-lg border-slate-300 focus:border-indigo-500 focus:ring-indigo-500" />
<select class="rounded-lg border-slate-300"> ... </select>
<input type="checkbox" class="rounded text-indigo-600 focus:ring-indigo-500" />
```

## Writing your own plugin

For most needs, `@utility` (previous chapter) is enough. For advanced cases — generating a family of utilities programmatically — you can write a JS plugin and load it with `@plugin "./my-plugin.js"`. That's an edge case; know it exists and reach for it only when `@utility` and `@theme` can't express what you need.

## Run it

```bash
npm create vite@latest 32-plugins -- --template vanilla
cd 32-plugins && npm install
npm install tailwindcss @tailwindcss/vite
npm install -D @tailwindcss/typography @tailwindcss/forms
# wire up vite.config.js
npm run dev
```

**`src/style.css`** (boilerplate — complete the TODO):

```css
@import "tailwindcss";
/* TODO 1: register the typography and forms plugins with @plugin */
```

**`index.html`** (boilerplate — complete the TODOs):

```html
<body class="bg-white min-h-screen p-8">
  <div class="max-w-2xl mx-auto space-y-10">

    <!-- TODO 2: wrap this article in prose (add lg:prose-xl) so the raw HTML is styled -->
    <article>
      <h1>Why utility-first?</h1>
      <p>This paragraph, the heading, and the list below should all be styled
         automatically by the typography plugin — no per-element classes.</p>
      <ul><li>Consistent rhythm</li><li>Readable measure</li><li>Zero effort</li></ul>
    </article>

    <!-- a styled form (works nicely thanks to the forms plugin) -->
    <form class="space-y-4">
      <!-- TODO 3: style this input: w-full rounded-lg border-slate-300
           focus:border-indigo-500 focus:ring-indigo-500 -->
      <input type="email" placeholder="you@example.com" />

      <!-- TODO 4: style this checkbox row -->
      <label class="flex items-center gap-2">
        <input type="checkbox" class="rounded text-indigo-600 focus:ring-indigo-500" />
        Subscribe to updates
      </label>

      <button class="px-4 py-2 rounded-lg bg-indigo-600 text-white">Sign up</button>
    </form>
  </div>
  <script type="module" src="/src/main.js"></script>
</body>
```

## Your turn

1. Complete the four TODOs.
2. Toggle the `prose` class off in DevTools to see how unstyled the raw HTML is — that's what the plugin does for you.
3. Add `dark:prose-invert` and a `dark` class on `<html>` to see prose adapt to dark mode.
4. Commit on a branch.

**Done looks like:** an article that reads like a real blog post via `prose`, and a form whose inputs are clean and consistent thanks to the Forms plugin.

## Why this matters for jobs

Almost every real site has an article/blog/docs area and forms. `prose` and the Forms plugin are the standard, expected way to handle them in a Tailwind codebase — knowing them signals you've shipped real Tailwind.

---

Next: [Building a Component Library](Tailwind-Component-Library) →
