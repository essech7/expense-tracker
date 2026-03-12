# 💸 Spendly — Expense Tracker

A sleek, fully-featured expense tracker with Chart.js visualizations, category breakdowns, monthly summaries, CSV export, and dark/light mode. Built with pure HTML, CSS, and JavaScript — no frameworks, no backend.

---

## ✨ Features

### 💰 Transaction Management
- Add **expenses** and **income** with description, amount, date, and category
- 8 color-coded categories: 🍔 Food · 🚗 Transport · 🛍 Shopping · 🎮 Fun · 💊 Health · 🏠 Housing · 📚 Study · 📦 Other
- Delete any transaction with one click
- Filter by All / Expenses / Income
- Sort by: Newest · Oldest · Highest amount · Lowest amount

### 📊 Charts (Chart.js)
- **Donut chart** — spending breakdown by category with interactive tooltips
- **Bar chart** — 6-month overview comparing expenses vs income side by side
- Color-coded legend with amounts per category

### 📋 Monthly Summary Cards
- Total expenses & count
- Total income & count
- Balance (green if positive, red if over budget)
- Biggest single expense of the month

### 📅 Month Navigation
- Browse any past or future month with ‹ › arrows
- All charts and summaries update instantly

### ⬇ CSV Export
- Export the current month's transactions as a `.csv` file
- Compatible with Excel, Google Sheets, and any spreadsheet app
- Columns: Date, Description, Type, Category, Amount

### 🌙 Dark / Light Mode
- Default: dark fintech/terminal aesthetic
- Light mode: clean, minimal white
- Preference saved to `localStorage`

### 💾 Persistence
- All transactions saved to `localStorage`
- Demo data preloaded so you can explore right away
- Data persists across sessions

---

## 🚀 Getting Started

No install needed:

```bash
git clone https://github.com/YOUR_USERNAME/spendly.git
cd spendly
open index.html
```

Or serve locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

## 🗂️ Project Structure

```
spendly/
├── index.html   — Full app (HTML + CSS + JS in one file)
└── README.md
```

---

## 💡 How to Use

1. **Add a transaction** — fill in description, amount, date, pick a category, click **+ Add Transaction**
2. **Switch type** — toggle between ↓ Expense and ↑ Income before adding
3. **Explore charts** — the donut shows spending by category; the bar chart shows 6 months at a glance
4. **Navigate months** — use ‹ › to browse past months
5. **Export** — click **⬇ Export CSV** to download the current month as a spreadsheet

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Grid layout, dark/light themes, animations |
| Vanilla JavaScript | Transaction logic, filtering, sorting |
| Chart.js 4 | Donut chart + Bar chart |
| localStorage | Persistent transaction data |
| Blob API | CSV file generation and download |
| Google Fonts | Instrument Serif + IBM Plex Mono + Manrope |

---

## 🗂 Categories

| Emoji | Name | Color |
|---|---|---|
| 🍔 | Food | Red |
| 🚗 | Transport | Blue |
| 🛍 | Shopping | Purple |
| 🎮 | Entertainment | Gold |
| 💊 | Health | Green |
| 🏠 | Housing | Orange |
| 📚 | Education | Cyan |
| 📦 | Other | Gray |

---

## 📄 License

MIT — free to use and modify.
