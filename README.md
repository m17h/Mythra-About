# Mythra-About

The "About" pages that [Mythra Work](https://github.com/m17h/Mythra-Work-Updates) shows for each Mythra
app. Each app has one folder, named by its id, with an `about.json` and its screenshots. Mythra Work
reads them from this repo's `main` branch, so a push here changes the page without a new version of
Mythra Work or of the app.

| Folder | App |
| --- | --- |
| `mythra-code` | Mythra Code |
| `mythra-ledger` | Mythra Ledger |
| `mythra-quill` | Mythra Quill |
| `mythra-chat` | Mythra Chat |
| `mythra-harness` | Mythra Harness |
| `agent-relay` | Agent Relay |
| `mythra-type` | Mythra Type (called FlowType before 2.2.0) |
| `mythra-bench` | Mythra Bench |

## Change a page

1. Edit the app's `about.json`. To change a screenshot, add the new file, put its name in
   `about.json` and delete the old file.
2. Check it, from a checkout of Mythra Work: `npm run about -- check <this folder>`.
   `npm run about -- preview <this folder>` shows it in Mythra Work's browser preview.
3. Commit and push to `main`. Mythra Work picks it up at its next check for updates: when it starts, or
   when you press the check button. GitHub can take about five minutes to serve a new file.

If a page breaks a rule below, Mythra Work ignores it and keeps showing the last good one. If a folder is
removed, it shows the page built into Mythra Work.

## A page for a version that isn't out yet

Set `"appliesFrom": "2.0.0"`. Mythra Work shows the page once 2.0.0 is installed or is the app's latest
release, and until then keeps showing the page it had before. When you edit a page for the current version, keep
its `appliesFrom` as it is.

## Format

```jsonc
{
  "schema": 1,
  "id": "mythra-code",               // the folder's name
  "appliesFrom": "2.0.0",            // optional, see above
  "minWorkVersion": "0.3.0",         // optional: older versions of Mythra Work ignore this page
  "tagline": "One short line.",
  "intro": "Two or three sentences.",
  "highlights": [{ "icon": "Bot", "title": "…", "body": "…" }],
  "screenshots": [{ "file": "01-thread.webp", "alt": "…", "caption": "…", "theme": "light" }],
  "sections": [{ "title": "Good for", "body": "…", "bullets": ["…"] }],
  "requirements": ["…"],             // optional
  "links": [{ "label": "Source code on GitHub", "url": "https://github.com/…" }], // optional
  "license": "Open source (MIT)"     // optional
}
```

- All text is plain text. HTML is refused, and Markdown shows up as typed. In `intro` and a section's
  `body`, a blank line (`\n\n`) starts a new paragraph.
- Longest texts, in characters: tagline 140, intro 800, titles and link labels 60, highlight body 300,
  alt 400, caption 200, section body 1200, bullets and requirements 300, license 120.
- How many: 3 to 6 highlights, 1 to 6 screenshots, up to 6 sections with up to 10 bullets each, up to
  8 requirements and 4 links.
- `icon` is a [Lucide](https://lucide.dev/icons) icon name in PascalCase. Mythra Work includes a selection, and
  shows a star for any other. The check names those.
- Screenshots are still WebP images of up to 512 KB and 4096 × 4096 pixels, with lowercase file names
  (`a-z`, `0-9`, `-`, `_`). `theme` is `light` or `dark`.
- Links go to `https://github.com/` or `https://mythra.work/`.
- `about.json` is at most 64 KB. Fields that Mythra Work doesn't know are ignored.

Everything here is public. Screenshots show demo data only: no real names, files, paths or keys.
