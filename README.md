# type ⌨️

A beautiful, feature-rich typing speed test built with vanilla HTML, CSS, and JavaScript. Self-host for free on GitHub Pages with optional cloud leaderboards powered by Supabase.

**[Try it live →](https://sneh1117.github.io/Typing_test/)**

<img width="1360" height="656" alt="image" src="https://github.com/user-attachments/assets/4788be61-3ab6-4acc-bd93-cd0513c38c62" />


---

## ✨ Features

### Core Typing Experience
- **Live WPM + accuracy** — updates in real-time as you type, no waiting for results
- **Color-coded feedback** — green for correct, red for errors, inline and instant
- **Three time modes** — 30s, 60s, and 2-minute rounds
- **Sudden Death mode** — one mistake and it's game over 💀
- **WPM over time chart** — visualize your performance peaks and dips

### Word Modes
- **Sentences** — 20 beautifully curated paragraphs (default)
- **Top Words** — 1000 most common English words, randomized
- **Code** — code snippets with realistic programming syntax

### Account & Leaderboards
- **GitHub authentication** — sign in with your GitHub account (optional)
- **Global leaderboards** — compete with others by mode and duration
- **Personal best tracking** — local storage saves your PR with badge display
- **Streak counter** — track consecutive personal bests
- **Cloud-synced scores** — your results sync to Supabase when logged in

### History & Stats
- **Session history** — local log of all your typing sessions
- **WPM trend graph** — line chart showing your improvement over time
- **Detailed breakdown** — accuracy, errors, raw WPM, consistency score
- **Slowest words** — identify which words trip you up
- **Personal best indicator** — see which sessions were new records

### Design
- **Dark theme** — minimalist, eye-friendly interface
- **Responsive layout** — works great on desktop and mobile
- **Smooth animations** — fade transitions, blinking caret, progress indicators
- **Keyboard shortcuts** — `Tab` or `Esc` to restart instantly
- **Zero dependencies** — no npm, no bundler, no framework bloat

---

## 🚀 Deploy in 2 minutes

### Option 1 — GitHub Pages (recommended)

1. Fork this repo or create a new one
2. Add `index.html` to the root
3. Go to **Settings → Pages → Source → Deploy from a branch → main / root**
4. Your site is live at `https://sneh1117.github.io/Typing_test`

That's it! Works immediately with local-only storage.

### Option 2 — Self-Host with Leaderboards (optional)

To enable cloud leaderboards and score syncing:

1. **Create a free Supabase project** at [supabase.com](https://supabase.com)
2. **Create a `scores` table** with these columns:
   ```
   id (uuid, primary key)
   user_id (text)
   username (text)
   avatar_url (text)
   wpm (number)
   accuracy (number)
   raw_wpm (number)
   consistency (number)
   mode (text: 'sentences', 'words', 'code')
   duration (number: 30, 60, 120)
   sudden_death (boolean)
   created_at (timestamp, default now())
   ```
3. **Set up GitHub OAuth** in Supabase → Authentication → Providers
4. **Add your redirect URLs**:
   - `http://localhost:5500/` (local development)
   - `https://<your-username>.github.io/Typing_test/` (production)
5. **Replace the Supabase credentials** in `index.html` (lines 361-362):
   ```javascript
   const SUPABASE_URL = 'your_project_url';
   const SUPABASE_ANON = 'your_anon_key';
   ```

Without Supabase setup, the app still works perfectly — it just uses local storage and won't display leaderboards.

---

## 📊 How It Works

Everything lives in a single `index.html` file. No build step, no package manager.

| Feature | Implementation |
|---------|-----------------|
| **WPM Calculation** | `(correct characters / 5) / (elapsed minutes)` — standard gross WPM formula |
| **Accuracy** | `correct keystrokes / total keystrokes × 100` |
| **Consistency** | standard deviation of WPM samples (higher = steadier typing) |
| **Timer** | `setInterval` at 1s, drives progress bar and live stat updates |
| **Word Pools** | 20 sentences, 1000 common words, and code snippets — shuffled each round |
| **Caret** | positioned absolutely, updated on each keystroke with `getBoundingClientRect()` |
| **Local Storage** | up to 50 sessions stored, synced to Supabase if authenticated |
| **Authentication** | Supabase OAuth2 with GitHub provider |

---

## 🎨 Customize It

### Change Word Pools

Open `index.html` and find the `SENTENCES`, `TOP_WORDS`, and `CODE_SNIPPETS` arrays in the `<script>` tag. Swap in your own content:

```javascript
const SENTENCES = [
  "your custom paragraph here with whatever text you want",
  "add as many as you want and they'll be randomized",
  // ...
];

const TOP_WORDS = "your custom words separated by spaces".split(' ');

const CODE_SNIPPETS = [
  "your code snippet here without syntax highlighting",
  // ...
];
```

### Change Time Modes

Find the time buttons in the controls row:

```html
<button class="pill-btn active" onclick="setTime(30,this)">30s</button>
<button class="pill-btn" onclick="setTime(60,this)">60s</button>
<button class="pill-btn" onclick="setTime(120,this)">2min</button>
```

Add or modify as needed. Just update both the button text and the `setTime()` argument.

### Change Colors

Edit the CSS variables at the top of the `<style>` tag:

```css
:root {
  --bg: #0c0c0d;
  --accent: #d4a96a;
  --correct: #6abf8a;
  --wrong: #c96060;
  /* ... more vars ... */
}
```

---

## 📈 Scoring Guide

| WPM | Level |
|---|---|
| < 40 | Learning |
| 40–60 | Average |
| 60–80 | Above average |
| 80–100 | Fast |
| 100+ | Very fast |

**Context:**
- Average adult typing speed: ~40 WPM
- Professional typists: 65–75 WPM
- World record: 212 WPM (fastest on a standard QWERTY keyboard)

---

## 🎮 Gameplay Tips

- **Sudden Death mode** — great for intensity training, one error ends it
- **30s rounds** — quick warm-ups, test consistency
- **60s rounds** — balanced difficulty, see your WPM curve
- **2-minute rounds** — endurance test, watch fatigue set in
- **Sign in to compete** — your scores appear on the global leaderboard once you authenticate with GitHub

---

## 🔧 Local Development

**Using Live Server (VS Code):**
1. Install the Live Server extension
2. Right-click `index.html` → Open with Live Server
3. Opens at `http://localhost:5500/`

**Or use any simple HTTP server:**
```bash
# Node.js
npx http-server

# Python 3
python -m http.server 8000

# PHP
php -S localhost:8000
```

Then visit `http://localhost:YOUR_PORT/` and the dynamic redirect URL detection will handle the rest.

---

## 🐛 Troubleshooting

**Leaderboard not showing?**
- Make sure you've set up a Supabase project and updated the credentials in `index.html`
- Check that your Supabase redirect URLs include your GitHub Pages domain

**Scores not saving?**
- Sign in with GitHub to enable cloud sync
- Local results always save to browser storage (you can see them in History)

**GitHub auth failing?**
- Ensure your Supabase redirect URL is added: `https://<your-username>.github.io/Typing_test/`
- Wait 1–2 minutes after adding the URL for Supabase to propagate changes

---

## 🤝 Contributing

PRs welcome! Ideas:

- Additional word lists (other languages, domains like medical/legal terms)
- Custom themes (light mode, high contrast, etc.)
- Sound effects toggle
- Export session data as CSV
- Dark mode animations
- Mobile optimizations

Keep it to one file and zero dependencies — that's the philosophy.

---

## 📜 License

MIT — do whatever you want with it. Fork, modify, deploy, share.

---

## 🙋 Questions?

Open an issue or reach out. Happy typing! ⚡
