# LitebansU Apache

This guide sets up LiteBans web panel on Apache 2.4, on its own domain or in a subfolder of a site you
already have. The `.htaccess` that comes with the panel does the routing, hides the private folders and sets
the caching, so you don't need any extra rules as long as Apache is allowed to read it.

For nginx, see the [Installation Guide](Installation-LitebansU-NGINX-server.md) and the
[subfolder page](LitebansU-nginx-subfolder.md).

## 1. Enable Modules and Install PHP

```bash
sudo a2enmod rewrite headers expires deflate
sudo apt update
sudo apt install php8.3 php8.3-mysql php8.3-mbstring php8.3-intl php8.3-gd php8.3-curl php8.3-xml libapache2-mod-php8.3
sudo systemctl reload apache2
```

You need PHP 8.0 or newer. For another version replace `8.3` in the commands. With PHP-FPM install
`php8.3-fpm` instead of the Apache module and enable `proxy_fcgi` and `setenvif`.

`php-gd` has to come with WebP support (the Debian and Ubuntu packages do). The panel converts uploaded
evidence images to WebP with it. If you also install `ffmpeg`, uploaded videos are re-encoded to a smaller
MP4 in the background. That works only when PHP may call `exec()`, otherwise the original is kept.

## 2. Own Domain

Create `/etc/apache2/sites-available/litebans.conf`. Replace `litebans.example.com` and the paths with
your own.

```apache
<VirtualHost *:80>
    ServerName litebans.example.com
    Redirect permanent / https://litebans.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName litebans.example.com
    DocumentRoot /var/www/litebans

    SSLEngine on
    SSLCertificateFile    /etc/letsencrypt/live/litebans.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/litebans.example.com/privkey.pem

    <Directory /var/www/litebans>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/litebans.error.log
    CustomLog ${APACHE_LOG_DIR}/litebans.access.log combined
</VirtualHost>
```

Point the DNS record of the subdomain at your server, then get the certificate and enable the site:

```bash
sudo certbot --apache -d litebans.example.com
sudo a2ensite litebans
sudo apachectl configtest && sudo systemctl reload apache2
```

## 3. Subfolder

To run the panel at `example.com/litebansU`, upload the files to `/var/www/example/litebansU` and allow
`.htaccess` for that folder inside the virtual host of your site:

```apache
<Directory /var/www/example/litebansU>
    AllowOverride All
    Require all granted
</Directory>
```

Nothing in `.htaccess` has to change. In `.env` set `SITE_URL=https://example.com/litebansU`.

Search engines only read the robots.txt at the root of the domain, so add the sitemap of the subfolder to
the robots.txt of `example.com`:

```
Sitemap: https://example.com/litebansU/sitemap.xml
```

If only the home page loads and every other page gives a 404, `AllowOverride All` is missing.

## 4. PHP Upload Limits

Evidence uploads can be up to 500 MB. With mod_php the `.htaccess` in the `demos` folder sets the limits.
With PHP-FPM or FastCGI they come from `demos/.user.ini`. If your host ignores both, set them in
`php.ini`:

```ini
upload_max_filesize = 512M
post_max_size       = 512M
max_execution_time  = 300
memory_limit        = 256M
```

## 5. Permissions

Give the web server user write access to the folders where the panel keeps its data:

```bash
sudo chown -R www-data:www-data data demos/data logs
sudo chmod -R u+rwX,g-rwx,o-rwx data demos/data logs
```

If `data/` is not writable, Google and Discord sign-in stay off on purpose and the login page tells you
why. Nobody can become admin by accident.

## 6. Upload Files & Configure Environment

1. Upload the LiteBans web files to your web root.
2. Edit the `.env` file with your database and site settings, or open `https://litebans.example.com/install.php`.
3. Visit the site in your browser and confirm it loads and connects to the database.
4. Delete `install.php` and `hash.php`.
5. Check that the private folders are blocked. None of these may print 200:

   ```bash
   curl -sI https://litebans.example.com/data/users.dat             | head -1
   curl -sI https://litebans.example.com/demos/data/staff_notes.php | head -1
   curl -sI https://litebans.example.com/config/app.php            | head -1
   curl -sI https://litebans.example.com/.env                      | head -1
   ```

✅ Done! Your LiteBans panel is now live and secure.
