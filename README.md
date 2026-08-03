# Server Setup Guide

Step-by-step provisioning guide for a new Laravel Ubuntu server (e.g. AWS EC2).

Replace `{{username}}`, `{{site_path}}`, and `{{release}}` with actual values throughout
(e.g. `username = dev`, `site_path = example.com.au`).

> **Single-user model:** This server runs **everything as the deploy user** (`{{username}}`) —
> the web server (PHP-FPM + nginx), queue workers (Horizon), and cron all run as the same user
> and own all files. We deliberately **do not use the `www-data` user** for the app. This avoids
> the classic split-ownership problem where files created by one user (e.g. a cron job) can't be
> written by another (e.g. the web server), which causes intermittent
> "failed to open stream: Permission denied" errors on log files. One user = one owner = no collisions.

> **Two phases:** The guide is split into **Part 1 (as root)** — system packages and service
> configuration — and **Part 2 (as `{{username}}`)** — everything that lives in the deploy user's
> home directory. In Part 2 we `su -` to the deploy user and create files **directly as that user**,
> so they're born with the right ownership. That's why there are almost no `chown` commands: the
> only two that remain (`.ssh` and `/var/lib/nginx`) are for files that *must* be created by root.

---

# Part 1 — System Provisioning (as root)

## 1. System Preparation

```bash
sudo su - root
apt update && apt upgrade
```

## 2. PHP Repository

Add the Ondrej PPA to get PHP 8.4 packages on Ubuntu.

```bash
add-apt-repository ppa:ondrej/php
apt update
```

## 3. Nginx

```bash
apt install nginx
systemctl enable nginx
```

## 4. PHP 8.4 + Extensions

```bash
apt install php8.4-fpm php8.4-cli php8.4-common php8.4-mysql \
  php8.4-pgsql php8.4-sqlite3 php8.4-redis php8.4-memcached \
  php8.4-mbstring php8.4-xml php8.4-curl php8.4-zip php8.4-gd \
  php8.4-bcmath php8.4-intl php8.4-readline php8.4-tokenizer \
  php8.4-soap php8.4-imap php8.4-imagick
systemctl enable php8.4-fpm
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
apt install -y libatomic1   # required by the pnpm standalone binary
```

(pnpm itself is installed later, per-user, in Part 2 — see §19.)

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

Copy root's authorized keys so the deploy user can SSH in. This is one of the only two steps
that needs a `chown`: the source file belongs to **root**, so it must be created by root and then
handed to the deploy user.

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
echo "{{username}} ALL=(ALL) NOPASSWD: /usr/sbin/service php8.4-fpm *" >> /etc/sudoers.d/{{username}}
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
nano /etc/php/8.4/fpm/pool.d/www.conf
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

This is the **second** of the two legitimate `chown`s. `/var/lib/nginx/` (where nginx buffers
large upstream/FastCGI responses to temp files) is created owned by `www-data` at install time by
the nginx package — we can't create it as the deploy user. If the worker user changes to
`{{username}}` but this directory stays `www-data`-owned, large responses fail to buffer with
`open() ".../fastcgi/..." failed (13: Permission denied)` and the browser sees
`ERR_INCOMPLETE_CHUNKED_ENCODING` — small pages work, heavy pages break. Re-own it:

```bash
chown -R {{username}}:{{username}} /var/lib/nginx
```

### Restart both

```bash
systemctl restart php8.4-fpm
systemctl restart nginx
```

Now web requests, CLI, cron, and queue workers all run as `{{username}}` and create files
owned by `{{username}}`. No `www-data` anywhere.

---

## 14. Nginx Site Configuration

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
        fastcgi_pass unix:/var/run/php/php8.4-fpm.sock;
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

## 15. SSL via Certbot

```bash
apt install certbot python3-certbot-nginx
certbot --nginx -d {{site_path}}
# Email: you@your-email.com | Y to ToS | N to data sharing
```

## 16. Docker

Used for ancillary services (MySQL, Redis, Mailpit, etc.).

```bash
apt install docker.io docker-compose-v2
systemctl enable docker
# Set up required Docker containers from here (MySQL, Redis, Mailpit, etc.)
```

---

## 17. Supervisor Programs

### Horizon

```bash
nano /etc/supervisor/conf.d/horizon.conf
```

```ini
[program:horizon]
directory=/home/{{username}}/{{site_path}}/current/
command=php8.4 artisan horizon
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

> The `stdout_logfile` directory (`/home/{{username}}/logs`) is created as the deploy user in
> Part 2 (§20). Load the programs there, after the log directory exists.

## 18. Root Crontab

```bash
crontab -e   # Choose nano (option 1) if prompted
```

```cron
# Update Composer — daily at 06:00 AEST (20:00 UTC)
0 20 * * * /usr/local/bin/composer self-update >> /dev/null 2>&1

# Remove unused packages — weekly on Sunday at 3am
0 3 * * 0 apt-get autoremove -y && apt-get autoclean -y >> /dev/null 2>&1
```

The deploy user's own crontab (the Laravel scheduler) is set up in Part 2 (§24).

---

# Part 2 — App Home Setup (as `{{username}}`)

Everything below lives in the deploy user's home directory. Switch to the deploy user now — you're
still root from Part 1, so no password is needed:

```bash
su - {{username}}
```

From here on, files are **created directly by `{{username}}`** and are therefore owned by
`{{username}}` automatically. **No `chown` is required in this part.** Stay in this shell for all of
Part 2.

## 19. pnpm (per-user)

Install pnpm with the standalone installer. It drops into the deploy user's home
(`~/.local/share/pnpm`) and wires up `PNPM_HOME`/`PATH` in the shell rc file.

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
source ~/.bashrc
pnpm --version
```

> **Envoyer / non-interactive shells:** the installer adds `PNPM_HOME` to `~/.bashrc`, which is only
> sourced by interactive shells. If Envoyer's deploy hooks can't find `pnpm`, either call it by full
> path (`$HOME/.local/share/pnpm/pnpm`) in the hook, or add the same `export PNPM_HOME=...` /
> `export PATH="$PNPM_HOME:$PATH"` lines to `~/.profile` so login shells pick it up too.

## 20. Log Directory

```bash
mkdir -p /home/{{username}}/logs
```

Now that the directory exists, load the Horizon program defined in §17:

```bash
supervisorctl reread
supervisorctl update
supervisorctl status
# Will show BACKOFF (failed) — expected because the project code isn't deployed yet
```

## 21. Site Directory

```bash
mkdir -p /home/{{username}}/{{site_path}}
```

## 22. Composer Auth (Private Packages)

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

## 23. Environment File

```bash
nano /home/{{username}}/{{site_path}}/.env
# Enter the application's environment variables here
```

## 24. Deploy User Crontab

You're already the deploy user, so `crontab -e` edits *this* user's crontab:

```bash
crontab -e   # Choose nano (option 1) if prompted
```

```cron
# Laravel Scheduler — every minute
* * * * * php8.4 /home/{{username}}/{{site_path}}/current/artisan schedule:run >> /dev/null 2>&1
```

---

# Part 3 — First Deploy

## 25. First Deploy (via Envoyer)

> The server is now ready. Connect it to Envoyer (using the `{{username}}` SSH credentials) and
> trigger a deploy. The deploy **will fail** — that's expected. The goal is to get the project files
> onto the server.
>
> Envoyer creates a `releases/` directory under `{{site_path}}` containing a timestamped folder
> (e.g. `20260101000000`) with the project code. Use that timestamp as `{{release}}` below.

Run the post-deploy steps as the deploy user (`su - {{username}}` if you've reconnected as root):

### Post-Deploy Steps

```bash
cd /home/{{username}}/{{site_path}}/releases/{{release}}
php artisan key:generate
```

### Fix Permissions

Because Envoyer deploys over SSH **as `{{username}}`**, every release file is already owned by the
deploy user — **no `chown` needed**. Only the writable-directory permission bits need setting:

```bash
chmod 755 /home/{{username}}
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
