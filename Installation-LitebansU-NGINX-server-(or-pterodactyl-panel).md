# 🛠️ Installation Guide: LiteBans Web Panel (NGINX or Pterodactyl Panel)

This guide walks you through setting up the LiteBans web panel on an NGINX server (or Pterodactyl panel) with PHP and SSL support.
Works as well the rewrite (menu items and all links SEO-ready).

## 1. Create NGINX Configuration

Create a configuration file for LiteBans at `/etc/nginx/sites-available/litebans.conf`.

Replace the following placeholders with your actual values:
- `server_name`: e.g., `litebans.avalonia.sk`
- `root`: e.g., `/var/www/litebans`
- `fastcgi_pass`: Ensure it matches your PHP version (e.g., `php8.4-fpm.sock` → change to `php8.3` if needed)

### NGINX Config: `/etc/nginx/sites-available/litebans.conf`

```nginx
server {
    listen 80;
    server_name litebans.avalonia.sk;
    return 301 https://litebans.avalonia.sk$request_uri;
}

server {
    listen 443 ssl http2;
    server_name litebans.avalonia.sk;

    root /var/www/litebans;
    index index.php;

    access_log /var/log/nginx/litebans.access.log;
    error_log  /var/log/nginx/litebans.error.log;

    ssl_certificate     /etc/letsencrypt/live/litebans.avalonia.sk/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/litebans.avalonia.sk/privkey.pem;

    client_max_body_size 100m;

    # Security Headers
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options "DENY" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
    add_header Strict-Transport-Security "max-age=15768000; preload" always;
    add_header Server "" always;

    # Allow robots.txt
    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    # Cache static files
    location ~* \.(ico|css|js|gif|jpe?g|png|woff2?|ttf|svg|eot|pdf|txt)$ {
        expires 30d;
        access_log off;
        add_header Cache-Control "public";
    }

    # Main routing to index.php
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP processing
    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param SCRIPT_NAME $fastcgi_script_name;
    }

    # Block hidden files (except .well-known)
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

## 2. Update DNS Records
Point your litebans subdomain to your server’s IP address:

Record Type: A
Name: litebans
Value: XX.XX.XX.XX (your server IP)
Note: DNS propagation may take 30 minutes to 24 hours. 

## 3. Secure with SSL/TLS Certificate
Enable HTTPS using one of these methods:

Option A: Let's Encrypt (Certbot)
```sudo certbot --nginx -d litebans.avalonia.sk```
Option B: Cloudflare
If using Cloudflare:

Proxy the subdomain (orange cloud enabled)
Use Universal SSL under SSL/TLS settings

## 4. Enable the Site in NGINX
```console
sudo ln -s /etc/nginx/sites-available/litebans.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```
## 5. Install Required PHP Modules
If you're using PHP 8.3, replace php8.4 with php8.3 in all commands below. 
```phpext
sudo apt update
sudo apt install php8.4-mysql
sudo apt install php8.4-mbstring
sudo apt install php8.4-intl
sudo apt install php8.4-gd
sudo apt install php-imagick
sudo apt install php8.4-curl
```
## 6. Restart Services
```terminal
sudo systemctl restart php8.4-fpm
sudo systemctl restart nginx
```

## 7. Upload Files & Configure Environment
Upload the LiteBans web files to your web root (e.g., /var/www/litebans)
Edit the **.env** file with your database and site settings
Visit **https://litebans.avalonia.sk** in your browser
Confirm the site loads and connects to the database
✅ Done! Your LiteBans panel is now live and secure.
 