# Kalkulator Biaya Bootcamp

A small web calculator for the fee of a semester 1 mid-term (UTS) bootcamp. You tick the courses you want to join and the total is shown right away. The page itself is in Indonesian.

## How it works

- 8 courses to choose from: Algorithm and Programming, Calculus, Intro to Data Science, Discrete Math, Artificial Intelligence, Linear Algebra, Program Design Method, Basic Statistic.
- Every course costs Rp150.000, so the total is the number of selected courses times Rp150.000.
- The "Salin rincian" button copies the selected courses and the total as plain text, so it can be pasted into a chat.
- One HTML file with plain CSS and JavaScript. No framework and no build step. Fonts are loaded from Google Fonts.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: markup, style and the price logic |
| `.github/workflows/static.yml` | Deploys the repo to GitHub Pages on every push to `main` |
| `kalkulator-bootcamp/README.md` | Older notes in Indonesian. They describe an earlier version with tiered prices and package discounts, which the current `index.html` no longer uses |

## How to run

Open `index.html` in a browser. Nothing needs to be installed.

To change the price, edit `var PRICE = 150000;` in the `<script>` block of `index.html`. The price label in the page header (`Rp150.000 / matkul`) is plain text and has to be changed by hand too.
