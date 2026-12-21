# Theming

A Wren theme is **one HTML file** named `theme.html` placed beside
`index.php`. Delete the file and the built-in theme returns — that is the
entire risk model of experimenting.

## The tags

Write plain HTML and CSS, and place these where you want things to appear:

`{{site_title}}` `{{tagline}}` `{{page_title}}` (title · site, for `<title>`)
`{{menu}}` `{{content}}` `{{home_url}}` `{{rss_url}}` `{{year}}`
`{{generator}}`

That is the core of the template language. No PHP in the theme, no build step.
Optionally add `{{seo_head}}` inside `<head>` to control where the SEO tags
land; omit it and they are injected automatically.

A few more tags are there when you want them:

- `{{logo}}` shows the **Logo** from Settings as an image (with the site title
  as its alt text), or nothing if no logo is set.
- `{{brand}}` shows the logo if there is one, otherwise the site title as
  text. It's the easiest way to support both: the built-in theme uses
  `<a href="{{home_url}}">{{brand}}</a>`.
- `{{author}}` gives the author's name on an article page, and nothing
  elsewhere.

### Page addresses and business details

Since 1.7.0, two more kinds of tag are available:

- `{{url:privacy}}` gives the address of the page with that slug, written
  correctly whether Pretty URLs are on or off. Use it for footer links such as
  a privacy notice or contact page.
- `[[phone]]`, `[[email]]` and similar show a **business detail** from
  Settings. These exist once a [[starter pack|Starter Packs]] has been
  installed; `[[phone_link]]` gives the phone number without spaces, ready for
  a `tel:` link. A tag with no matching detail shows nothing.

```html
<a href="tel:[[phone_link]]">[[phone]]</a>
<a href="{{url:privacy}}">Privacy notice</a>
```

## A complete minimal theme

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{page_title}}</title>
<style>
  body { max-width: 42rem; margin: 2rem auto; padding: 0 1rem;
         font: 17px/1.65 Georgia, serif; }
  nav a { margin-right: 1rem; }
  .post-meta { color: #888; font-size: .8rem; text-transform: uppercase; }
</style>
</head>
<body>
<h1><a href="{{home_url}}">{{site_title}}</a></h1>
<p>{{tagline}}</p>
<nav>{{menu}}</nav>
{{content}}
<footer><p>&copy; {{year}} &middot; <a href="{{rss_url}}">RSS</a></p></footer>
</body>
</html>
```


## Using a logo image instead of the site title

Since 1.13.0 the simplest way is to upload a **Logo** in Settings and use
`{{brand}}` (or `{{logo}}`) where your theme shows the site title. Wren gives
the image the class `site-logo`, so size it in CSS with `.site-logo`. The
built-in theme does this already.

If you'd rather control the markup yourself, upload the image in the admin's
**Media** tab, then swap the tag for an `<img>` in your `theme.html`. Where
the theme has something like this:

```html
<a href="{{home_url}}">{{site_title}}</a>
```

use this instead:

```html
<a class="logo" href="{{home_url}}">
  <img src="/media/logo.png" alt="{{site_title}}">
</a>
```

Two details make that line worth copying exactly. Keeping the link to
`{{home_url}}` preserves the convention that clicking the logo goes home. And
putting `{{site_title}}` in the `alt` attribute means screen readers and search
engines still get your site's name — Wren substitutes tags anywhere in the
file, including inside attributes — so you lose nothing by replacing the text.

Then size it with CSS rather than in the image tag, so it stays sharp on
high-resolution screens:

```html
<style>
.logo img { display: block; height: 48px; width: auto; }
@media (max-width: 640px) { .logo img { height: 36px; } }
</style>
```

Upload the image at roughly twice the height you intend to display — a logo
shown at 48px looks best from a file around 96px tall — and the browser will
scale it down crisply on retina displays.

**Keep `{{page_title}}` in the `<head>`.** That tag fills the browser tab and
search results, and has nothing to do with the visible header; removing the
visible site name does not remove the need for it.

If your logo is an SVG, you can skip the upload entirely and paste the SVG code
straight into `theme.html` where the title was. It costs no extra request, scales
perfectly at any size, and can be recoloured in CSS — though the file gets
longer and harder to skim, which is the trade-off.

## Classes Wren gives you to style

Content arrives marked up with stable classes. Articles and pages use
`post-title`, `post-meta`, `post-body`, `more` (the read-on link), and
`pagination`. Inside `post-meta`, the author is `post-author`. In article
lists, a pinned article's `<article>` has the class `pinned`, and the text of
a page that shows the article list is in `<article class="list-intro">`
above it. The older and newer links at the foot of an article are a
`<nav class="post-nav">` holding `a.prev` (older) and `a.next` (newer), each
with a `<small>` label. The logo from Settings is `img.site-logo`. The menu marks the current item with `active`; submenu parents
are wrapped in `menu-sub` (plus `active-branch` when the current page is
inside), dropdowns are `menu-drop`, and heading-only labels are `menu-label` —
override those three to restyle dropdowns. Comments use `comments`, `comment`,
`comment-form`, and `comment-notice`.

## Tips

Define your palette as CSS variables at the top of the file so retuning
colours later is a five-second job. Style the content classes so your
typography reaches inside articles. And remember themes are per-site: one
`theme.html`, no options panel — if you want the site to look different, you
edit an HTML file.
