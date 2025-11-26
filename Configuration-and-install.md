$${\color{red}1.}$$  Download and upload the [latest version](https://github.com/Yamiru/LitebansU/releases) of the script .

$${\color{red}2.}$$ Use the https://yoursite/install.php wizard or manually create a .env file in the root directory of the banlist.

$${\color{red}3.}$$ .env file example:
```
# Database Configuration
DB_HOST=localhost
DB_PORT=3306
DB_NAME=proserver
DB_USER=proserver
DB_PASS=heslo_sem
DB_DRIVER=mysql
TABLE_PREFIX=litebans_

# Site Configuration
SITE_NAME=LiteBansU
FOOTER_SITE_NAME=proserver.sk
ITEMS_PER_PAGE=100
TIMEZONE=Europe/Bratislava
DATE_FORMAT=Y-m-d H:i:s
BASE_URL=https://mc.proserver.sk

# Avatar Configuration
AVATAR_PROVIDER=crafatar
AVATAR_URL=https://crafatar.com/avatars/{{uuid}}?size=64&overlay=true
AVATAR_URL_OFFLINE=https://cravatar.eu/avatar/{{name}}/64

# Default Settings
DEFAULT_THEME=dark
DEFAULT_LANGUAGE=en
SHOW_PLAYER_UUID=false

# Debug Mode
DEBUG=false
LOG_ERRORS=false
ERROR_LOG_PATH=logs/error.log

# Security
SESSION_LIFETIME=3600
RATE_LIMIT_REQUESTS=60
RATE_LIMIT_WINDOW=3600

# Admin Configuration
ADMIN_ENABLED=true
ADMIN_PASSWORD=

# Allow password login
ALLOW_PASSWORD_LOGIN=false

# Google OAuth Configuration
GOOGLE_AUTH_ENABLED=false
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Discord OAuth Configuration
DISCORD_AUTH_ENABLED=false
DISCORD_CLIENT_ID=
DISCORD_CLIENT_SECRET=

# Contact Configuration
PROTEST_DISCORD=
PROTEST_EMAIL=
PROTEST_FORUM=

# Display Options
SHOW_SILENT_PUNISHMENTS=true
SHOW_SERVER_ORIGIN=true
SHOW_SERVER_SCOPE=true
SHOW_CONTACT_DISCORD=true
SHOW_CONTACT_EMAIL=true
SHOW_CONTACT_FORUM=true

# SEO Configuration
SITE_URL=https://mc.proserver.sk
SITE_CHARSET=UTF-8
SITE_VIEWPORT=width=device-width, initial-scale=1.0
SITE_ROBOTS=index, follow
SITE_DESCRIPTION=View and search player punishments on our Minecraft server
SITE_TITLE_TEMPLATE={{page}} | {{site}}
SITE_THEME_COLOR=#ef4444
SITE_OG_IMAGE=/og-image.png
SITE_TWITTER_SITE=@proserver
SITE_KEYWORDS=minecraft,litebans,punishments,bans,mutes,server,proserver.sk

# SEO Advanced
SEO_ENABLE_SCHEMA=true
SEO_ORGANIZATION_NAME=ProServer.sk
SEO_ORGANIZATION_LOGO=/logo.png
SEO_SOCIAL_FACEBOOK=
SEO_SOCIAL_TWITTER=
SEO_SOCIAL_YOUTUBE=
SEO_ENABLE_BREADCRUMBS=true
SEO_ENABLE_SITEMAP=true
SEO_CONTACT_TYPE=CustomerService
SEO_CONTACT_PHONE=
SEO_CONTACT_EMAIL=
SEO_PRICE_CURRENCY=EUR
SEO_LOCALE=sk_SK
SEO_AI_TRAINING=true

# GEO LOCATION – Slovensko, Košice
SEO_GEO_REGION=SK
SEO_GEO_PLACENAME=Kosice
SEO_GEO_POSITION=48.716385;21.261074

SEO_FACEBOOK_APP_ID=
SEO_TWITTER_CREATOR=

# Menu Display
SHOW_MENU_PROTEST=true
SHOW_MENU_STATS=true
SHOW_MENU_ADMIN=true

# Performance & Cache
CACHE_ENABLED=true
CACHE_LIFETIME=3600

# Demo Mode
DEMO_MODE=false
```

$${\color{red}4.}$$ Log in to the admin panel using Google Auth or Discord Auth.  
   The first user who logs in is automatically granted **admin** permissions.  
   All additional users can be added in the **Users** section — just enter their name and email.  
   The system will auto-sync permissions based on the **email address**, meaning Google/Discord login will automatically match the assigned role.  
   Recommended: disable normal password login and enable Google Auth and/or Discord Auth.

$${\color{red}5.}$$ Google Auth setup guide:

#### Google OAuth Setup


To get Google OAuth credentials:
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URI: `https://yoursite.com/admin/callback/google`

```.env
# Google OAuth Configuration
GOOGLE_AUTH_ENABLED=true
GOOGLE_CLIENT_ID=your_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_client_secret
```

$${\color{red}6.}$$ Discord Auth setup guide:

#### Discord OAuth Setup (Beta)


To get Discord credentials:
1. Go to [Discord DEV portal](https://discord.com/developers/applications)
2. Create a new APP
3. Add name and create
4. click to OAuth2 and mark identify and email
5. Add redirect URI: `https://yoursite.com/admin/oauth-callback?provider=discord`

```.env
# Discord OAuth Configuration
DISCORD_AUTH_ENABLED=true
DISCORD_CLIENT_ID=your_discord_client_id
DISCORD_CLIENT_SECRET=your_discord_client_secret
```

$${\color{red}7.}$$ Fill in all required information and the web interface will be fully functional.

$${\color{red}8.}$$ Optional: Ban Management module. https://example.com/install-demos.php
- edit templates/admin/dashboard.php
- Add this after this tag `</li>`: `<li class="nav-item" role="presentation"> <a class="nav-link" href="demos/"> <i class="fas fa-video"></i> Demo Management </a> </li>`

$${\color{red}9.}$$ Enjoy the system — and if you like it, support us with a positive rating. 

$${\color{lightgreen}Thank \space you!}$$

$${\color{red}❌}$$
$${\color{red}AUTH❓ERROR}$$

_If your Discord or Google login is not working, the issue is usually caused by missing or incorrect values in your `.env` file._
_Make sure these two settings are properly configured:_

`BASE_URL`

`SITE_URL`

Additionally, for Google Auth, check that the redirect URL does not end with a trailing slash `/`.
