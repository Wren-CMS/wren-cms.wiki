# SEO and Feeds

Wren handles search engine plumbing automatically; the parts you write are
titles and descriptions.

## One site address

Set the **Site address** in Settings (see [[Settings Reference]]). Wren uses
it for every address search engines see, and redirects the `www.` and
`http://` forms of your domain to it, so Google sees one site rather than two.

## Titles and descriptions

Every article and page has a **Search description** field — the sentence
search engines show under your title, and the text used when links are shared
socially. Aim for roughly 155 characters written for humans. Leave it blank
and Wren generates one from the opening of the text. The homepage uses the
site search description from Settings, falling back to the tagline.

The page title in search results is normally "Title · Site title". Set a
**Search title** on an article or page to use your own wording instead, and
the **Home page search title** in Settings for the homepage, which otherwise
uses "Site title · Tagline".

## What every page carries

Wren outputs a canonical URL, the meta description, Open Graph tags
(site name, type, title, description, URL and share image), and a Twitter card
tag on every public page. When there's a share image, the Twitter card is
the large-picture kind. These are injected into any theme automatically; a
theme can control their position by including `{{seo_head}}`.

The share image is the page's **Share image**, otherwise the first picture in
its text (with its description as the image's alt text), otherwise the site's
**Social share image** from Settings.

Lists of articles have a single main heading, with each article in the list
as a second-level heading.

### Articles

Article pages also carry their published and updated times and their author,
plus structured data (a `BlogPosting`) that Google uses for article results:
headline, description, dates, image, author, and the site as publisher, with
your Logo from Settings when there is one.

## Hide from search engines

Some pages exist only to be landed on, such as a form's thank-you page. Tick
**Hide from search engines** on that page or article and Wren adds a
`noindex` tag, leaves it out of `sitemap.xml` and doesn't ping IndexNow for
it. It still works for anyone with the link, and hidden articles stay in the
RSS feed.

## Sitemap and robots

`/sitemap.xml` is generated live from your published articles and pages, with
last-modified dates. `/robots.txt` welcomes crawlers and points them at the
sitemap. Submit the sitemap once to Google Search Console and Bing Webmaster
Tools and you are done — it updates itself thereafter.

## IndexNow

When you publish, update, or delete an article or page — or approve a
comment — Wren sends one small ping to IndexNow, the protocol shared by Bing,
DuckDuckGo, Yandex, Seznam, and Naver, and those engines recrawl the page
within minutes. (Google does not participate; it uses the sitemap.) There is
nothing to configure: the verification key generates itself and Wren serves it
automatically. Pings are fire-and-forget with a short timeout, so publishing
never blocks or breaks on hosts without outbound requests. A Settings tick
turns the whole thing off.

## RSS

`/rss` is a standard RSS 2.0 feed of your ten newest articles, linked from the
default theme footer and advertised in the page head for feed readers. An
article's summary, if it has one, is used as its description in the feed.
