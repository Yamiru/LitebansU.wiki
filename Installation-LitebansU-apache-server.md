# Install LitebansU with Apache

Apache is the easy one. The site comes with a file called `.htaccess`, and Apache reads it by itself. That file
sends each page to the right place and hides the private files. You only need to tell Apache that it may read it.

Other pages:
- nginx: [Install LitebansU with nginx](Installation-LitebansU-NGINX-server.md)
- nginx in a folder: [nginx subfolder](LitebansU-nginx-subfolder.md)
- Changing how the site looks: [Templates](LitebansU-templates.md)

Where you see `litebans.example.com`, write your own address. Where you see `8.3`, write your PHP version.

## Step 1: Install PHP and switch on the Apache parts

```bash
sudo a2enmod rewrite headers expires deflate
sudo apt update
sudo apt install php8.4 php8.4-mysql php8.4-mbstring php8.4-intl php8.4-gd php8.4-curl php8.4-xml php8.4-zip libapache2-mod-php8.4 unzip
sudo systemctl reload apache2
```

Check that PHP can make WebP pictures:

```bash
php -r "var_dump(function_exists('imagewebp'));"
```

You want to see `bool(true)`.

## Step 2: Copy the files and set permissions

```bash
sudo mkdir -p /var/www/litebans
sudo unzip LitebansU.zip -d /var/www/litebans
cd /var/www/litebans
sudo mkdir -p data/avatars demos/data logs site-templates
sudo chown -R www-data:www-data data demos/data logs site-templates
sudo chmod -R u+rwX,g-rwx,o-rwx data demos/data logs site-templates
```

`www-data` is the account Apache uses on Ubuntu and Debian. The site saves its own files in these folders.

## Step 3: Own domain

Make the file `/etc/apache2/sites-available/litebans.conf` and put this in it. Change the address and the folders.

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

`AllowOverride All` is the important line. It lets Apache read `.htaccess`.

Now point your domain to the server. In your DNS settings, add an A record with the IP address of your server.
Then get the free certificate and turn the site on:

```bash
sudo apt install certbot
sudo systemctl stop apache2
sudo certbot certonly --standalone -d litebans.example.com \
  --pre-hook "systemctl stop apache2" --post-hook "systemctl start apache2"
sudo a2enmod ssl
sudo a2ensite litebans
sudo apachectl configtest
sudo systemctl start apache2
```

`apachectl configtest` only checks the file. You want to see `Syntax OK`.

## Step 3b: Or in a folder of another site

If you want `example.com/litebansU`, copy the files to `/var/www/example/litebansU`. Then add this to your site's
virtual host:

```apache
<Directory /var/www/example/litebansU>
    AllowOverride All
    Require all granted
</Directory>
```

In `.env`, write the address with the folder at the end:

```
SITE_URL=https://example.com/litebansU
```

Add this line to the `robots.txt` of `example.com`, so search engines find the sitemap:

```
Sitemap: https://example.com/litebansU/sitemap.xml
```

If only the front page works and all other pages say "not found", `AllowOverride All` is missing.

## Step 4: Upload size for evidence

Evidence files can be up to 500 MB. With the Apache PHP module, the file `demos/.htaccess` sets the limits for you.
With PHP-FPM that file does not work. Then put these lines in `php.ini` and restart PHP:

```ini
upload_max_filesize = 512M
post_max_size       = 512M
max_execution_time  = 600
memory_limit        = 512M
```

## Step 5: Fill in the settings and clean up

1. Fill in the `.env` file, or open `https://litebans.example.com/install.php` and let the installer do it. The nginx
   page explains each line in its Step 7.
2. Open the site. You should see your bans on the front page.
3. Delete `install.php` and `hash.php`. Anyone could use them to change your settings.

   ```bash
   sudo rm /var/www/litebans/install.php /var/www/litebans/hash.php
   ```
4. Check that private files are hidden. Each line must show `403` or `404`, never `200`:

   ```bash
   curl -sI https://litebans.example.com/data/users.dat             | head -1
   curl -sI https://litebans.example.com/demos/data/staff_notes.php | head -1
   curl -sI https://litebans.example.com/config/app.php             | head -1
   curl -sI https://litebans.example.com/.env                       | head -1
   ```

If you use Cloudflare, write its addresses after `TRUSTED_PROXIES=` in `.env`, separated by commas. Without that,
the site sees only Cloudflare's address and cannot tell visitors apart.

## If something does not work

- Only the front page works: `AllowOverride All` is missing.
- Error 500: run `sudo tail -n 30 /var/log/apache2/litebans.error.log`.
- Settings do not save: run the `chown` line from Step 2 again.
- Uploads fail: see Step 4.
