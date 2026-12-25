# Andy7yan.github.io

Personal site at https://andy7yan.github.io, built by GitHub Pages with Jekyll (no build step to run locally).

## Adding a post

Only text that Andy has reviewed goes here. The working record of every piece (idea, drafts, decisions, versions) stays in the private `blogs` repository under `writing/W-NNN-*`.

1. Add `_posts/YYYY-MM-DD-short-english-slug.md` with this front matter:

   ```yaml
   ---
   layout: post
   title: "Post title"
   lang: en          # or zh
   w_id: W-002       # registry number in blogs/writing/index.md
   x_url: ""         # optional: the X post that shares it
   ---
   ```

2. Paste the reviewed text below the front matter.
3. Work in progress can sit in `_drafts/`, which is not published. A post dated in the future is not published until that date (Sydney time) and the next build.

## Other pages

- `rclone-sync/` and `privacy.html`: the page and privacy policy of the Personal Rclone Sync utility. Keep `privacy.html` at this path.
