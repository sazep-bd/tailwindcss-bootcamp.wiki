# How the Example Repo Is Structured

> **Section 0 · Chapter 2**

Before diving in, let's agree on **how the single repository is laid out** so every chapter stays independently runnable. There are two kinds of chapters in this bootcamp, and they run differently.

## The two kinds of chapters

| Section | How you run it | Tooling |
|--------|----------------|---------|
| **Section 1 — Vanilla CSS** | Open `index.html` in a browser (double-click it or use VS Code's Live Server) | None. Just HTML + CSS files. |
| **Section 2 and up — Tailwind** | `npm install` then `npm run dev` | Node + a build step that compiles Tailwind |

This is intentional. Vanilla CSS needs no build step, which keeps the focus on the CSS itself. Tailwind scans your markup and generates a stylesheet, so it needs tooling. Feeling that difference is part of the lesson.

## The layout

```
tailwind-bootcamp/
├─ .gitignore                 # shared, at the root
├─ README.md                  # index of chapters + capstone link
│
├─ 01-css-how-it-works/       # Section 1 — just open index.html
│  ├─ index.html
│  └─ styles.css
├─ 02-css-selectors/
├─ 03-css-flexbox/
├─ 04-css-grid/
├─ 05-css-responsive/
├─ 06-css-the-pain/
│
├─ 10-tailwind-setup/         # Section 2 — npm project
│  ├─ package.json
│  ├─ index.html
│  └─ src/
├─ 11-utility-first/
├─ 12-spacing-sizing/
├─ ...
└─ 99-capstone-portfolio/     # Section 6
```

### The rules

1. **One folder per chapter.** The number prefix keeps them ordered and gives each a stable name.
2. **Section 1 folders are plain files** — no `package.json`, no install. Open `index.html`.
3. **Section 2+ folders are their own npm projects** with their own `package.json` and `node_modules/`.
4. **`node_modules/` is never committed** — it's rebuilt from `package.json` with `npm install`.

## Recommended: VS Code + Live Server

For Section 1, install the **Live Server** extension in VS Code. Right-click any `index.html` → **Open with Live Server**. It auto-reloads the page when you save your CSS — the fastest way to feel the edit-refresh loop.

Add this so a fresh clone suggests the extension:

**`.vscode/extensions.json`** (boilerplate):

```json
{
  "recommendations": [
    "ritwickdey.LiveServer",
    "bradlc.vscode-tailwindcss"
  ]
}
```

> `bradlc.vscode-tailwindcss` gives you autocomplete and hover previews for Tailwind classes. You'll want it from Section 2 on.

## Update your README as you go

Each time you finish a chapter, add a line to the root `README.md`:

```markdown
## Chapters
- [x] 01-css-how-it-works — the cascade, specificity, box model
- [x] 02-css-selectors — selectors & typography
- [ ] 03-css-flexbox — ...
```

A checklist that fills in over time shows steady progress to anyone browsing your repo.

## Your turn

1. Confirm your repo root has `.gitignore` and `README.md`.
2. Create `.vscode/extensions.json` with the boilerplate above and commit it.
3. Make sure `.vscode/*` is ignored but `extensions.json` is not (check your `.gitignore` from Chapter 1).

**Done looks like:** `git status` is clean, and reopening the folder in VS Code prompts you to install the recommended extensions.

---

Next: [Browser DevTools for CSS](Browser-DevTools-For-CSS) →
