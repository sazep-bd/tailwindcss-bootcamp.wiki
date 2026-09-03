# Capstone: Build an Interactive Tailwind Playground (Job-Ready Showcase)

> **Section 6 · Final Chapter**

Everything comes together here. Instead of a static page, you'll build an **interactive Tailwind Playground** in React — a single app where visitors can *try* each area you learned: pick an animation and watch it run, drag a slider to change spacing, click a color to recolor a component, flip dark mode, resize a preview to see responsive breakpoints, and toggle hover/focus states. Every panel shows the **live component and the exact Tailwind classes** that produced it.

This is a stronger portfolio piece than a plain landing page: it proves you understand Tailwind deeply *and* can build stateful, interactive React UI. You'll deploy it and pin it on GitHub.

> **Assumes React knowledge.** We use React + Vite here (the rest of the bootcamp used vanilla JS to keep the focus on CSS). If you skipped the React setup in [Tailwind in Context](Tailwind-In-Context), skim it first. In JSX you write `className`, not `class`.

## What you'll build

A playground app with a sidebar and these interactive panels, each demoing one area:

1. **Animations** — pick an animation from a dropdown; the preview element plays it live.
2. **Spacing & Sizing** — sliders for padding, gap, and radius; watch a layout respond.
3. **Colors & Theme** — click swatches to set the primary color; the whole demo recolors via a token.
4. **States & Variants** — buttons that demonstrate hover / focus / active / disabled.
5. **Responsive** — resize the preview frame and see which breakpoint (`sm/md/lg`) is active.
6. **Dark Mode** — a switch that toggles the app's theme.

Each panel renders a **live preview** plus a **code box** showing the current Tailwind classes, so it's self-documenting.

## The stack

| Concern | Choice | Chapter |
|--------|--------|---------|
| Framework | React + Vite | [Tailwind in Context](Tailwind-In-Context) |
| Styling | Tailwind CSS v4 | Sections 2–4 |
| Tokens/theme | `@theme` + CSS variables | [Design Systems](Design-Systems) |
| Dark mode | class strategy + toggle | [Dark Mode](Tailwind-Dark-Mode) |
| Custom animations | `@theme` + `@keyframes` | [Transitions & Animations](Tailwind-Transitions-Animations) |
| Reusable components | variant pattern | [Component Library](Tailwind-Component-Library) |
| A11y | focus states, labels, reduced-motion | [Accessibility](Accessibility) |

## Run it

```bash
npm create vite@latest 99-capstone-playground -- --template react
cd 99-capstone-playground && npm install
npm install tailwindcss @tailwindcss/vite
npm run dev
```

Add the plugin to `vite.config.js` and `@import "tailwindcss";` to `src/index.css` (see [Setup](Tailwind-Setup) / [Tailwind in Context](Tailwind-In-Context)).

## Project structure

```
99-capstone-playground/src/
├─ index.css                 # @import, dark variant, @theme tokens + keyframes
├─ main.jsx                  # mounts <App/>
├─ App.jsx                   # layout: sidebar + active panel, theme state
├─ data/panels.js            # panel registry (id, label, component)
├─ components/
│  ├─ Sidebar.jsx            # panel navigation
│  ├─ CodeBox.jsx            # shows the current class string
│  ├─ ThemeToggle.jsx        # dark-mode switch
│  └─ Panel.jsx              # shared preview + code layout wrapper
└─ panels/
   ├─ AnimationsPanel.jsx
   ├─ SpacingPanel.jsx
   ├─ ColorsPanel.jsx
   ├─ StatesPanel.jsx
   └─ ResponsivePanel.jsx
```

---

## Milestone 0 — Theme, dark mode & custom animations

**`src/index.css`** (boilerplate — complete the TODOs):

```css
@import "tailwindcss";

/* TODO 1: enable class-based dark mode */
@custom-variant dark (&:where(.dark, .dark *));

@theme {
  /* TODO 2: register custom animations so `animate-fade-in` etc. exist as utilities.
     Define at least: fade-in, slide-up, and one more of your choice.
     Example:
       --animate-fade-in: fade-in 0.5s ease-out;
       --animate-slide-up: slide-up 0.5s ease-out;
  */
}

/* TODO 3: define the matching @keyframes for each animation above */
@keyframes fade-in { /* from opacity 0 -> 1 */ }
@keyframes slide-up { /* from translateY(16px)+opacity 0 -> 0 */ }
```

---

## Milestone 1 — App shell (layout + theme state)

**`src/App.jsx`** (boilerplate — complete the TODOs):

```jsx
import { useState, useEffect } from 'react'
import Sidebar from './components/Sidebar'
import ThemeToggle from './components/ThemeToggle'
import { panels } from './data/panels'

export default function App() {
  const [activeId, setActiveId] = useState(panels[0].id)
  const [dark, setDark] = useState(false)

  // TODO 1: when `dark` changes, add/remove the "dark" class on document.documentElement.
  useEffect(() => {
    // document.documentElement.classList.toggle('dark', dark)
  }, [dark])

  // TODO 2: find the active panel object from `panels` by activeId, read its Component.
  const ActivePanel = panels[0].Component // replace with the looked-up one

  return (
    <div className="min-h-screen bg-white text-slate-900 dark:bg-slate-950 dark:text-slate-100">
      <header className="flex items-center justify-between border-b border-slate-200 dark:border-slate-800 px-6 py-4">
        <h1 className="text-lg font-bold">Tailwind Playground</h1>
        <ThemeToggle dark={dark} onToggle={() => setDark((d) => !d)} />
      </header>

      <div className="mx-auto flex max-w-6xl gap-6 px-6 py-8">
        <Sidebar panels={panels} activeId={activeId} onSelect={setActiveId} />
        <main className="flex-1">
          {/* TODO 3: render <ActivePanel /> */}
        </main>
      </div>
    </div>
  )
}
```

**`src/data/panels.js`** (boilerplate — complete the TODO):

```js
import AnimationsPanel from '../panels/AnimationsPanel'
import SpacingPanel from '../panels/SpacingPanel'
import ColorsPanel from '../panels/ColorsPanel'
import StatesPanel from '../panels/StatesPanel'
import ResponsivePanel from '../panels/ResponsivePanel'

// TODO: each entry is { id, label, Component }. Order sets the sidebar order.
export const panels = [
  { id: 'animations', label: 'Animations', Component: AnimationsPanel },
  // add: spacing, colors, states, responsive
]
```

**`src/components/Sidebar.jsx`** (boilerplate — complete the TODO):

```jsx
export default function Sidebar({ panels, activeId, onSelect }) {
  return (
    <nav className="w-48 shrink-0 space-y-1">
      {panels.map((p) => {
        const active = p.id === activeId
        // TODO: button per panel. Active gets bg-indigo-600 text-white;
        // inactive gets hover:bg-slate-100 dark:hover:bg-slate-800.
        return (
          <button
            key={p.id}
            onClick={() => onSelect(p.id)}
            className={
              'block w-full rounded-lg px-3 py-2 text-left text-sm font-medium ' +
              (active ? '' : '')
            }
          >
            {p.label}
          </button>
        )
      })}
    </nav>
  )
}
```

**`src/components/ThemeToggle.jsx`** (boilerplate — complete the TODO):

```jsx
export default function ThemeToggle({ dark, onToggle }) {
  return (
    <button
      onClick={onToggle}
      // TODO: accessible label + a visible focus ring.
      className="rounded-lg border border-slate-300 dark:border-slate-700 px-3 py-1.5 text-sm
                 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500"
      aria-label="" /* fill: "Switch to dark mode" / "Switch to light mode" */
    >
      {dark ? '☀️ Light' : '🌙 Dark'}
    </button>
  )
}
```

---

## Milestone 2 — Shared Panel + CodeBox

Every panel shares the same layout: a title, a **live preview**, and a **code box** showing the classes currently applied. This co-location (control → preview → the exact classes) is what makes it a showcase.

**`src/components/CodeBox.jsx`** (boilerplate — complete the TODO):

```jsx
export default function CodeBox({ code }) {
  // TODO: render `code` inside a <pre><code> with monospace styling:
  // rounded-lg bg-slate-900 text-slate-100 p-4 text-sm overflow-x-auto
  return (
    <pre className="">
      <code>{code}</code>
    </pre>
  )
}
```

**`src/components/Panel.jsx`** (boilerplate — complete the TODO):

```jsx
import CodeBox from './CodeBox'

// A layout wrapper: controls on top, live preview in the middle, code at the bottom.
export default function Panel({ title, description, controls, preview, code }) {
  return (
    <section className="space-y-6">
      <div>
        <h2 className="text-2xl font-bold">{title}</h2>
        {description && <p className="mt-1 text-slate-500 dark:text-slate-400">{description}</p>}
      </div>

      {/* TODO: render `controls` in a bordered card */}
      <div className="rounded-xl border border-slate-200 dark:border-slate-800 p-4">{controls}</div>

      {/* live preview area */}
      <div className="grid min-h-48 place-items-center rounded-xl border border-dashed
                      border-slate-300 dark:border-slate-700 p-8">
        {preview}
      </div>

      <CodeBox code={code} />
    </section>
  )
}
```

---

## Milestone 3 — Animations panel (the flagship interaction)

This is the example from the request: the user **selects an animation** and the preview **plays it**. The trick in React: change a `key` (or briefly remount) so the animation restarts each time you pick or replay it.

**`src/panels/AnimationsPanel.jsx`** (boilerplate — complete the TODOs):

```jsx
import { useState } from 'react'
import Panel from '../components/Panel'

// The animation utilities available. The built-ins ship with Tailwind;
// fade-in / slide-up come from your @theme in Milestone 0.
const ANIMATIONS = [
  { id: 'none', label: 'None', className: '' },
  { id: 'spin', label: 'Spin', className: 'animate-spin' },
  { id: 'ping', label: 'Ping', className: 'animate-ping' },
  { id: 'pulse', label: 'Pulse', className: 'animate-pulse' },
  { id: 'bounce', label: 'Bounce', className: 'animate-bounce' },
  { id: 'fade-in', label: 'Fade in', className: 'animate-fade-in' },
  { id: 'slide-up', label: 'Slide up', className: 'animate-slide-up' },
]

export default function AnimationsPanel() {
  const [animId, setAnimId] = useState('bounce')
  const [replayKey, setReplayKey] = useState(0)
  const [reduce, setReduce] = useState(false)

  const anim = ANIMATIONS.find((a) => a.id === animId)

  // TODO 1: build the preview element's className:
  //   base "h-16 w-16 rounded-xl bg-indigo-600"
  //   + the selected anim.className
  //   + if `reduce` is on, add "motion-reduce:animate-none"
  const previewClass = 'h-16 w-16 rounded-xl bg-indigo-600'

  const controls = (
    <div className="flex flex-wrap items-center gap-4">
      <label className="text-sm font-medium">
        Animation
        {/* TODO 2: a <select> bound to animId. onChange sets animId AND bumps replayKey
            so re-selecting the same one replays it. Map over ANIMATIONS for <option>s. */}
        <select
          value={animId}
          onChange={(e) => { /* setAnimId(...); setReplayKey(k => k + 1) */ }}
          className="ml-2 rounded-lg border border-slate-300 dark:border-slate-700 bg-transparent px-2 py-1"
        >
          {/* options here */}
        </select>
      </label>

      {/* TODO 3: a "Replay" button that bumps replayKey */}
      <button className="rounded-lg bg-slate-200 dark:bg-slate-800 px-3 py-1.5 text-sm">
        Replay
      </button>

      <label className="flex items-center gap-2 text-sm">
        <input type="checkbox" checked={reduce} onChange={(e) => setReduce(e.target.checked)} />
        Respect reduced motion
      </label>
    </div>
  )

  // key={replayKey} forces a remount so the CSS animation restarts.
  const preview = <div key={replayKey} className={previewClass} />

  // TODO 4: show the exact class string the user is looking at.
  const code = `<div className="${previewClass}" />`

  return (
    <Panel
      title="Animations"
      description="Pick an animation and watch it run. Toggle reduced motion to see the a11y guard."
      controls={controls}
      preview={preview}
      code={code}
    />
  )
}
```

**Why `key={replayKey}`:** a CSS animation only plays when it's applied. If the element already has `animate-bounce`, re-selecting it does nothing. Changing the `key` remounts the element, so the animation starts fresh — a common React pattern worth knowing.

---

## Milestone 4 — Spacing panel (sliders → live layout + live classes)

**`src/panels/SpacingPanel.jsx`** (boilerplate — complete the TODOs):

```jsx
import { useState } from 'react'
import Panel from '../components/Panel'

export default function SpacingPanel() {
  const [padding, setPadding] = useState(4) // maps to p-4
  const [gap, setGap] = useState(4)         // maps to gap-4
  const [radius, setRadius] = useState('xl')

  // TODO 1: build the container class from state, e.g.
  //   `flex gap-${gap} p-${padding} rounded-${radius} bg-indigo-100 dark:bg-indigo-950`
  // NOTE: because these are dynamic, list the full options as complete strings somewhere
  // so Tailwind generates them (see Performance chapter). A safelist array or a lookup works.
  const containerClass = ''

  const controls = (
    <div className="space-y-3">
      {/* TODO 2: range input for padding (0..12), gap (0..12), and a radius <select> (none/md/xl/full).
          Bind each to state. Show the current value next to each label. */}
    </div>
  )

  const preview = (
    <div className={containerClass}>
      <div className="h-12 w-12 rounded bg-indigo-600" />
      <div className="h-12 w-12 rounded bg-indigo-600" />
      <div className="h-12 w-12 rounded bg-indigo-600" />
    </div>
  )

  const code = `<div className="${containerClass}"> ...three boxes... </div>`

  return (
    <Panel
      title="Spacing & Sizing"
      description="Drag the sliders. The layout and the class string update together."
      controls={controls}
      preview={preview}
      code={code}
    />
  )
}
```

> **Dynamic-class gotcha (from [Performance](Performance)):** Tailwind can't see class names you build by string interpolation. For a playground, the clean fix is a **safelist** or a **lookup map of full class strings**. Simplest: keep a small object like `const P = { 0:'p-0', 2:'p-2', 4:'p-4', ... }` and index into it, so every class appears verbatim in your source.

---

## Milestone 5 — Colors, States & Responsive panels

**Colors panel** (`ColorsPanel.jsx`) — complete the TODOs:

```jsx
import { useState } from 'react'
import Panel from '../components/Panel'

// Full class strings (never interpolate — see Performance chapter).
const SWATCHES = [
  { name: 'indigo', bg: 'bg-indigo-600', hover: 'hover:bg-indigo-700', ring: 'ring-indigo-500' },
  { name: 'emerald', bg: 'bg-emerald-600', hover: 'hover:bg-emerald-700', ring: 'ring-emerald-500' },
  { name: 'rose', bg: 'bg-rose-600', hover: 'hover:bg-rose-700', ring: 'ring-rose-500' },
  { name: 'amber', bg: 'bg-amber-500', hover: 'hover:bg-amber-600', ring: 'ring-amber-500' },
]

export default function ColorsPanel() {
  const [color, setColor] = useState(SWATCHES[0])

  // TODO 1: render a row of swatch buttons. Clicking one calls setColor(swatch).
  //         Each swatch's own bg comes from swatch.bg; mark the selected one with a ring.
  // TODO 2: build a demo button/card className from the selected color's bg + hover.
  // TODO 3: put the resulting class string in `code`.

  const controls = <div className="flex gap-3">{/* swatch buttons */}</div>
  const preview = <button className="rounded-lg px-5 py-2.5 font-semibold text-white">Themed button</button>
  const code = `<button className="..." />`

  return <Panel title="Colors & Theme" description="Click a color to retheme the component."
                controls={controls} preview={preview} code={code} />
}
```

**States panel** (`StatesPanel.jsx`) — render buttons that clearly demonstrate `hover:`, `focus-visible:`, `active:`, and `disabled:` so the visitor can interact and see each state. Show the class string. (No new concepts — reuse [States & Variants](Tailwind-States-Variants).)

**Responsive panel** (`ResponsivePanel.jsx`) — complete the TODOs:

```jsx
import { useState } from 'react'
import Panel from '../components/Panel'

const WIDTHS = [
  { label: 'Mobile', px: 375, active: 'base' },
  { label: 'Tablet (md)', px: 768, active: 'md' },
  { label: 'Desktop (lg)', px: 1024, active: 'lg' },
]

export default function ResponsivePanel() {
  const [w, setW] = useState(WIDTHS[0])

  // TODO 1: buttons to pick a width. Selected one is highlighted.
  // TODO 2: render a resizable preview frame at `w.px` wide (style={{ width: w.px }})
  //         containing a grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3.
  //         Because the FRAME is narrow, note: Tailwind breakpoints track the VIEWPORT,
  //         not the frame — so also show the same layout via the browser's own resize,
  //         OR use a container-query variant (@container / @md) for true frame-based response.

  const controls = <div className="flex gap-2">{/* width buttons */}</div>
  const preview = <div className="mx-auto" style={{ width: w.px }}>{/* grid */}</div>
  const code = `<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-3"> ... </div>`

  return <Panel title="Responsive" description="Pick a device width and see the grid adapt."
                controls={controls} preview={preview} code={code} />
}
```

> **Container queries (nice upgrade):** Tailwind v4 has built-in container queries. Wrap the frame in `@container` and use `@md:grid-cols-2` / `@lg:grid-cols-3` so the grid responds to the *frame's* width, not the viewport — which is exactly what a resizable preview needs. See the [Tailwind container queries docs ↗](https://tailwindcss.com/docs/responsive-design#container-queries). _Rephrased for compliance with licensing restrictions._

---

## Milestone 6 — Polish & accessibility

- **TODO 1:** Every interactive control (select, sliders, swatch buttons, tabs) is reachable by keyboard and shows a visible `focus-visible:ring` ([Accessibility](Accessibility)).
- **TODO 2:** The animations panel honors `motion-reduce`.
- **TODO 3:** Color contrast passes AA in both light and dark themes.
- **TODO 4:** Run **Lighthouse** on the production preview; fix until Accessibility is 95+.
- **TODO 5:** Add a short intro panel or header line explaining what the app demonstrates (recruiters land here cold).

## Deploy it (this is the point)

A showcase that isn't live doesn't help you.

```bash
npm run build      # produces dist/
npm run preview    # sanity-check locally
```

- **Netlify / Vercel:** connect your GitHub repo, build command `npm run build`, output dir `dist`. Every push auto-deploys. _Rephrased for compliance with licensing restrictions._
- **GitHub Pages:** deploy `dist/` (Vite [deploy guide ↗](https://vite.dev/guide/static-deploy.html)).

## Showcase it on GitHub (make recruiters' jobs easy)

1. **Pin the repo** on your GitHub profile (Profile → Customize your pins).
2. Put the **live URL at the top** of the README, with a screenshot or GIF of a panel in action (the animations panel makes a great GIF).
3. Write a tight README: what it is, the stack, a "Features" list, and "Run locally" steps.
4. Add the live link to the repo's **About** sidebar (gear icon → Website).
5. Add the live link to your résumé and LinkedIn.
6. Keep commit history clean — per-chapter branches and Conventional Commits from [Git Setup](Set-Up-Your-Git-Repository) show you work like a professional.

**README skeleton:**

```markdown
# Tailwind Playground — <Your Name>

🔗 **Live:** https://your-playground.example.com

![demo](./demo.gif)

An interactive React + Tailwind CSS v4 app that lets you try Tailwind's core
areas live — animations, spacing, colors, states, responsive, and dark mode —
with the exact classes shown for each.

## Features
- Interactive panels: change controls, see the component AND its classes update
- Custom keyframe animations via @theme
- Light/dark theme (class strategy)
- Container-query responsive demo
- Accessible: keyboard nav, focus rings, reduced-motion, AA contrast

## Stack
React · Vite · Tailwind CSS v4

## Run locally
\`\`\`bash
npm install && npm run dev
\`\`\`
```

## Your turn

Work milestone by milestone, committing after each on a branch:

```bash
git switch -c chapter/capstone
# ...milestone 0...
git commit -am "feat(capstone): theme, dark mode, custom animations"
# ...continue through milestone 6...
git switch main && git merge chapter/capstone && git push
```

**Done looks like:**

- A live app with a sidebar and interactive panels for animations, spacing, colors, states, responsive, and dark mode.
- Each panel shows a working preview **and** the exact Tailwind class string, updating as the user interacts.
- Selecting/replaying an animation restarts it; sliders change spacing live; swatches retheme the demo.
- Keyboard navigable, reduced-motion respected, Lighthouse Accessibility 95+.
- **Deployed to a public URL**, linked at the top of a pinned, well-written GitHub repo.

## Where to go next

- Add a "copy classes" button to each CodeBox (great UX, easy `navigator.clipboard` win).
- Add panels for **flex/grid**, **typography**, or **shadows**.
- Add a live **theme editor** that writes CSS variables so visitors can build their own palette ([Design Systems](Design-Systems)).
- Persist the visitor's last-selected panel and theme in `localStorage`.
- Rebuild it in **Next.js** to add a `prose` blog post explaining how you built it.

Congratulations. You started by writing vanilla CSS and feeling its pain, learned Tailwind from utilities to design systems, and shipped a deployed, interactive, accessible showcase that proves both your Tailwind and your React skills. You're ready to work in the industry. 🎉

---

[🏠 Back to Home](Home)
