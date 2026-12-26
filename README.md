# My Expense Tracker

> **Live App (Use Directly, No Login Needed):** **[Open Expense Tracker Live App → https://bnbek-1.github.io/expense-tracker/](https://bnbek-1.github.io/expense-tracker/)**

A clean, dependency-free daily expense tracker in Indian Rupees (`₹`) made with plain HTML, CSS, and JavaScript. Record expenses with descriptions and dates, view instant INR totals, and keep your financial log private inside your browser.

![My Expense Tracker Frontend Preview](screenshots/preview.png)

---

## 1. Project Title & Overview

**My Expense Tracker** is a lightweight personal money log built to track day-to-day spending without accounts, databases, or external servers. All entries stay in your browser's `localStorage` under the `my-expenses` key.

- **Repository:** https://github.com/BNBEK-1/expense-tracker
- **Live App:** https://bnbek-1.github.io/expense-tracker/
- **License:** [MIT License](LICENSE)

---

## 2. Key Features

- **Quick Expense Entry:** Log an expense with a description (up to 50 chars), amount in `₹` (`min="1"`), and date (auto-defaults to today).
- **Live INR Total & Item Count:** Automatically recalculates total spending formatted in `en-IN` locale (`₹1,250`) and total item count.
- **Remove Entries:** Delete individual entries cleanly with accessible `aria-label` controls.
- **Safe DOM & Resilient Storage:** Uses `textContent` (no `innerHTML`) to prevent HTML injection and wraps `localStorage` read/write in `try/catch` for private-browsing fallback.
- **Zero Dependencies:** Pure static frontend with instant load speed.

---

## 3. Tech Stack & Dependencies

Based on the actual files in this repository (`index.html`, `style.css`, `script.js`):

- **HTML5:** Semantic form, total summary card, and accessible list (`index.html`).
- **CSS3:** Responsive centered layout and form styling (`style.css`).
- **Vanilla JavaScript (ES6+):** Form validation, `en-IN` currency/date formatting, safe DOM construction, and `localStorage` persistence (`script.js`).
- **External Packages / Build Tools:** None (`package.json`, `requirements.txt`, and `Dockerfile` are not used).

---

## 4. Prerequisites

- Any modern web browser (Chrome, Edge, Firefox, or Safari).
- Optional (for local static serving): Python 3 (`python -m http.server`) or VS Code Live Server.
- Optional (for cloning): Git.

---

## 5. Project Structure

```text
expense-tracker/
├── .github/workflows/
│   └── deploy-pages.yml    # Automated GitHub Pages deployment workflow
├── screenshots/
│   └── preview.png         # Frontend preview screenshot
├── index.html              # Semantic layout, total card, expense form, and list container
├── style.css               # Responsive styles for cards, inputs, and buttons
├── script.js               # Validation, safe DOM rendering, INR totals, and localStorage sync
├── LICENSE                 # MIT License
└── README.md               # Project documentation
```

---

## 6. Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/BNBEK-1/expense-tracker.git
   cd expense-tracker
   ```
2. **Dependencies & Environment Variables:**
   - No `npm install` or package installation is needed.
   - No `.env` file, environment variables, or API keys are used.

---

## 7. Usage

- **Use Online Immediately:** Open **[https://bnbek-1.github.io/expense-tracker/](https://bnbek-1.github.io/expense-tracker/)**.
- **Run Locally (Direct):** Open `index.html` in your browser.
- **Run Locally (Static Server):**
  ```bash
  python -m http.server 8080
  ```
  Then open `http://localhost:8080`, enter an expense title, amount (`₹`), and date, and click **Add to list**.
