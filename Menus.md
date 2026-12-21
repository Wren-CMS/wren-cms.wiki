# Menus

The site menu is built automatically from your published pages and links, in
order of their **menu position** (lower numbers first; ties order
alphabetically). Home always comes first. The current location is marked with
an `active` class your theme can style.

## Pages that stay out of the menu

Every page has a **Show in menu** tick, on by default. Untick it for pages
such as Thanks, Privacy or a form's error page: they work as normal and can be
linked from anywhere, but they don't appear in the menu. The Pages list tags
them "not in menu".

## Menu links

The **Links** tab creates menu entries that point anywhere — another site, a
document, a mailto address. A link has a label, a URL, a position, and a
"Shown in menu" tick. Bare domains are normalised to `https://` automatically, and an **Open in a
new tab** tick makes a link open in a new browser tab (useful for links off
your site; internal pages are politer left in the same tab).
Every link's slug also works as a short URL on your own site: a link named
Download pointing at your latest release means `yoursite.com/download`
redirects there.

## Dropdown submenus

Pages and links can nest **one level** under any top-level page or link: set
the **Menu parent** field in the editor. The parent renders as a dropdown that
opens on hover and on keyboard focus, with sensible default styling injected
automatically (override `.menu-sub` and `.menu-drop` in your theme if you want
a different look). Visiting a child marks the parent branch active. If a
parent is deleted, demoted to a child itself, unpublished or taken out of the
menu, its children are promoted to the top level rather than lost.

### A dropdown under Home

On a page-first site (see [[Settings Reference]]), pages whose menu parent is
the homepage appear in a dropdown under **Home**. So a menu like *Home ▸
Services, Prices, Opening hours* is made by setting each of those pages'
**Menu parent** to your homepage.

## Heading-only labels

To group items under a heading that is not itself a destination — say, a
**Company** item holding About, Privacy and Contact — create a **link with a
blank URL**. It renders themed like the rest of the menu, navigates nowhere,
and can parent a dropdown. Its own address harmlessly redirects to the
homepage.

## Where the articles go

Since 1.16.0 there's no separate articles entry: the article list is shown on
whichever page has **Show the article list on this page** ticked, and that
page sits in the menu like any other, with its own name, position and parent
(see [[Writing Content]]). A page-first site with no such page shows no
articles link at all, which suits a site without articles.
