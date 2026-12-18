# Task: add working mirrors of two old D3 visualizations under `mirrors/`

## Goal

Add self-hosted, working copies of two archived data-visualization projects to this website, so they are served at:

- `<site>/mirrors/growth-of-a-nation/`
- `<site>/mirrors/datastripes/`
- `<site>/mirrors/` (a small index page listing both, with credits)

Both originals are broken on their GitHub Pages sites. Each one loads its JavaScript libraries from plain `http://` URLs, and browsers block those on HTTPS pages (mixed content). The fix is to vendor the libraries locally and point the pages at the local copies. Do not change any visualization code beyond the edits listed below.

## Step 0: Figure out where static files go

Inspect this repo before copying anything:

- Identify the site generator (plain HTML, Jekyll, Hugo, Eleventy, Astro, Next, etc.) and the deploy method (GitHub Pages branch, GitHub Actions, Netlify, etc.).
- Pick the directory whose contents are copied verbatim to the site root. Examples: repo root for plain HTML or Jekyll, `static/` for Hugo, `public/` for Astro/Next/Vite. Create `mirrors/` there, so the URLs above resolve.
- Jekyll: no folder in these projects starts with `_` or `.`, so Jekyll copies them as-is. Confirm `mirrors` is not listed under `exclude:` in `_config.yml`. Do not add front matter to any mirrored file.
- If the site has a link checker or HTML linter (html-proofer, lychee, etc.) in CI, exclude `mirrors/` from it so third-party HTML does not fail the build.

Tell me which directory you chose and why before moving on.

## Step 1: Copy the sources at pinned commits

Clone each repo into a temporary directory **outside** this repo, check out the pinned commit, and copy everything except `.git/`:

| Mirror | Source repo | Pinned commit | Destination |
|---|---|---|---|
| Growth of a Nation | `https://github.com/laurenwood/laurenwood.github.io` | `7e85387311749b2fe22d33397f39cdaafba2603c` | `mirrors/growth-of-a-nation/` |
| datastripes | `https://github.com/carlmanaster/datastripes` | `57ccc6476b924d9e71a054b09275f95b424a89fa` | `mirrors/datastripes/` |

Do not commit nested `.git` directories or git submodules.

## Step 2: Vendor the libraries

Get these exact versions from the npm registry, using `npm pack <pkg>@<version>` and extracting `package/<file>`. Then verify each SHA-256. Stop and report if a hash does not match.

| Package@version | File in package | Save to | SHA-256 |
|---|---|---|---|
| `queue-async@1.0.7` | `queue.min.js` | `mirrors/growth-of-a-nation/libs/queue/queue.min.js` | `c2f3b9dfb8b06996e587910a6cbd1a425ca38ed00392c019d5fa87fd4d337660` |
| `d3@3.5.17` | `d3.min.js` | `mirrors/datastripes/resource/js/vendor/d3.min.js` | `76c39718d1c0a3fb321676b3b7e29306c0907919a5716d5728bd1b08ae0169e7` |
| `underscore@1.8.3` | `underscore-min.js` | `mirrors/datastripes/resource/js/vendor/underscore-min.js` | `a1b6400a21ddee090e93d8882ffa629963132785bfa41b0abbea199d278121e9` |

Note: Growth of a Nation already ships its own d3 (v3.5.5) in `libs/d3/d3.js`. Leave that file as it is.

## Step 3: Patch the HTML

Make exactly these replacements and nothing else.

`mirrors/growth-of-a-nation/index.html`:
- `http://d3js.org/queue.v1.min.js` becomes `libs/queue/queue.min.js`
- `http://fonts.googleapis.com/css?family=PT+Sans:400,700` becomes `https://fonts.googleapis.com/css?family=PT+Sans:400,700`
- `http://youtu.be/eYcAZct7ETA` becomes `https://youtu.be/eYcAZct7ETA` (a link only, but it keeps the page clean)

`mirrors/datastripes/index.html`:
- `http://d3js.org/d3.v3.min.js` becomes `resource/js/vendor/d3.min.js`
- `http://underscorejs.org/underscore-min.js` becomes `resource/js/vendor/underscore-min.js`

At the top of each `index.html`, right after `<!DOCTYPE html>`, add an HTML comment like this:

```html
<!-- Mirror of https://github.com/<owner>/<repo> at commit <hash>, by <author>.
     Changes: insecure http:// library URLs replaced with local copies so the page works over HTTPS.
     No other changes. -->
```

Then grep both mirror folders for `src="http://` and `href="http://`. Report anything left over. Plain hyperlinks inside comments or text are fine. Scripts, stylesheets, fonts and data are not.

## Step 4: Add credits

Create `mirrors/index.html`: a minimal page in the site's existing style (use the site's layout or template if it has one) listing both mirrors. For each one, include:
- Title, linked to the mirror.
- Author and year: Lauren Wood, 2015, Harvard CS171 final project / Carl Manaster, 2015–2017.
- A link to the original repo and the original site URL.
- One line saying it is an unmodified mirror apart from the HTTPS library fix.

Do not remove or change the original authors' credits or footers inside the mirrored pages.

Do not add the mirrors to the site's main navigation unless I ask.

## Step 5: Test

1. Build the site the way it is normally built (or serve the repo root if it is plain HTML) and serve the output locally.
2. Open each mirror and check:
   - **Growth of a Nation:** the US map draws (thousands of `path` elements in `#mapVis`), and the year slider and "Play Sequence" button work.
   - **datastripes:** clicking "Random Data" draws ten columns. Clicking a column header (for example "Column 3") sorts that column.
   - **Both:** no JavaScript errors in the console, and no failed requests in the network log.
3. If Playwright or headless Chrome is available, script these checks and save a screenshot of each page. Otherwise tell me which checks you could not run.
4. Confirm the URLs resolve under a subpath, not only at the site root. All asset paths in both projects are relative, so this should work as-is.

## Step 6: Commit

- Work on a new branch named `add-viz-mirrors`.
- Use one commit, or two (one per mirror plus the index page), with a clear message.
- **Do not push or deploy.** Show me the file list, the diff for the hand-edited files (`index.html` patches, `mirrors/index.html`, any config change), and the test results, then wait for my go-ahead.

## Notes

- The total size is about 24 MB for Growth of a Nation (mostly `data/`) and about 0.3 MB for datastripes. This is fine for GitHub Pages. Do not use Git LFS.
- Neither source repo has a license file. Keep all author credits intact, and do not add a license file to the mirror folders.
