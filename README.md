<!-- # ⚡ Terminal Shortcuts for pnpm / npm & Git

This document explains how to use **terminal aliases** to run **pnpm / npm** and **git**
commands faster and cleaner.

✅ Works on any project  
✅ Local machine only  
✅ Safe & professional  

---

## ❓ Does this work for all projects?

**YES.**

These aliases:
- Do **NOT** depend on any specific project
- Do **NOT** modify project files
- Work for **all projects** that use:
  - pnpm or npm
  - git

Aliases simply expand short commands into longer ones.

Example:
```bash
d
```
becomes:
```bash
pnpm dev
```

As long as the project has a `dev` script, it will work.

---

## 🧩 Why use aliases?

Instead of typing:

```bash
pnpm dev
pnpm lint
pnpm build
git add .
git commit -m "message"
git push
```

You type:

```bash
d
c
b
ga
gcm "message"
gp
```

⏱️ Faster  
🧠 Less typing  
😄 Cleaner workflow  

---

## 🛠️ Setup (Git Bash / Linux / macOS)

### 1️⃣ Open your shell config file

```bash
nano ~/.bashrc
```
(Zsh users: `~/.zshrc`)

---

### 2️⃣ Add aliases (COPY–PASTE)

### 🔹 PNPM shortcuts
```bash
# ---------- PNPM SHORTCUTS ----------
alias d="pnpm dev"
alias b="pnpm build"
alias c="pnpm check"
alias l="pnpm lint"
```

### 🔹 NPM shortcuts
```bash
# ---------- NPM SHORTCUTS ----------
alias nd="npm run dev"
alias nb="npm run build"
alias nc="npm run check"
alias nl="npm run lint"
```

### 🔹 Git shortcuts
```bash
# ---------- GIT SHORTCUTS ----------
alias ga="git add ."
alias gc="git commit"
alias gcm="git commit -m"
alias gp="git push"
alias gs="git status"
alias gb="git branch"
alias gsw="git switch"
```

### 🔹 Safe combinations
```bash
# ---------- SAFE COMBINATIONS ----------
alias gcp="git add . && git commit"
```

---

### 3️⃣ Reload the shell

```bash
source ~/.bashrc
```

---

## 🚀 Usage Examples

### PNPM
```bash
d   # pnpm dev
c   # pnpm check
b   # pnpm build
l   # pnpm lint
```

### NPM
```bash
nd  # npm run dev
nc  # npm run check
nb  # npm run build
nl  # npm run lint
```

### Git (daily)
```bash
gs
ga
gcm "feat: dashboard ui"
gp
```

Or fast combo:
```bash
gcp
```

---

## 🧠 Important Notes

- Aliases are **local only**
- They do **not** affect:
  - GitHub
  - CI/CD
  - Other developers
- 100% safe for professional teams

---

## 🏁 Recommended Daily Aliases

```bash
d   c   b   ga   gcm   gp
```

---

Happy coding 🚀 -->

# ⚡ Professional Terminal Workflow (pnpm & npm + Husky)

This document explains a **professional, reusable development workflow** that works with **both pnpm and npm**.

It covers:
- Terminal shortcuts (aliases)
- `check` script (lint + build)
- Husky (Git pre-commit hook)

Everything here is:
✅ Safe  
✅ Local-machine only  
✅ Industry-standard  

---

## ❓ Does this work for all projects?

**YES.**

This setup works for:
- Any Node.js / React / Next.js project
- Projects using **pnpm OR npm**
- Any Git-based repository

Nothing here modifies:
- GitHub settings
- CI/CD pipelines
- Other developers' machines

---

# 🧩 PART 1 — Terminal Shortcuts (Aliases)

Aliases are **short names for long commands**.

### Example
```bash
d
```
runs:
```bash
pnpm dev
# OR
npm run dev
```

---

## 🛠️ Setup (Git Bash / Linux / macOS)

Open your shell config file:

```bash
nano ~/.bashrc
```
(Zsh users: `~/.zshrc`)

---

## 🔹 PNPM Aliases
```bash
alias d="pnpm dev"
alias b="pnpm build"
alias c="pnpm check"
alias l="pnpm lint"
```

## 🔹 NPM Aliases
```bash
alias nd="npm run dev"
alias nb="npm run build"
alias nc="npm run check"
alias nl="npm run lint"
```

## 🔹 Git Aliases
```bash
alias ga="git add ."
alias gcm="git commit -m"
alias gp="git push"
alias gs="git status"
alias gsw="git switch"
```

Reload shell:
```bash
source ~/.bashrc
```

---

# 🧩 PART 2 — `check` Script (pnpm & npm)

This is the **core professional script**.

## 📄 package.json

### PNPM version
```json
{
  "scripts": {
    "lint": "eslint . --max-warnings=0",
    "build": "next build",
    "check": "pnpm lint && pnpm build"
  }
}
```

### NPM version
```json
{
  "scripts": {
    "lint": "eslint . --max-warnings=0",
    "build": "next build",
    "check": "npm run lint && npm run build"
  }
}
```

---

## ▶️ How to run

### Using pnpm
```bash
pnpm check
```

### Using npm
```bash
npm run check
```

### Using aliases
```bash
c    # pnpm check
nc   # npm check
```

---

## 🧠 What does `check` do?

1. Runs ESLint (0 warnings allowed)
2. Runs production build

| Result | Meaning |
|------|--------|
| ❌ Fail | Code is not clean |
| ✅ Pass | Code is production-ready |

---

# 🧩 PART 3 — Husky (Pre-Commit Guard)

Husky prevents broken code from being committed.

---

## 🛠️ Husky Setup (pnpm & npm)

### Install Husky

#### PNPM
```bash
pnpm add -D husky
pnpm husky init
```

#### NPM
```bash
npm install -D husky
npx husky init
```

---

## Configure pre-commit hook

📄 `.husky/pre-commit`
```sh
pnpm check
# OR
npm run check
```

> Use **only one**, depending on your package manager.

---

## 🔥 What happens now?

When you run:
```bash
git commit -m "feat: something"
```

Git automatically runs:
```bash
pnpm check
# OR
npm run check
```

| Condition | Result |
|---------|-------|
| Lint/build error | ❌ Commit blocked |
| Clean code | ✅ Commit allowed |

---

# 🧩 PART 4 — Daily Professional Workflow

```text
Code changes
   ↓
check (pnpm / npm)
   ↓
git commit (Husky runs check)
   ↓
git push
   ↓
Pull Request → dev
```

---

# 🧠 Important Notes

- Aliases & Husky are **local only**
- GitHub rules must be enforced separately
- Same workflow works in CI/CD

---

## 🏁 Summary

- Use aliases for speed
- Use `check` for confidence
- Use Husky for safety
- Works with **pnpm & npm**

---

Happy coding 🚀