# EDSE 150 • Interactive Syllabus (Starter)

This is a lightweight, single-file interactive syllabus site for **EDSE 150** (Fall 2025) built with only HTML/CSS/JS (no external libraries). It includes:

- Overview tab with essentials (instructor info, description, policies)
- Assignments tab with major tasks and dates
- Calendar tab with highlights by week
- Games tab with:
  - 10-question "Syllabus Quest" quiz
  - Drag-and-drop Matching game (assignments ↔ due dates)
  - Flip **Flashcards** for key policies
  - Printable **Syllabus Bingo** generator

Local progress is saved in the browser via `localStorage`.

## How to publish quickly

### Option A — GitHub Pages (recommended)
1. Create a GitHub account (if needed).
2. Create a new **public** repository, e.g., `edse150-syllabus`.
3. Upload the file `index.html` to the repository (drag & drop works).
4. In the repo, go to **Settings → Pages → Build and deployment** and set:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/root`
5. Your site will appear at `https://YOUR-USERNAME.github.io/REPO-NAME/` in a minute or two.

### Option B — Host anywhere static (e.g., BSU web space)
- Upload `index.html` to your web hosting and visit the public URL.

### Option C — Embed in Canvas
- Once hosted, add the public link as an **External URL** item or embed it in a **Page** with an `<iframe>`.

## Customize

- Open `index.html` in any editor.
- Update dates, wording, or add more questions in the `quizData`, `matches`, `flashData`, and `bingoPool` arrays in the `<script>` near the bottom.
- Colors are at the top of the `<style>` block (`--primary`, `--accent`, `--bg`).

---

© 2025 • Built for EDSE 150 (Ball State University) • Dr. Henry Yu
