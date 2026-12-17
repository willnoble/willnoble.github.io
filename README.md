# willnoble.me

Personal site and blog, served by GitHub Pages at https://willnoble.me.

## Writing a post

1. Add a Markdown file to `_posts/` named `YYYY-MM-DD-short-title.md`.
2. Start it with front matter:

   ```
   ---
   layout: post
   title: My Post Title
   ---
   ```

3. Write the post in Markdown below that, then commit. GitHub Pages rebuilds the site in a minute or two.

You can do all of this on github.com: open `_posts`, choose **Add file → Create new file**, and commit.

## Other edits

- About page: `index.md`
- Site title and links (LinkedIn, GitHub): `_config.yml`
- Colors and fonts: `assets/style.css` (light and dark mode follow the device setting)
- Images: put them in `assets/` and reference them as `![Alt text](/assets/photo.jpg)`
