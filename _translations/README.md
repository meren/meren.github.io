# English translations

Each file in `en/` is the English translation of one post in `_posts/blog/`,
with the same file name. The Turkish post is never changed; its page shows
both languages with a Türkçe | English switch (`_layouts/post.html`), and the
blog index shows the English title and a "TR / EN" badge with flags.

Front matter:

    lang: en
    original: <the post's slug: its file name without the date and .md>
    title: "<English title>"
    translated: <date>

Conventions:

- Keep the original's blocks (paragraphs, quotes, images, `* * *`) one to
  one, in the same order. Switching languages keeps the reader on the same
  paragraph only when the counts match.
- Write image paths as `/images/...`: Liquid such as `{{ site.baseurl }}` is
  not processed in these files.
- Translator's notes go in kramdown footnotes (`[^name]`). Readers see them
  as a bubble when they hover over or tap the number
  (`_includes/footnotes.html`); the list kramdown puts at the end is hidden.
- Italics are the inner voice: keep them exactly where the original has them.
- Plain ASCII quotes, as in the posts.

Links: `?lang=en` (or `?lang=tr`) at the end of any page's address opens it in
that language, and the choice is remembered for the rest of the site.
