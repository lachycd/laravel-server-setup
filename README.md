# Server Setup Guide

Step-by-step provisioning guide for a new TC Portal Ubuntu server (e.g. AWS EC2).

Replace `{{username}}`, `{{site_path}}`, and `{{release}}` with actual values throughout
(e.g. `username = dev`, `site_path = portal.dev.trilogycare.com.au`).

> **Single-user model:** This server runs **everything as the deploy user** (`{{username}}`) —
> the web server (PHP-FPM + nginx), queue workers (Horizon), and cron all run as the same user
> and own all files. We deliberately **do not use the `www-data` user** for the app. This avoids
> the classic split-ownership problem where files created by one user (e.g. a cron job) can't be
> written by another (e.g. the web server), which causes intermittent
> "failed to open stream: Permission denied" errors on log files. One user = one owner = no collisions.

---

## 1. System Preparation

```bash
sudo su - root
apt update && apt upgrade
```

## 2. PHP Repository

Add the Ondrej PPA to get PHP 8.3 packages on Ubuntu.

```bash
add-apt-repository ppa:ondrej/php
apt update
```

## 3. Nginx

```bash
apt install nginx
systemctl enable nginx
```

## 4. PHP 8.3 + Extensions

```bash
apt install php8.3-fpm php8.3-cli php8.3-common php8.3-mysql \
  php8.3-pgsql php8.3-sqlite3 php8.3-redis php8.3-memcached \
  php8.3-mbstring php8.3-xml php8.3-curl php8.3-zip php8.3-gd \
  php8.3-bcmath php8.3-intl php8.3-readline php8.3-tokenizer \
  php8.3-soap php8.3-imap php8.3-imagick
systemctl enable php8.3-fpm
```

## 5. Composer

```bash
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

## 6. Node.js 22

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
apt install nodejs
```

## 7. MySQL Client

```bash
apt install mysql-client
```

## 8. Memcached

```bash
apt install memcached
systemctl enable memcached
```

## 9. Supervisor

Used to manage long-running processes (Horizon).

```bash
apt install supervisor
systemctl enable supervisor
```

## 10. Firewall (UFW)

```bash
apt install ufw
ufw allow 22                  # SSH
ufw allow 80                  # HTTP
ufw allow 443                 # HTTPS
ufw allow 8025                # Optional — Mailpit web UI
ufw --force enable
```

## 11. Unattended Upgrades

Keeps the server patched automatically.

```bash
apt install unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades   # Choose <Yes>
```

---

## 12. Deploy User

Create a dedicated non-root user that **everything** will run as.

```bash
adduser --disabled-password --gecos "" {{username}}
usermod -aG sudo {{username}}
```

> Note: we do **NOT** add the user to the `www-data` group. Nothing in this setup uses `www-data`.

### SSH Keys

Copy root's authorized keys so the deploy user can SSH in.

```bash
mkdir -p /home/{{username}}/.ssh
cp ~/.ssh/authorized_keys /home/{{username}}/.ssh/authorized_keys
chown -R {{username}}:{{username}} /home/{{username}}/.ssh
chmod 700 /home/{{username}}/.ssh
chmod 600 /home/{{username}}/.ssh/authorized_keys
```

### Passwordless Sudo

Grant the deploy user passwordless sudo for the services it needs to restart.

```bash
echo "{{username}} ALL=(ALL) NOPASSWD: /usr/sbin/service php8.3-fpm *" >> /etc/sudoers.d/{{username}}
echo "{{username}} ALL=(ALL) NOPASSWD: /usr/sbin/service nginx *" >> /etc/sudoers.d/{{username}}
echo "{{username}} ALL=(ALL) NOPASSWD: /usr/bin/supervisorctl *" >> /etc/sudoers.d/{{username}}
chmod 440 /etc/sudoers.d/{{username}}
```

---

## 13. Run Web Server as the Deploy User

This is the key step that keeps everything single-user. Point **both** PHP-FPM and nginx
at `{{username}}` instead of the default `www-data`.

### PHP-FPM pool

```bash
nano /etc/php/8.3/fpm/pool.d/www.conf
```

Set these lines:

```ini
user = {{username}}
group = {{username}}
listen.owner = {{username}}
listen.group = {{username}}
```

### Nginx

```bash
nano /etc/nginx/nginx.conf
```

Set the top line:

```nginx
user {{username}};
```

(The nginx master process stays as root — required to bind ports 80/443 — but its worker
processes will now run as `{{username}}`.)

### Re-own nginx's working directories (IMPORTANT)

`/var/lib/nginx/` (where nginx buffers large upstream/FastCGI responses to temp files) is
created owned by `www-data` at install time. If the worker user changes to `{{username}}` but
this directory stays `www-data`-owned, large responses fail to buffer with
`open() ".../fastcgi/..." failed (13: Permission denied)` and the browser sees
`ERR_INCOMPLETE_CHUNKED_ENCODING` — small pages work, heavy pages break. Re-own it:

```bash
chown -R {{username}}:{{username}} /var/lib/nginx
```

### Restart both

```bash
systemctl restart php8.3-fpm
systemctl restart nginx
```

Now web requests, CLI, cron, and queue workers all run as `{{username}}` and create files
owned by `{{username}}`. No `www-data` anywhere.

---

## 14. Site Directory

```bash
mkdir -p /home/{{username}}/{{site_path}}
chown {{username}}:{{username}} /home/{{username}}/{{site_path}}
```

## 15. Nginx Site Configuration

```bash
nano /etc/nginx/sites-available/{{site_path}}
```

Paste the following:

```nginx
server {
    listen 80;
    server_name {{site_path}};
    root /home/{{username}}/{{site_path}}/current/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;
    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    # Deny access to dotfiles (except .well-known for certbot)
    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Enable the site:

```bash
ln -s /etc/nginx/sites-available/{{site_path}} /etc/nginx/sites-enabled/
rm /etc/nginx/sites-enabled/default
nginx -t && systemctl restart nginx
```

## 16. SSL via Certbot

```bash
apt install certbot python3-certbot-nginx
certbot --nginx -d {{site_path}}
# Email: it@trilogycare.com.au | Y to ToS | N to data sharing
```

## 17. Docker

Used for ancillary services (MySQL, Redis, Mailpit, etc.).

```bash
apt install docker.io docker-compose-v2
systemctl enable docker
# Set up required Docker containers from here (MySQL, Redis, Mailpit, etc.)
```

---

## 18. Supervisor Programs

### Log Directory

```bash
mkdir -p /home/{{username}}/logs
chown {{username}}:{{username}} /home/{{username}}/logs
```

### Horizon

```bash
nano /etc/supervisor/conf.d/horizon.conf
```

```ini
[program:horizon]
directory=/home/{{username}}/{{site_path}}/current/
command=php8.3 artisan horizon
process_name=%(program_name)s_%(process_num)02d
autostart=true
autorestart=true
user={{username}}
numprocs=1
startsecs=1
redirect_stderr=true
stdout_logfile=/home/{{username}}/logs/horizon.log
stdout_logfile_maxbytes=5MB
stdout_logfile_backups=3
stopwaitsecs=5
stopsignal=SIGTERM
stopasgroup=true
killasgroup=true
```

### Load the Programs

```bash
supervisorctl reread
supervisorctl update
supervisorctl status
# Will show BACKOFF (failed) — expected because the project code isn't deployed yet
```

---

## 19. Cron Jobs

### Root Crontab

```bash
crontab -e   # Choose nano (option 1) if prompted
```

```cron
# Update Composer — daily at 06:00 AEST (20:00 UTC)
0 20 * * * /usr/local/bin/composer self-update >> /dev/null 2>&1

# Remove unused packages — weekly on Sunday at 3am
0 3 * * 0 apt-get autoremove -y && apt-get autoclean -y >> /dev/null 2>&1
```

### Deploy User Crontab

```bash
crontab -u {{username}} -e
```

```cron
# Laravel Scheduler — every minute
* * * * * php8.3 /home/{{username}}/{{site_path}}/current/artisan schedule:run >> /dev/null 2>&1
```

---

## 20. Composer Auth (Private Packages)

Required for Nova, Inertia UI, and Scramble.

```bash
mkdir -p /home/{{username}}/.config/composer
nano /home/{{username}}/.config/composer/auth.json
```

```json
{
    "http-basic": {
        "nova.laravel.com": {
            "username": "it@trilogycare.com.au",
            "password": "pNoHW5Ar2lkd...."
        },
        "satis.inertiaui.com": {
            "username": "it@trilogycare.com.au",
            "password": "A6nz2sXQUDQx...."
        },
        "satis.dedoc.co": {
            "username": "it@trilogycare.com.au",
            "password": "5C3F41B0-8E7...."
        }
    }
}
```

```bash
chown -R {{username}}:{{username}} /home/{{username}}/.config
```

## 21. Environment File

```bash
nano /home/{{username}}/{{site_path}}/.env
# Enter the application's environment variables here

chown {{username}}:{{username}} /home/{{username}}/{{site_path}}/.env
```

---

## 22. First Deploy (via Envoyer)

> The server is now ready. Connect it to Envoyer and trigger a deploy.
> The deploy **will fail** — that's expected. The goal is to get the project files onto the server.
>
> Envoyer creates a `releases/` directory under `{{site_path}}` containing a timestamped folder
> (e.g. `20260101000000`) with the project code. Use that timestamp as `{{release}}` below.

### Post-Deploy Steps

```bash
cd /home/{{username}}/{{site_path}}/releases/{{release}}
php artisan key:generate
```

### Fix Permissions

Everything is owned by the deploy user — no `www-data` involved.

```bash
chmod 755 /home/{{username}}
chown -R {{username}}:{{username}} /home/{{username}}/{{site_path}}
chmod -R 775 /home/{{username}}/{{site_path}}/releases/{{release}}/storage
chmod -R 775 /home/{{username}}/{{site_path}}/releases/{{release}}/bootstrap/cache
```

### Restart Workers

```bash
supervisorctl restart all
```

---

## Appendix A: Verify the single-user setup

After deploying, confirm nothing is running as `www-data`:

```bash
# FPM + nginx workers should all show {{username}} (nginx master stays root — normal)
ps aux | grep php-fpm
ps aux | grep nginx
ps aux | grep horizon

# New log files should be owned by {{username}}
ls -al /home/{{username}}/{{site_path}}/current/storage/logs/

# nginx working dirs should be owned by {{username}} (not www-data)
ls -ld /var/lib/nginx /var/lib/nginx/fastcgi
```

Load a page / trigger an action that writes a log, then re-check the logs directory —
the new file should be `{{username}}:{{username}}` and there should be no permission errors.
Also load a **heavy page** (e.g. a dashboard or list view that returns a large response) to
confirm nginx can buffer it — if you get `ERR_INCOMPLETE_CHUNKED_ENCODING`, `/var/lib/nginx`
still needs `chown -R {{username}}:{{username}}`.

---

## Appendix B: Mailpit Web UI (Optional)

To expose Mailpit's web interface on a subdomain (e.g. `mail.dev.trilogycare.com.au`):

### DNS

Add an A record pointing to the same EC2 IP:

```
mail.dev.trilogycare.com.au   A   <ec2-ip>
```

### Nginx Reverse Proxy

```bash
nano /etc/nginx/sites-available/mailpit
```

```nginx
server {
    listen 80;
    server_name mail.{{site_path}};

    location / {
        proxy_pass http://localhost:8025;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

```bash
ln -s /etc/nginx/sites-available/mailpit /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

### SSL

```bash
certbot --nginx -d mail.{{site_path}}
```
