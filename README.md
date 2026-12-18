# Which PGY2 Are You?

A BuzzFeed-style personality quiz for the Yale Pathology PGY2s. Plain HTML/CSS/JS, no build step.

## Put it on GitHub Pages

1. Create a new repository on GitHub (e.g. `pgy2-quiz`). It must be **public** for free GitHub Pages.
2. Upload everything in this folder (`index.html`, `README.md`, and the `images/` folder) to the repo:
   on the repo page click **Add file → Upload files**, drag the files and the `images` folder in, then **Commit changes**.
3. Go to **Settings → Pages**. Under "Build and deployment", set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**, and click **Save**.
4. After a minute the quiz is live at `https://<your-username>.github.io/pgy2-quiz/`.

## Editing

- Questions, answers and who picked each answer are in the `QUESTIONS` list near the bottom of `index.html`.
- Result text, taglines and photos are in the `PEOPLE` list just above it.
- `WEIGHT` balances the results so random answering lands on each resident about equally. If you change the answers, everyone's own answers still map to themselves, but the balance may drift.
