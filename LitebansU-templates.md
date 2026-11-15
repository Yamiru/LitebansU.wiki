# Templates: change how LitebansU looks

A template is the look of your site: colors, header, lists, detail pages. You can switch between templates with a
click. Your data stays the same. Only the way it looks changes.

Three templates come with LitebansU:

- default: the original look.
- bulma: a newer look with a dark and a light mode and a soft background.
- frost: a calm, cold look in ice blue and slate, also with dark and light mode.

## Switch the template

Choose one way:

1. Sign in to the admin panel. Open Settings, find "Site Template", pick one, press "Save Settings".
2. Or open "SEO & Tracking", find "Templates", press "Activate" next to the one you want.
3. Or write `TEMPLATE=frost` in the `.env` file (use `bulma` or `default` for the others).

If you do both, the admin panel wins over `.env`.

## What a template changes

A template restyles a page only if it has a file for that page. If it has no file for a page, that page looks
completely like the default template. So a page is never half in one style and half in another.

This means your own template can start small. Two files are enough. Add more later.

The admin panel keeps the default look, always. So do the plain error screens that appear before the site starts.

These are the files a template can have. Only the first two are required.

| File | What it shows |
| --- | --- |
| `header.php`, `footer.php` | the top and bottom of every page |
| `home.php` | the front page |
| `punishments.php` | the lists of bans, mutes, warnings and kicks |
| `detail.php` | one punishment |
| `stats.php` | statistics |
| `protest.php` | the page about asking for an unban |
| `search.php` | search |
| `privacy.php` | the privacy page |
| `error.php` | the error page |
| `admin/login.php` | the admin sign-in page |

Bulma and frost have all of them.

## Make your own template

A template is a folder:

```
my-template/
  template.json
  header.php
  footer.php
  home.php
  assets/
    style.css
```

The file `template.json` says who it is:

```json
{
  "id": "my-template",
  "name": "My template",
  "version": "1.0",
  "author": "Your name",
  "framework": "plain CSS",
  "description": "A short sentence about it"
}
```

The `id` is the folder name. Use 2 to 31 small letters, digits or dashes. Do not use `default`, `bulma` or
`frost`. Those are taken.

There are two ways to add it:

- In the admin panel: pack the folder into a `.zip` with `template.json` right inside. Open "SEO & Tracking", go to
  "Templates", pick the zip and press "Upload template".
- By hand: copy the folder into the `site-templates` folder on the server. The site finds it by itself.

The upload has some rules, to keep your site safe. The zip can be up to 8 MB. Only these file types are accepted:
`php`, `json`, `css`, `js`, `png`, `jpg`, `gif`, `webp`, `ico`, `woff`, `woff2`, `ttf` and `txt`. SVG files are not
accepted, because they can hide scripts. The server needs the PHP `zip` add-on.

Be careful. A template has PHP code, and that code runs on your server with the same power as the site. Upload
only templates from people you trust. Only an administrator can upload one.

## Handy things inside a template

- `$config` has the site settings.
- `$lang->get('nav.bans')` gives a translated word.
- `url('bans')` gives the address of a page.
- `asset('assets/css/icons.css')` gives the address of a file.
- `$controller->avatarUrl($uuid, $name)` gives the picture of a player's head.
- `$controller->formatDate($time)` writes a date.
- `\core\TemplateManager::assetUrl('my-template', 'style.css')` gives the address of a file in your template's own
  `assets` folder.
- `templates/partials/seo-head.php` has all the tags for search engines and sharing. Put this line at the top of your
  `header.php`, then add your own style links, `</head>` and `<body>`:

  ```php
  <?php include __DIR__ . '/../../templates/partials/seo-head.php'; ?>
  ```
- Icons are small SVG pictures: `<i class="fas fa-ban"></i>`. The list is in `assets/css/icons.css`.

The easiest start is to copy the folder `site-templates/frost` and change it.

## Player heads

In Settings, under "Avatar Configuration", there is a switch to keep player heads on your own server. It is off by
default. When it is on, the site downloads each head once, makes it a small WebP picture, and saves it in
`data/avatars/`. After that, visitors get the head from your site. Your web server needs the `/avatar/` rule from
the install pages for this to work.
