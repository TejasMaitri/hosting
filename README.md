#  Glass Calculator

A beautiful glassmorphism calculator with a glowing mesh background, ripple effects, and full keyboard support.

---

##  Deploy to Vercel

### Option 1 — Vercel CLI (Recommended)

```bash
# 1. Install Vercel CLI (one-time)
npm install -g vercel

# 2. Navigate to the project folder
cd calculator

# 3. Deploy!
vercel

# Follow the prompts:
#   - Set up and deploy? → Y
#   - Which scope? → your account
#   - Link to existing project? → N
#   - Project name? → glass-calculator (or anything)
#   - In which directory is your code? → ./  (press Enter)
```

Your live URL will be printed. For a **production** deploy:

```bash
vercel --prod
```

---

### Option 2 — Vercel Dashboard (No CLI)

1. Go to [vercel.com](https://vercel.com) and sign in.
2. Click **"Add New → Project"**.
3. Choose **"Import from GitHub"** — push these files to a GitHub repo first, or use **"Upload"** to drag-and-drop the folder directly.
4. Click **Deploy**. Done!

---

## 📁 Project Structure

```
calculator/
├── index.html     ← The entire app (HTML + CSS + JS in one file)
├── vercel.json    ← Vercel routing config
└── README.md      ← This file
```

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `0–9` | Digits |
| `+` `-` `*` `/` | Operators |
| `.` | Decimal |
| `Enter` or `=` | Evaluate |
| `Escape` | Clear (AC) |
| `Backspace` | Delete last digit |
| `%` | Percent |

---

## ✨ Features
- Glassmorphism UI with animated orbs and grain texture
- Basic arithmetic: add, subtract, multiply, divide
- Percent and sign toggle
- Chained calculations
- Full keyboard support
- Ripple button animations
- Responsive display (font shrinks for long numbers)
