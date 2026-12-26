# My Expense Tracker

**Live App:** https://bnbek-1.github.io/expense-tracker/

A clean, dependency-free expense tracker made with plain HTML, CSS, and JavaScript. Track daily expenses in INR (`₹`), view live totals and item counts, and keep your data private inside your browser's `localStorage`.

## Features

- Add expenses with description, amount (`₹`), and date
- Automatic live total calculation formatted in Indian locale (`en-IN`)
- Delete individual expenses with accessible labels
- Safe plain-text DOM rendering and resilient `localStorage` fallback
- Zero build steps or external dependencies

## Project Structure

- `index.html` — Semantic page layout & expense entry form
- `style.css` — Responsive light styling
- `script.js` — State management, `localStorage` persistence, and DOM rendering
- `.github/workflows/deploy-pages.yml` — Automated GitHub Pages deployment
- `LICENSE` — MIT License

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder locally:

```bash
python -m http.server 8080
```
