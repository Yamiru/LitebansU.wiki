This example shows a fully functional website with LiteBans running as a subdirectory, meaning the site is accessible at **yamiru.com/litebansU**.
Everything is configured purely on Nginx.

After uploading it to your own domain, you naturally need to replace all domain names and paths with your own domain and subfolder.
Once everything is set, restart Nginx for the changes to take effect.



```

# =========================================================
# yamiru.com – main site + LiteBansU (/litebansU)
# =========================================================

# ---------------------------------------------------------
# HTTP › HTTPS
# ---------------------------------------------------------
server {
    listen 80;
    listen [::]:80;
    server_name yamiru.com www.yamiru.com;
    return 301 https://yamiru.com$request_uri;
}

# ---------------------------------------------------------
# HTTPS – canonical host
# ---------------------------------------------------------
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;

    server_name yamiru.com www.yamiru.com;

    # redirect www › non-www
    if ($host != "yamiru.com") {
        return 301 https://yamiru.com$request_uri;
    }

    # -----------------------------------------------------
    # Paths
    # -----------------------------------------------------
    root /var/www/yamiru.com/public;
    index index.php;

    access_log /var/www/yamiru.com/logs/access.log;
    error_log  /var/www/yamiru.com/logs/error.log;

    ssl_certificate     /etc/letsencrypt/live/yamiru.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yamiru.com/privkey.pem;

    # -----------------------------------------------------
    # Security headers
    # -----------------------------------------------------
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "same-origin" always;
    add_header X-Robots-Tag "none" always;
    add_header Content-Security-Policy "frame-ancestors 'self'" always;

    charset utf-8;

    # -----------------------------------------------------
    # Main website
    # -----------------------------------------------------
    location / {
        limit_req zone=perip burst=20 nodelay;
        try_files $uri $uri/ /index.php?$query_string;
    }

    # =====================================================
    # LiteBansU – /litebansU (subdirectory)
    # =====================================================
    location /litebansU {
        index index.php;
        charset utf-8;

        # block sensitive directories
        location ^~ /litebansU/config/       { deny all; }
        location ^~ /litebansU/core/         { deny all; }
        location ^~ /litebansU/controllers/ { deny all; }
        location ^~ /litebansU/templates/   { deny all; }
        location ^~ /litebansU/lang/         { deny all; }
        location ^~ /litebansU/data/         { deny all; }

        try_files $uri $uri/ /litebansU/index.php?$query_string;
    }

    # -----------------------------------------------------
    # PHP handler – GLOBAL (main + LiteBansU)
    # -----------------------------------------------------
    location ~ \.php$ {
        limit_req zone=perip burst=20 nodelay;

        include fastcgi_params;
        fastcgi_pass unix:/run/php/php-fpm.sock;
        fastcgi_index index.php;

        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;

        fastcgi_param PHP_VALUE "
            upload_max_filesize=100M
            post_max_size=100M
            max_execution_time=120
        ";
    }

    # -----------------------------------------------------
    # Block hidden files (.env, .git, .ht*)
    # -----------------------------------------------------
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```