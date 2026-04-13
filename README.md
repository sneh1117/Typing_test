# type ⌨️

A minimal, beautiful typing speed test you can self-host for free on GitHub Pages. No frameworks, no dependencies, no nonsense — just one HTML file.

**[Try it live →](https://sneh1117.github.io/Typing_test/)**

<img width="1359" height="671" alt="image" src="https://github.com/user-attachments/assets/1a48e5b8-9652-4933-92bf-be0eae919b00" />


---

## Features

- **Live WPM + accuracy** — updates as you type, no waiting for results
- **Color-coded feedback** — green for correct, red for errors, inline and instant
- **Three time modes** — 30s, 60s, and 2-minute rounds
- **WPM over time chart** — see where you peak and where you slow down
- **20 built-in paragraphs** — shuffled randomly every round so it never repeats
- **Keyboard shortcuts** — `Tab` or `Esc` to restart instantly
- **Dark theme** — easy on the eyes during long sessions
- **Zero dependencies** — no npm, no bundler, no CDN calls

---

## Deploy in 2 minutes

**Option 1 — GitHub Pages (recommended)**

1. Fork this repo or create a new one
2. Add `index.html` to the root
3. Go to **Settings → Pages → Source → main / root**
4. Your site is live at `https://sneh1117.github.io/Typing_test`

**Option 2 — Just open it**

```bash
git clone https://github.com/sneh1117/typing_test
open type/index.html
```

No server needed. It works as a local file.

---

## How it works

Everything lives in a single `index.html`. No build step, no package manager, no external requests.

| Thing | How |
|---|---|
| WPM | `(correct characters / 5) / (elapsed minutes)` — standard gross WPM formula |
| Accuracy | `correct keystrokes / total keystrokes × 100` |
| Timer | `setInterval` at 1s, drives the progress bar and stat updates |
| Word pool | 20 hardcoded paragraphs, shuffled with `sort(() => Math.random() - 0.5)` |
| Cursor | CSS `::before` pseudo-element with a blink animation on the current character span |

---

## Customise it

Open `index.html` and look for the `PARAGRAPHS` array near the top of the `<script>` tag. Swap in your own quotes, code snippets, or vocabulary lists.

```js
const PARAGRAPHS = [
  "your custom text goes here",
  "add as many as you want",
  // ...
];
```

Want different time modes? Find the `.mode-tab` buttons in the HTML:

```html
<button class="mode-tab active" onclick="setMode(30,this)">30s</button>
<button class="mode-tab" onclick="setMode(60,this)">60s</button>
<button class="mode-tab" onclick="setMode(120,this)">2 min</button>
```

---

## Scoring

| WPM | Level |
|---|---|
| < 40 | Learning |
| 40–60 | Average |
| 60–80 | Above average |
| 80–100 | Fast |
| 100+ | Very fast |

Average adult typing speed is around 40 WPM. Professional typists typically hit 65–75 WPM. The world record is 212 WPM.

---

## Contributing

PRs welcome. Keep it to one file and zero dependencies — that's the point.

Ideas welcome for:
- Custom word lists / themes
- Personal best tracking via localStorage
- Sound effects on correct/incorrect keystrokes

---

## License

MIT — do whatever you want with it.
