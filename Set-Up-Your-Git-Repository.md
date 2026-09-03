# Set Up Your Git Repository

> **Section 0 · Chapter 1**

Everything you build in this bootcamp lives in **one Git repository**, and you'll push it to GitHub so it doubles as a portfolio. Recruiters and hiring managers look at GitHub. A repo full of clean, committed, working chapters — capped by a polished capstone — is real evidence you can do the work. Let's set it up before writing any CSS.

## Why one repository on GitHub?

- You clone once and have every example locally.
- You can `git diff` your work against the boilerplate to see exactly what you changed.
- Each chapter folder runs on its own, but they share tooling at the root.
- Green commit squares and a tidy history tell a story about how you work.

This layout is called a **monorepo** (many small projects, one repo).

## Concept: the three states in Git

| State | Meaning | Command to move here |
|-------|---------|----------------------|
| Working directory | Files you edit | (just edit files) |
| Staging area | Changes marked for the next commit | `git add <file>` |
| Repository | Committed history | `git commit` |

## Run it

Open a terminal in the folder where you keep projects.

```bash
# 1. Create and enter the project folder
mkdir tailwind-bootcamp && cd tailwind-bootcamp

# 2. Initialize a git repository
git init

# 3. Set the default branch name (modern convention)
git branch -M main
```

Now create two files at the root. A `.gitignore` keeps generated files out of history, and a `README.md` describes the repo.

**`.gitignore`** (boilerplate — complete the TODO):

```gitignore
# Dependencies (added once we introduce Tailwind via npm)
node_modules/

# Build output
dist/

# Logs
*.log

# Editor / OS files
.DS_Store
.vscode/*
!.vscode/extensions.json

# TODO: add the env file pattern so secrets never get committed
# (hint: it starts with a dot and ends with "env")
```

**`README.md`** (boilerplate — this is your portfolio front page, so make it good):

```markdown
# Tailwind CSS Bootcamp — My Solutions

My worked solutions for the Tailwind CSS Bootcamp, from vanilla CSS to a
production-ready portfolio project.

## Highlights
<!-- TODO: link your capstone here once it's deployed -->

## Chapters
<!-- TODO: add a line per chapter as you complete them -->

## How to run
- Section 1 (vanilla CSS): open the folder's `index.html` in a browser.
- Section 2+ (Tailwind): `cd <folder> && npm install && npm run dev`.
```

Make your first commit:

```bash
git add .gitignore README.md
git commit -m "chore: initialize tailwind bootcamp monorepo"
```

## Push to GitHub (do this — it's part of the course)

1. On [github.com](https://github.com), click **New repository**.
2. Name it `tailwind-bootcamp`. Leave it **empty** (no README, since you already have one).
3. Choose **Public** so it's visible to employers.
4. Connect your local repo and push:

```bash
git remote add origin https://github.com/<your-username>/tailwind-bootcamp.git
git push -u origin main
```

> **Never** commit secrets, API keys, or `node_modules/`. That's what `.gitignore` is for.

## The per-chapter branch workflow

For each chapter, work on a branch so `main` always holds finished, working solutions. This mirrors how teams work in the industry.

```bash
git switch -c chapter/flexbox     # start a chapter
# ...do the work...
git add .
git commit -m "feat(flexbox): complete flexbox chapter"
git switch main
git merge chapter/flexbox         # bring it back to main
git push                          # keep GitHub in sync
```

> **Commit message style:** we use [Conventional Commits ↗](https://www.conventionalcommits.org) — `feat:`, `fix:`, `chore:`, `docs:`. It reads cleanly in `git log` and is common in industry. _Rephrased for compliance with licensing restrictions._

## Your turn

1. Finish the `.gitignore` `TODO` (add `.env`).
2. Make the initial commit and push to GitHub.
3. Run `git log --oneline` — you should see exactly one commit.

**Done looks like:** `git status` reports a clean working tree, `git log` shows your init commit, and the repo is visible on your GitHub profile.

---

Next: [How the Example Repo Is Structured](Repo-Structure) →
