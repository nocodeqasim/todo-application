# My Daily Tasks — Todo Application

A static, responsive single-page Todo Application built with semantic HTML5 and CSS3 for **DigiSkills 3.0 Batch-05 — Full Stack Development with MERN (Hands-on Exercise No. 1)**.

## Features

- **Semantic HTML5 Structure:** Built with `header`, `main`, `section`, `form`, `ul`/`li`, and `footer`.
- **Add Task Form (Static):** Includes task title input, due date picker, priority dropdown (`Low`, `Medium`, `High`), and `Add Task` button.
- **Filter Controls (Static):** Includes `All`, `Active`, and `Completed` filter buttons.
- **Sample Task List:** Displays 6 pre-populated tasks (4 active, 2 completed), each with a checkbox, title, color-coded priority label, due date, and `Edit`/`Delete` buttons.
- **Priority Colors & Completed State:**
  - `Low` — Green badge
  - `Medium` — Amber badge
  - `High` — Red badge
  - Completed tasks use a `line-through` style.
- **Responsive Design:** Adapts cleanly across desktop, tablet, and mobile screens using CSS Grid, Flexbox, and media queries. Form fields stack vertically on small screens.

## Folder Structure

```text
todo-application/
├── index.html
├── css/
│   └── style.css
└── README.md
```

## How to View

Open `index.html` in any web browser (no build step or JavaScript required). Use browser Developer Tools (`F12` → Toggle Device Toolbar) to inspect the mobile, tablet, and desktop views.

## Note

This version is intentionally static (layout and styling only). Interactivity will be added in upcoming exercises.

## Optional Git & GitHub Workflow

To complete Question 2 yourself when ready:

```bash
cd todo-application
git init
git status
# Make separate commits for HTML structure, styling, and responsive design
git log --oneline
# Create a public GitHub repo named "todo-application", then push:
git remote add origin https://github.com/<your-username>/todo-application.git
git branch -M main
git push -u origin main
```
