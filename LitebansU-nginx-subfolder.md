# LitebansU in a folder of another nginx site

Use this page if you already have a website, like `example.com`, and want LitebansU to live inside it at
`example.com/litebansU`. You do not need a second domain.

Other pages:
- Own domain: [Install LitebansU with nginx](Installation-LitebansU-NGINX-server.md)
- Apache: [Apache](LitebansU-apache.md)
- Changing how the site looks: [Templates](LitebansU-templates.md)

The folder name `litebansU` is just an example. You can pick another one, but then change it everywhere below.

## Step 1: Put the files in the folder

Copy the project into a folder named `litebansU` inside your website's main folder. If your site is in
`/var/www/example.com/public`, the project goes to `/var/www/example.com/public/litebansU`.

Do not use `alias` in nginx. It makes PHP very hard to set up.

Now do Step 1 (install PHP) and Step 2 (copy files and permissions) from the
[main install page](Installation-LitebansU-NGINX-server.md). Use your folder there.

## Step 2: Set the address in `.env`

In the `.env` file of LitebansU, write the address with the folder at the end:

```
SITE_URL=https://example.com/litebansU
```

That is the only change. The site finds out by itself that it lives in a folder.

## Step 3: Add the nginx blocks

Below is a full file for the main site. The blocks with a comment that starts with "LitebansU" are the new ones.
If your site already has a `server` block, copy only those blocks into it.

Keep the order. nginx uses the first block that fits. The LitebansU blocks must stay above the general
`location ~ \.php$` block at the bottom.

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com www.example.com;
    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name www.example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name example.com;

    root /var/www/example.com/public;
    index index.php;
    charset utf-8;
    server_tokens off;

    access_log /var/www/example.com/logs/access.log;
    error_log  /var/www/example.com/logs/error.log;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    client_max_body_size 32m;

    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header Referrer-Policy "same-origin" always;

    location ~ /\.(?!well-known) {
        return 404;
    }

    # LitebansU: hide private files
    location ~ ^/litebansU/(config|core|controllers|templates|lang|data|logs|nginx)(/|$) { return 404; }
    location ^~ /litebansU/demos/data/                                                   { return 404; }
    location ~* ^/litebansU/.*\.(env|ini|log|sql|bak|dat|key|lock|md)$                   { return 404; }
    location ~ ^/litebansU/(hash|install)\.php$                                          { return 404; }

    # LitebansU: pages the site writes itself
    location ~ ^/litebansU/(robots\.txt|llms\.txt|sitemap\.xml|agent\.json)$ {
        rewrite ^ /litebansU/index.php last;
    }

    # LitebansU: the only PHP files that may run
    location ~ ^/litebansU/(index|assets/bundle)\.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_read_timeout 300;
    }

    location = /litebansU/demos/case-evidence.php {
        client_max_body_size 512m;
        client_body_timeout 600s;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PHP_VALUE "upload_max_filesize=512M
post_max_size=512M
max_execution_time=600
memory_limit=512M";
        fastcgi_read_timeout 600s;
        fastcgi_max_temp_file_size 0;
    }

    location ~ ^/litebansU/.+\.php$ { return 404; }

    # LitebansU: player heads
    location ^~ /litebansU/avatar/ {
        rewrite ^ /litebansU/index.php last;
    }

    # LitebansU: pictures, styles and scripts
    location ~* ^/litebansU/.+\.(?:css|js|png|jpe?g|gif|webp|avif|svg|ico|woff2?|ttf)$ {
        expires 30d;
        access_log off;
        add_header Cache-Control "public";
        add_header X-Content-Type-Options "nosniff" always;
        try_files $uri =404;
    }

    # LitebansU: everything else
    location /litebansU/ {
        try_files $uri $uri/ /litebansU/index.php?$query_string;
    }

    # The main website
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP for the main website
    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_read_timeout 300;
    }
}
```

Check the file and load it:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## Step 4: Help search engines

Search engines only read the `robots.txt` at the top of a domain. Add this line to the `robots.txt` of
`example.com`, so they find the sitemap of the folder:

```
Sitemap: https://example.com/litebansU/sitemap.xml
```

## Step 5: Finish the setup

Fill in `.env` and delete `install.php` and `hash.php`. The main install page explains how, in its Steps 7 and 8.
Use `https://example.com/litebansU/` in front of the file names.

## Step 6: Check that private files are hidden

Each of the first four lines must show `404`.

```bash
curl -sI https://example.com/litebansU/data/users.dat             | head -1
curl -sI https://example.com/litebansU/demos/data/staff_notes.php | head -1
curl -sI https://example.com/litebansU/config/app.php             | head -1
curl -sI https://example.com/litebansU/.env                       | head -1
```

## If something does not work

- The front page works, but other pages say "not found": a LitebansU block is below the general PHP block, or the
  `location /litebansU/` block is missing.
- Player heads are broken: the `/litebansU/avatar/` block is missing.
- No styles: the folder name in the blocks is not the same as the real folder name.
