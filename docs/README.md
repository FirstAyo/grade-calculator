# GradePro — Student Grade Calculator Template

> Polished documentation generated from the uploaded project.

## Overview
Grade and GPA calculator with inputs for assignments/exams, weighted categories, and results breakdown.

## Tech Stack
- HTML5, CSS3, JavaScript
- Optional libraries if referenced below (e.g., Chart.js)

## Structure
```
student-grade-calculator/
├─ assets
│  ├─ app.js
│  └─ styles.css
└─ index.html
```

## Pages & Assets
- `index.html` — **Student Grade Calculator (SGC)** (H1: Student Grade Calculator)
  - CSS: `assets/styles.css`
  - JS: `https://code.jquery.com/jquery-3.7.1.min.js`, `assets/app.js`
  - Features: Grading/Calculation strings detected, Form(s)
  - Counts: tables=0, forms=1

## Local Development
1. Open `index.html` directly or serve locally for accurate relative paths:

   - Python: `python3 -m http.server 5173`

   - Node: `npx serve .`

2. Visit `http://localhost:5173/`

## Dependencies (from asset paths)
- **jQuery** — e.g., `https://code.jquery.com/jquery-3.7.1.min.js`


## Notes
- Validate numeric inputs, handle edge cases (empty fields, weights sum to 100%).

- If visualizing results, consider Chart.js with pinned CDN + SRI.

- Run Lighthouse for performance and a11y.


See **DEPLOYMENT.md** for hosting instructions.
