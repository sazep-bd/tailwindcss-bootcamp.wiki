# Tailwind in the Real World: Frameworks & Ecosystem

> **Section 5 · Chapter 4**

You've learned Tailwind with plain HTML + Vite to keep the focus on CSS. In industry, Tailwind almost always rides alongside a JavaScript framework and a component library. This chapter maps the ecosystem so you walk into a job knowing where Tailwind fits and what surrounds it.

## Tailwind + the major frameworks

The setup differs slightly per framework, but the classes are identical. Once you know Tailwind, you know it everywhere.

| Framework | How Tailwind attaches | Notes |
|-----------|----------------------|-------|
| **React (Vite)** | `@tailwindcss/vite` plugin | Same setup you learned; classes go in JSX `className` |
| **Next.js** | PostCSS or the Vite plugin depending on setup | The dominant React framework in job postings |
| **Vue / Nuxt** | Vite plugin | Classes in `class` on template elements |
| **SvelteKit** | Vite plugin | Same idea |
| **Astro** | Official Tailwind integration | Great for content sites |

> In React/JSX you write `className="..."` instead of `class="..."`, and you'll often build the variant-based components from [Component Library](Tailwind-Component-Library) as real `<Button>` components. Everything else you learned transfers directly.

## Component libraries built on Tailwind

You rarely build every component from scratch at work. These are the common Tailwind-based options — know the names:

| Library | What it is |
|---------|-----------|
| [shadcn/ui ↗](https://ui.shadcn.com) | Copy-paste React components you own and customize (very popular) |
| [Headless UI ↗](https://headlessui.com) | Unstyled, accessible behavior (modals, menus) you style with Tailwind |
| [daisyUI ↗](https://daisyui.com) | Prebuilt component classes on top of Tailwind |
| [Flowbite ↗](https://flowbite.com) / [Preline ↗](https://preline.co) | Component + template collections |

Descriptions rephrased from each project's own docs. _Rephrased for compliance with licensing restrictions._

**Headless + Tailwind** is the pattern worth understanding: a headless library provides the accessible *behavior* (focus trapping, keyboard nav, ARIA) and you provide the *look* with Tailwind classes. Best of both worlds.

## Where Tailwind sits in a real stack

```
Framework (React/Next/Vue) ── renders your components
        │
Component library (shadcn/Headless UI) ── behavior + accessibility
        │
Tailwind CSS ── the visual styling layer (your job to compose)
        │
Design tokens (@theme) ── the brand decisions
```

## Run it (optional, recommended)

Prove the transfer: scaffold a React app and add Tailwind. This is the exact setup most jobs use.

```bash
npm create vite@latest 43-react-tailwind -- --template react
cd 43-react-tailwind && npm install
npm install tailwindcss @tailwindcss/vite
```

**`vite.config.js`** (boilerplate — complete the TODO):

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

// TODO 1: add BOTH react() and tailwindcss() to plugins
export default defineConfig({ plugins: [] })
```

Add `@import "tailwindcss";` to `src/index.css`, then in `src/App.jsx`:

```jsx
export default function App() {
  return (
    // TODO 2: style this with className (not class!) — a centered card with Tailwind utilities
    <div className="">
      <h1>Tailwind works in React too</h1>
    </div>
  )
}
```

```bash
npm run dev
```

## Your turn

1. If you did the optional React setup, complete both TODOs and confirm your Tailwind knowledge transferred with only a `class` → `className` change.
2. Write a short note in your README: which framework you'd choose for a job and one sentence on how Tailwind attaches to it.
3. Skim the shadcn/ui and Headless UI sites so you recognize them in interviews.
4. Commit on a branch.

**Done looks like:** you can explain where Tailwind sits in a modern stack, name the common component libraries, and (optionally) you've run Tailwind inside React.

---

You're ready for the finale. Time to build an interactive showcase: [Build an Interactive Tailwind Playground (Job-Ready Showcase)](Capstone-Portfolio) →
