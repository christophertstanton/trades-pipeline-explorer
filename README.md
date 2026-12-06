# Trades Pipeline Explorer

Research findings on the skilled trades talent pipeline, from a research collaboration between
Harvard Business School Professor Christopher Stanton and BuildOps.

**Live site:** https://christophertstanton.github.io/trades-pipeline-explorer/

**Preliminary results. Please do not circulate outside the team or cite without permission.**

The site has four sections:

| Section | What it shows |
|---|---|
| A. Replacement needs | How many new workers the trades need each year to replace people who retire or leave, by sector, trade and job (U.S. Census Bureau American Community Survey, 2015–2024). |
| B. Plans vs. needs | Whether the share of high school boys planning on the trades is enough to cover that need. |
| C. Who plans on the trades | How plans differ by family background, school, views on AI, job priorities, perceptions of the trades and safety concerns. |
| D. Response to pay | How much a higher wage changes a boy's choice between a union electrician job and a job that requires a college degree. |

## Editing the site

All the text and layout are in one file, `index.html`. Any change committed to the `main` branch
goes live in one to two minutes. The **Actions** tab shows progress as "pages build and deployment".

### Edit in the browser (easiest)

1. Open [`index.html`](index.html) and click the pencil icon (**Edit this file**).
2. Find the words you want to change with your browser's search (Cmd+F or Ctrl+F) and edit them.
3. Click **Commit changes...**, then choose one:
   - commit directly to `main`, which publishes right away;
   - or **Create a new branch and start a pull request**, so someone can review the change first.

### Where the text lives

- **Headings, introductions and notes** sit in the top half of the file. They are ordinary HTML,
  so text between tags such as `<p>...</p>` or `<h2>...</h2>` can be edited directly.
- **Chart titles, labels and the sentences that change with the controls** sit further down,
  inside the `<script>` section. Change only the words inside the quotation marks
  (`"..."` or `` `...` ``). Leave anything inside `${...}` as it is, because those fill in the numbers.

### Please don't edit

- **The first lines of `index.html`,** down to the line `<!-- ===== Page starts here ... ===== -->`,
  and the last two lines (`</body>` and `</html>`). The update tool relies on them and stops with an
  error if they change.
- **The `data/` folder.** These files are generated from the confidential survey data, under privacy
  rules: no result for groups of fewer than 25 respondents, and group sizes shown only as ranges.
  Changes to the numbers come from Chris rerunning the analysis.
- **`.nojekyll`.** It tells GitHub to serve the files as they are.

### How your edits and Chris's updates fit together

Chris refreshes the data and his own text from the research project with a tool that first pulls
this repository:

- **Your edits only:** they are copied back into the project automatically.
- **Edits to different parts of the page from both of you:** they are merged.
- **Edits to the same lines from both of you:** the tool stops, and Chris resolves the overlap by hand.

To avoid overlaps, tell Chris before larger rewrites.

### Preview your changes on your own computer (optional)

The page loads its data files, so it has to be opened through a small local web server rather than
by double-clicking the file:

```bash
git clone https://github.com/christophertstanton/trades-pipeline-explorer.git
```

```bash
cd trades-pipeline-explorer && python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.
