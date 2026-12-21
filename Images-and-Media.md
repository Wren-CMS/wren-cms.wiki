# Images and Media

The **Media** tab in the admin handles images. Upload a JPG, PNG, GIF, WebP or
SVG and it appears in a thumbnail grid showing its size — and, usefully, its
markdown address in a small box: **click the box and the markdown is copied**,
ready to paste into any article or page. Deleting an image is a button on its
card. In the editor, the toolbar's **Image** button shows the same pictures,
so you can place one with a click (see [[Writing Content]]).

Images are stored as plain files in a `media/` folder that Wren creates beside
`index.php`. Nothing goes into the database, so backing up your images means
copying that folder, and your files are always exactly where you would look
for them.

The **Site icon** and **Logo** set in Settings are stored in the same folder.

## Validation and safety

Every bitmap upload passes three independent checks — an extension whitelist,
a MIME type sniff, and a real image-decode test — so a script dressed up as
an image is rejected before it ever touches the disk. Filenames are sanitised
(`Holiday Pic (Final)!.JPG` becomes `holiday-pic-final.jpg`), collisions get a
`-2` suffix, and the media folder carries an `.htaccess` guard that refuses to
execute anything code-shaped as a final line of defence.

### SVG

SVG images are accepted since 1.13.0, with care, because an SVG is code as
well as a picture. Each one is checked before it's saved: files containing
scripts, event handlers, embedded web pages, links to other files or XML
entities are refused, with a message saying why. A plain drawing exported from
Inkscape, Illustrator, Figma and the like passes. As a second line of defence,
the media folder's `.htaccess` tells browsers never to run anything in an SVG
opened on its own; Wren adds that rule itself on Apache hosts.

The maximum upload size is whatever your host's PHP allows
(`upload_max_filesize`); the Media page displays the current limit.
