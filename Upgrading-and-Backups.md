# Upgrading and Backups

## Upgrading

Replace `index.php` with the new version. That is the entire procedure — your
content, settings, comments, and images live in the database and the media
folder, and the database updates its own structure automatically on the next
page load. This has been the upgrade path since the first release and, as of
1.0, it is a promise.

Since 1.10.0 the admin tells you when a new version is out, with a link to the
download (see [[Settings Reference]]). Versions are announced at
<https://github.com/Wren-CMS/wren-cms/releases> and the changelog in the
repository records every change.

## Moving a site

To move a site to a new host, or from a development address to its real
domain, copy the whole folder (see Backups below) to the new place. Nothing
inside needs editing.

Then sign in to the admin at the new address. Every admin page will show a
notice that the site is being used at a different address from its **Site
address**, with a button to use the new one. Press it: search engines are
then given the new address. Until you do, the site still works at the new
address, but canonical links and the sitemap point to the old one.

If the move is only between the `www.` and bare forms of the same domain, or
from `http` to `https`, Wren handles it: those are redirected to the Site
address automatically.

On Apache hosts, take the `.htaccess` file with you. If it's missing, every
page except the homepage gives a 404 (see [[Troubleshooting]]).

## Backups

Your entire site is the folder containing `index.php`: the engine, `wren.db`
(all content and settings), `media/` (your images, site icon and logo), and
`theme.html` if you have one, plus any `packs/` folder and the dated
`theme-….html.bak` copies a starter pack install keeps of your old theme.
**Backing up is copying that folder**; restoring is copying it back.
Download it over FTP or your host's file manager on whatever schedule suits
how often you write. Because SQLite is a single file, there are no database
exports to wrangle — though avoid copying `wren.db` at the exact moment you
are saving a post; a quiet moment is a consistent backup.
