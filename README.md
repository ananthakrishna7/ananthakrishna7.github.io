# Portfolio

A static bilingual portfolio built with Hugo and styled with light and dark palettes based on IBM Carbon, with IBM Plex. GitHub Actions deploys the generated site to GitHub Pages.

## Run locally

Use Hugo 0.170.1 (standard or extended).

```sh
hugo server
```

`hugo --minify` builds into `.pages/`. In GitHub Pages settings, select **GitHub Actions** as the source if it is not already selected. Pull requests run the build. The `main` branch deploys it.

## Update the site

- Edit `content/resume.md` and `content/resume.ja.md` for the English and Japanese résumé. Both can be printed or saved as a PDF from the browser.
- Edit `data/featured-projects.json` to update the homepage cards to match the public GitHub pins, excluding this website repository. This list is separate from the auto-generated GitHub directory.
- The projects page uses `data/projects.json`, a snapshot of public, non-fork repositories. The build refreshes it when GitHub is reachable. Run `python3 scripts/sync-projects.py` to refresh it locally.
- Set `spotify` and `spotifyLabel` in `hugo.toml` to display a public Spotify selection. Add a URL to `donations` to display a support link.
- To display a rotating thoughts panel, add `data/thoughts.json` containing an array of strings.

## Write and preview posts with Obsidian

Obsidian is optional. Use it to write Markdown and edit YAML properties. Hugo renders the site using Go templates under `layouts/`; posts do not need template code.

1. Draft in a private Obsidian vault. When the note and any images are ready to share, copy them into the portfolio checkout. Do not commit private drafts or vault settings: on this public repository, `draft: true` hides a page from the generated site, not from GitHub.
2. Use `content/blog/` for technical writing or `content/creative/` for Hobbies. For example, run `hugo new content creative/my-first-fold.md` and edit the file. Keep the YAML front matter (`title`, `date`, `draft`, `description`); use ordinary Markdown links and images rather than Obsidian-only wikilinks or embeds.
3. English uses `my-first-fold.md`; rename the counterpart `my-first-fold.ja.md` in the same folder to pair a Japanese translation. A post can exist in just one language. If the filenames differ, set the same `translationKey` on both.
4. Run `hugo server -D` to preview, including drafts. Verify links and images in the browser. To publish, set `draft: false`, commit only the public files, and open a PR. Changes deploy from `main` after merge.

Hobbies keeps its introductory cards when no posts are published. New entries appear automatically as Markdown posts are published.

IBM Plex is distributed under the SIL Open Font License. See `static/fonts/OFL.txt`.

The footer uses [IBM Carbon icons](https://github.com/carbon-design-system/carbon/tree/bec2dad9deecded6c3e397c799571e3e57bc9bc2/packages/icons/src/svg/32) under the Apache License 2.0. See `static/icons/carbon/LICENSE`.
