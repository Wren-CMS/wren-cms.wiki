# Settings Reference

Everything on the admin's Settings screen, in order.

**Site address** is the one address search engines should use for your site,
such as `https://example.com`. Wren uses it for canonical links, the sitemap,
`robots.txt`, RSS and IndexNow, and sends visitors who arrive on the `www.` or
`http://` form of the same domain to it with a permanent redirect, so search
engines see one site rather than two. It's filled in automatically the first
time you use the admin after installing or upgrading; check it's the address
you want. Leave it blank to use whatever address each visitor arrived on.
The admin is never redirected, so a mistake here can always be corrected, and
a site that has moved to a new domain is never sent back to its old one: every
admin page instead offers a button to use the new address (see
[[Upgrading and Backups]]).

**Site title** and **Tagline** appear in your theme wherever it places
`{{site_title}}` and `{{tagline}}`, and in feeds.

**Home page search title** is the homepage's title in search results; 50 to
60 characters works best. Leave it blank and Wren uses "Site title ·
Tagline".

**Author name** is shown beside the date on articles ("By …") and given to
search engines as the article's author. Each article can override it; leave
it blank for no author.

**Site search description** is what search engines show for your homepage;
leave it blank and the tagline is used. **Social share image URL** is an
optional image (ideally 1200×630) used when links are shared, for any page
that has no picture of its own.

**Site icon** is the little picture in the browser tab: upload an SVG, PNG or
ICO, ideally square. It replaces any icon your theme sets. **Logo** is shown
by themes that use the `{{logo}}` or `{{brand}}` tags, including the built-in
theme, and is given to search engines as the publisher's logo. Both can be
replaced by uploading a new file, or removed with the tick box beside them.

**Homepage shows** turns Wren from blog-first to page-first: pick any
published page and it becomes your front page at `/`. The chosen page leaves
the menu (it *is* Home), pages nested under it appear in a dropdown under
Home, and its old address redirects to `/`. Choose "Latest articles" to
revert. The line beneath says where your articles are listed; to list them on
a page, tick **Show the article list on this page** when editing that page
(see [[Writing Content]]).

**Articles per page** sets listing length before pagination appears.

**Timezone** is used to enter and show scheduled publishing times (Europe/London
by default). Times are stored in UTC, so clock changes are handled for you.

**Business details** appear only after a starter pack has been installed:
the business name, phone number, email and so on that you entered when
installing. Themes show them with tags such as `[[phone]]` (see [[Theming]]),
so changing a detail here updates the header and footer on every page. Text
inside pages and articles was written at install time, so edit that directly.

**Allow comments on articles** is the site-wide comments switch; each post
also has its own (see [[Comments]]).

**Ping search engines on publish** is the IndexNow toggle (see
[[SEO and Feeds]]); on by default.

**Pretty URLs** switches all generated links to the clean `/article-name`
form. It requires the `.htaccess` file from the download on an Apache host
with mod_rewrite — turn it off again if links start returning 404s.

**Tell me when a new version of Wren is out** lets the admin check GitHub for
the latest release, at most twice a day and only while you're signed in, and
show a notice with a download link when there's a newer one. The line at the
bottom of Settings shows your version and when Wren last checked, with a
**Check now** button.

Below the settings, **Starter packs** links to the packs screen, where you can
install a ready-made design and content (see [[Starter Packs]]).

Then come the security panels. **Change password** does what it
says, requiring your current password first. **Two-factor authentication**
adds a six-digit code to signing in — see [[Two-Factor Authentication]]. There is no self-service reset (Wren sends no email),
so keep the password somewhere safe; recovery is covered in
[[Troubleshooting]]. A **Theme licence** panel appears only when your theme
is a licensed one from a Wren Shop.
