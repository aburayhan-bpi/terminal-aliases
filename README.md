# ⚡ Terminal Shortcuts for pnpm / npm & Git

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

Happy coding 🚀
