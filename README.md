# Founders Endowment in AI and Data Science — webpage draft

Draft landing page for the **Founders Endowment in AI and Data Science** (BYU College of Computing, Math, and Science). This is a working draft for review — not an official BYU page.

## Live pages

The site redeploys automatically a minute or two after any change is saved to `main`.

| Page | File | Live link |
| --- | --- | --- |
| Main page (sidebar layout) | `index.html` | https://theian-studios.github.io/founders-endowment/ |
| Fill-in template (sidebar layout) | `template.html` | https://theian-studios.github.io/founders-endowment/template.html |
| Fill-in template (cover-photo layout) | `cover-template.html` | https://theian-studios.github.io/founders-endowment/cover-template.html |

## How to edit

You don't need to install anything. Pick whichever is easiest:

**Quick text fixes — edit in the browser**
1. Open the file on GitHub (e.g. `index.html`) and click the pencil icon (✏️).
2. Use **Ctrl/Cmd + F** to find the text you want to change and edit it.
3. Click **Commit changes…**, write a short note (e.g. "Update student story #1"), and commit to `main`.

**Bigger edits — the in-browser code editor**
1. On the repo's main page, press the **`.`** key (period). This opens github.dev, a VS Code editor in your browser.
2. Edit any files, then open the **Source Control** tab on the left (the branch icon), type a message, and click **Commit & Push**.

**On your own computer (optional)**
Install [GitHub Desktop](https://desktop.github.com), choose **File → Clone repository**, and pick `Theian-Studios/founders-endowment`. Edit in any editor and open `index.html` in a browser to preview. Always click **Fetch/Pull origin** before you start, then **Commit** and **Push** when you're done.

## Working together without overwriting each other

- **Pull (or refresh the page) before you start editing**, so you're working on the latest version.
- **Commit small and often**, with a clear message saying what you changed.
- Tell each other which section you're working on (e.g. "I'm doing student stories, you take the projects").
- If GitHub says there's a conflict, don't force anything — message the other person and sort it out together.
- For a bigger change you want reviewed first: when committing, choose **"Create a new branch… and start a pull request"** instead of committing to `main`. The other person can review it and click **Merge**.

## What's in the files

- Each page is one self-contained HTML file. All styling is written inline on each element, so to restyle something, find it and edit its `style="…"`.
- Anything in **[square brackets]** or marked with a yellow **Example** / **Fill in** tag is placeholder content to replace with real projects, students and letters.
- `assets/` holds the images: the BYU logos and the cover photo. To swap a photo, upload a new file with the same name (or upload a new one and update the `src` / `url(...)` that points to it).
- Real details already filled in: the $20 million / 5-year goal, the Dean's Circle levels, the donate links (college student-aid fund), and contact info for Monte Marshall and the college office.

## Updating the thermometer each month

Near the bottom of `index.html` (and the templates) there's a block like this:

```js
/* ===== Update these once a month ===== */
const RAISED_MILLIONS = null;        // e.g. 7.4  (donations to student aid, in millions)
const LAST_UPDATED = "[Month YYYY]"; // e.g. "December 2026"
```

Change `null` to the amount raised so far in millions (e.g. `7.4`) and set the month. Commit, and the thermometer fills to match.

## Before this goes official

- Swap all placeholder and example content for real content.
- Have the communications team approve the copy, photos and logo (including the official white version of the logo).
- Remove the yellow "Draft for review" bar at the top, and the `<meta name="robots" content="noindex">` line in each page's `<head>` so search engines can list it.
