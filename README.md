# LoganChu.github.io

Personal site, built by GitHub Pages with Jekyll. `index.html`, `styles.css` and
`script.js` are hand-written; the blog lives in `_posts/`.

## Writing a post

1. Copy `_drafts/style-reference.md` to `_posts/YYYY-MM-DD-short-slug.md`.
2. Fill in the front matter (title, description, optional source / takeaway /
   prereqs, tags, `math: true` if the post has equations) and write in Markdown.
3. Push. GitHub Pages rebuilds and the post appears at `/blog/short-slug/`,
   on `/blog/`, in the homepage's Writing section, and in `/feed.xml`.

The style reference shows every formatting feature: code, math, tables,
images with captions, footnotes, table of contents.

Until the first post exists, the homepage's Writing section and nav link stay
hidden, so nothing changes on the live site.

Work in progress can sit in `_drafts/` (no date in the filename), which is never published.

## Previewing locally

With Docker running:

```sh
docker run --rm -it -p 4000:4000 -v "$PWD":/site -w /site ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0 --drafts --livereload"
```

Then open http://localhost:4000. `--drafts` also shows what's in `_drafts/`.
