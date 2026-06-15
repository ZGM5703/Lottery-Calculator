# 🎰 NumberDraw — Lottery Number Calculator

An interactive, browser-based lottery number calculator built with vanilla HTML, CSS, and JavaScript — no frameworks, no dependencies, no setup required.

**🔗 Live demo:** `https://ZGM5703.github.io/lottery-calculator/lottery-calculator.html` *(after enabling GitHub Pages — see below)*

---

## What it does

You pick **6 numbers (1–58)** and **6 winning numbers (1–58)**. The app generates **6 random numbers**, pairs them with your picks, runs a calculation to produce a final set of 6 results, then checks how many of your results match the winning numbers.

---

## How to run it

**Option 1 — Live demo:** Open the GitHub Pages link above directly in any browser.

**Option 2 — Run locally:**
1. Download or clone this repository
2. Open `lottery-calculator.html` in any modern browser
3. That's it — no install, no build step

```bash
git clone https://github.com/ZGM5703/lottery-calculator.git
cd lottery-calculator
open lottery-calculator.html
```

---

## How the calculation works

1. **Pick your 6 numbers** from 1–58 (no duplicates)
2. **Pick 6 winning numbers** from 1–58 (no duplicates)
3. The app **generates 6 random numbers** (1–58, no duplicates)
4. Both your picks and the generated numbers are **sorted least to greatest**
5. Each column is paired and **added together**
   - If the sum **exceeds 58**, subtract instead (`generated - picked`)
   - If the result is **below 1**, it is clamped to `1`
6. If a result **duplicates an existing result**, the app increments by 1 until a free slot is found — if it hits 58, it decrements instead
7. Final results are **sorted least to greatest**
8. Results that **match a winning number** are highlighted, with a match count displayed

### Example

| # | Your pick | Generated | Operation | Result |
|---|-----------|-----------|-----------|--------|
| 1 | 3 | 29 | 3 + 29 | **32** |
| 2 | 5 | 39 | 5 + 39 | **44** |
| 3 | 7 | 45 | 7 + 45 | **52** |
| 4 | 38 | 48 | 38 + 48 > 58 → 48 - 38 | **10** |
| 5 | 42 | 55 | 42 + 55 > 58 → 55 - 42 | **13** |
| 6 | 56 | 56 | 56 + 56 > 58 → 56 - 56 = 0, clamp | **1** |

**Final result (sorted):** `1 – 10 – 13 – 32 – 44 – 52`

---

## Features

- Interactive number grid for picking and winning numbers
- Visual color coding — your picks (blue), winning numbers (green), overlap (amber)
- Step-by-step calculation breakdown table
- Match highlighting on final results
- Score display showing 0–6 matches or Jackpot
- Re-generate draw without re-picking numbers
- Full reset button

---

## Technologies used

- HTML5
- CSS3 (CSS variables, CSS Grid)
- Vanilla JavaScript (no libraries or frameworks)

---

## What I learned

- Structuring game logic in plain JavaScript using sets and sorting algorithms
- Handling edge cases (duplicates, out-of-range results, clamping)
- Building responsive, interactive UIs without any framework
- How prompting an AI tool effectively can accelerate development — and why understanding the underlying logic still matters

---

## Future improvements

- [ ] Add local storage so picks are saved between sessions
- [ ] Animated draw reveal
- [ ] History of past draws
- [ ] Mobile-optimized layout

---

## License

MIT — free to use, modify, and share.
