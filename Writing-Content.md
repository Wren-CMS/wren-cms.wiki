# Writing Content

Wren has three content types, all managed from the admin. **Articles** are
dated posts: they appear on the article list newest-first and in the RSS
feed, and readers can comment on them. **Pages** are timeless: they appear in
the site menu and suit things like About or Contact. **Links** are menu
entries that point anywhere (covered in [[Menus]]).

## The editor

Every article and page has a title, a slug (the address — leave it blank and
Wren makes one from the title, resolving collisions with a `-2` suffix), a
markdown body, and a Published tick. Untick Published and the item becomes a
draft only you can see. Articles and pages each have an **Allow comments**
tick (see [[Comments]]) and a **Hide from search engines** tick (see
[[SEO and Feeds]]).

For search engines and social media, each also has:

- **Search description**: the sentence shown under the title in search
  results (see [[SEO and Feeds]]).
- **Search title**: optional. The title in search results, used on its own
  instead of "Title · Site title". The editor counts the characters; 50 to 60
  works best.
- **Share image**: optional. The picture shown when the page is shared. Pick
  one from Media or paste an address. Leave it blank and Wren uses the first
  picture in the text, then the site's share image.

Pages additionally have a menu position, a menu parent, a **Show title on the
page** tick (untick it for a homepage that shouldn't display its own name), a
**Show in menu** tick (see [[Menus]]), and **Show the article list on this
page** (below).

Articles additionally have:

- **Author**: leave it blank to use the Author name from Settings.
- **Date**: the date shown on the article and the one lists are sorted by.
  Change it to move an article; it can't be in the future. The editor also
  shows when the article was last updated. An article is dated when it's
  first published, not when the draft was started.
- **Publish on**: set a future date and time and the article publishes itself
  then, dated to the minute you chose, with no cron job needed. Times use the
  Timezone in Settings. Scheduled articles show as "Scheduled · 4 Nov 09:00"
  in the admin list. Clear the field to un-schedule.
- **Pin to top**: keeps the article first in article lists, whatever its date.
- **Summary for lists**: shown in article lists instead of the automatic
  excerpt. It's markdown, so it can include a picture.

One convention to know: **do not start the body with a `#` heading repeating
the title** — Wren renders the title as the page heading for you, so you would
get it twice.

## The toolbar and preview

Above the Body and Summary boxes is a toolbar with buttons for bold, italic,
headings, links, bulleted and numbered lists, quotes and code. Ctrl+B, Ctrl+I
and Ctrl+K (⌘ on a Mac) work too. With text selected, a button wraps it; with
nothing selected, it inserts sample text ready to type over. Pressing a list,
quote or heading button again takes it off, and every button can be undone
with Ctrl+Z.

**Image** shows the pictures in your Media library; click one to put it in the
text. **Preview** shows the text as Wren will render it, without saving.

## Markdown

The body is markdown. Wren supports `# headings` through `###### `, `**bold**`,
`*italic*`, `[links](https://example.com)`, `![images](/media/photo.jpg)`,
bulleted and numbered lists, `> blockquotes`, horizontal rules (`---`),
`` `inline code` ``, and fenced code blocks:

    ```
    code here is displayed verbatim and never executed or templated
    ```

Raw HTML passes straight through — you are the site's trusted author, so if
you want a `<figure>`, an inline SVG, or a scoped `<style>` block, paste it in.
One rule when embedding larger HTML: keep blank lines *between* blocks, never
*inside* an HTML block, because blank lines are how Wren separates blocks.

## The article list

On a site whose homepage shows "Latest articles" (the default), the homepage
lists your articles. To list them on a page instead, edit that page and tick
**Show the article list on this page**: the page's own text appears at the
top, with the latest articles below it. Because it's an ordinary page, its
name, address, menu position and dropdown are set like any other page's, and
it can even be the homepage. Only one page can show the list; ticking the box
on another page moves the list there. The Pages list tags it "article list".

The list shows each article's title, date and author, then its summary or an
automatic excerpt taken from the beginning of its text. Pinned articles come
first. Length is controlled by **Articles per page** in Settings, with
older/newer pagination appearing automatically.

Each article page ends with links to the next older and next newer article,
by date. Articles hidden from search engines, drafts and scheduled articles
are never linked this way.
