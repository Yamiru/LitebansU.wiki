# Install LitebansU with nginx

This page shows how to put LitebansU on its own web address, like `https://litebans.example.com`. You copy a few
commands and change a few names. That is all.

Other pages:
- LitebansU inside a folder of another site: [nginx subfolder](LitebansU-nginx-subfolder.md)
- Apache instead of nginx: [Apache](LitebansU-apache.md)
- Changing how the site looks: [Templates](LitebansU-templates.md)

Where you see `litebans.example.com`, write your own address. Where you see `8.3`, write your PHP version.

## What you need

- A Linux server (Ubuntu or Debian) with nginx.
- A domain name that you control.
- The database that the LiteBans plugin uses: its host, name, user and password.

## Step 1: Install PHP

LitebansU runs on PHP. Copy these two lines into the terminal.

```bash
sudo apt update
sudo apt install php8.3-fpm php8.3-mysql php8.3-mbstring php8.3-intl php8.3-gd php8.3-curl php8.3-xml php8.3-zip unzip
```

Now ask PHP if it can make WebP pictures. The site needs this for evidence screenshots.

```bash
php -r "var_dump(function_exists('imagewebp'));"
```

You want to see `bool(true)`. If you see `bool(false)`, install `php-gd` for your PHP version.

## Step 2: Copy the files

This makes a folder for the site, unpacks it, and lets the web server save files in the folders it needs.

```bash
sudo mkdir -p /var/www/litebans
sudo unzip LitebansU.zip -d /var/www/litebans
cd /var/www/litebans
sudo mkdir -p data/avatars demos/data logs site-templates
sudo chown -R www-data:www-data data demos/data logs site-templates
sudo chmod -R u+rwX,g-rwx,o-rwx data demos/data logs site-templates
```

`www-data` is the account the web server uses on Ubuntu and Debian. On some systems it is called `nginx`.

## Step 3: Make the nginx file

Open a new file:

```bash
sudo nano /etc/nginx/sites-available/litebans.conf
```

Paste the text below. Then change these three things:
- `server_name`: your address (it is there twice).
- `root`: the folder from Step 2.
- `php8.3-fpm.sock`: type `ls /run/php/` to see the right name.

Do not delete the blocks at the top that return 404. They hide your private files. nginx does not read the
`.htaccess` file that comes with the site, so these blocks do that job. Only three PHP files may run:
`index.php`, `assets/bundle.php` and `demos/case-evidence.php`.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name litebans.example.com;
    return 301 https://litebans.example.com$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name litebans.example.com;

    root /var/www/litebans;
    index index.php;
    charset utf-8;
    server_tokens off;

    access_log /var/log/nginx/litebans.access.log;
    error_log  /var/log/nginx/litebans.error.log;

    ssl_certificate     /etc/letsencrypt/live/litebans.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/litebans.example.com/privkey.pem;

    client_max_body_size 32m;

    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    add_header Strict-Transport-Security "max-age=15768000" always;

    gzip on;
    gzip_vary on;
    gzip_min_length 256;
    gzip_types text/plain text/css text/xml application/javascript application/json
               application/xml image/svg+xml;

    location ~ ^/(config|core|controllers|templates|lang|data|logs|nginx)(/|$) { return 404; }
    location ^~ /demos/data/                                                   { return 404; }
    location ~ /\.(?!well-known)                                               { return 404; }
    location ~* \.(env|ini|log|sql|bak|dat|key|lock|md)$                       { return 404; }
    location ~ ^/(hash|install)\.php$                                          { return 404; }

    location ~ ^/(robots\.txt|llms\.txt|sitemap\.xml|agent\.json)$ {
        rewrite ^ /index.php last;
    }

    location = /index.php {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param SCRIPT_NAME $fastcgi_script_name;
        fastcgi_read_timeout 300;
    }

    location = /assets/bundle.php {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param SCRIPT_NAME $fastcgi_script_name;
    }

    location = /demos/case-evidence.php {
        client_max_body_size 512m;
        client_body_timeout 600s;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param SCRIPT_NAME $fastcgi_script_name;
        fastcgi_param PHP_VALUE "upload_max_filesize=512M
post_max_size=512M
max_execution_time=600
memory_limit=512M";
        fastcgi_read_timeout 600s;
        fastcgi_max_temp_file_size 0;
    }

    location ~ \.php$ { return 404; }

    location ^~ /avatar/ {
        rewrite ^ /index.php last;
    }

    location ~* \.(?:css|js|png|jpe?g|gif|webp|avif|svg|ico|woff2?|ttf)$ {
        expires 30d;
        access_log off;
        add_header Cache-Control "public";
        add_header X-Content-Type-Options nosniff always;
        try_files $uri =404;
    }

    location / {
        rewrite ^ /index.php last;
    }
}
```

Two of these blocks are easy to miss:
- `/avatar/` shows player heads. Without it the heads are broken pictures.
- `case-evidence.php` takes uploads of big files, up to 500 MB. That is why it has bigger limits.

## Step 4: Point your domain to the server

Open the place where you manage your domain (the DNS settings). Add one new record:

- Type: A
- Name: `litebans` (or the name you picked)
- Value: the IP address of your server

It can take from a few minutes to a day to work.

## Step 5: Get the padlock (HTTPS)

Let's Encrypt gives you a free certificate. Nginx must be off for a moment while you get it.

```bash
sudo apt install certbot
sudo systemctl stop nginx
sudo certbot certonly --standalone -d litebans.example.com \
  --pre-hook "systemctl stop nginx" --post-hook "systemctl start nginx"
sudo systemctl start nginx
```

If you use Cloudflare, you can skip this. Turn on the orange cloud and use its SSL instead.

## Step 6: Turn the site on

```bash
sudo ln -s /etc/nginx/sites-available/litebans.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t` only checks the file. You should see "syntax is ok". If you see an error, it tells you the line.

## Step 7: Fill in the settings

The settings are in a file called `.env`. There are two ways to make it.

Easy way: open `https://litebans.example.com/install.php` and answer the questions. Copy the text you get into a
new file named `.env` in the site folder.

By hand:

```bash
cd /var/www/litebans
sudo cp .env_example_clean .env
sudo nano .env
```

The lines that matter:

- `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`: the LiteBans database.
- `SITE_URL=https://litebans.example.com`: the address of your site.
- `ADMIN_PASSWORD`: your admin password, turned into a code. Open `https://litebans.example.com/hash.php`, type a
  password, and paste the long text that starts with `$2y$`.
- `TEMPLATE=default`: how the site looks. Choose `default`, `bulma` or `frost`.
- `AVATAR_CACHE=false`: set it to `true` if you want the site to keep its own copy of player heads.
- `TRUSTED_PROXIES=`: leave it empty, unless you use Cloudflare (see the end of this page).

Open the site. You should see your bans on the front page.

## Step 8: Delete two files

Do this now. Anyone could use these files to change your settings.

```bash
sudo rm /var/www/litebans/install.php /var/www/litebans/hash.php
```

## Step 9: Check that private files are hidden

Run these four lines. Each must show `404`. If one shows `200`, go back to Step 3.

```bash
curl -sI https://litebans.example.com/data/users.dat             | head -1
curl -sI https://litebans.example.com/demos/data/staff_notes.php | head -1
curl -sI https://litebans.example.com/config/app.php             | head -1
curl -sI https://litebans.example.com/.env                       | head -1
```

## If you use Cloudflare

Behind Cloudflare, nginx sees Cloudflare's address for every visitor. Tell it the truth in two places:

1. In nginx, add a `set_real_ip_from ...;` line for each Cloudflare address (the list is at
   https://www.cloudflare.com/ips/). Add `real_ip_header CF-Connecting-IP;` once inside the `http { }` block.
2. In `.env`, write the same addresses after `TRUSTED_PROXIES=`, separated by commas.

## If something does not work

- Blank page or error 500: run `sudo tail -n 30 /var/log/nginx/litebans.error.log` and read the last lines.
- No colors or pictures: press Ctrl and F5 in the browser.
- Broken player heads: the `/avatar/` block from Step 3 is missing.
- Uploads fail: the `case-evidence.php` block from Step 3 is missing.
- Settings do not save: run the `chown` line from Step 2 again.
