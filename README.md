# Server Setup Guide

Step-by-step provisioning guide for a new Laravel Ubuntu server (e.g. AWS EC2).

- **Single-user model:** PHP-FPM, nginx, Horizon and cron all run as `$USERNAME`, never
  `www-data`. Otherwise a log file that cron creates can't be written by the web server, and you
  get "Permission denied" errors.
- **Two phases:** Part 1 runs as root and installs things. Part 2 runs as `$USERNAME`, so the
  files it creates belong to that user from the start. That's why the guide needs almost no `chown`.

## Variables

Set these after every `su -` (§1 and Part 2): it clears them. `export` is required because config
files are written with `envsubst`.

```bash
export USERNAME=...
export SITE_PATH=example.com.au
export MAIL_HOST=mail.example.com.au
```

| Variable | What it is | portal-dev | portal-staging |
|---|---|---|---|
| `USERNAME` | The deploy user | `dev` | `dev` |
| `SITE_PATH` | The site's hostname, also its folder name | `portal-dev.trilogycare.com.au` | `portal-staging.trilogycare.com.au` |
| `MAIL_HOST` | Mailpit UI hostname (Appendix B only) | `mail-dev.trilogycare.com.au` | `mail-staging.trilogycare.com.au` |

---

# Part 1 — System Provisioning (as root)

## 1. System Preparation

```bash
sudo su - root
```

Set the [variables](#variables) now, then:

```bash
apt update && apt upgrade
```

## 2. PHP Repository

PHP 8.4 comes from `packages.sury.org/php`. The old Ondřej PPA is deprecated, but it still hosts
`debsuryorg-repository-php`, which sets up the new repo. Add the PPA, install that, then remove the
PPA (same as DUC-3111 did on the existing servers).

```bash
add-apt-repository ppa:ondrej/php
```

```bash
apt install debsuryorg-repository-php
```

```bash
add-apt-repository --remove ppa:ondrej/php
```

```bash
apt update
```

```bash
apt upgrade
```

The upgrade picks up libraries Sury ships newer than Ubuntu's, such as `libpcre2-8-0`.

## 3. Nginx

```bash
apt install nginx
```

```bash
systemctl enable nginx
```

## 4. PHP 8.4 + Extensions

```bash
apt install php8.4-fpm php8.4-cli php8.4-common php8.4-mysql \
  php8.4-pgsql php8.4-sqlite3 php8.4-redis \
  php8.4-mbstring php8.4-xml php8.4-curl php8.4-zip php8.4-gd \
  php8.4-bcmath php8.4-intl php8.4-readline php8.4-tokenizer \
  php8.4-soap php8.4-imap php8.4-imagick
```

```bash
systemctl enable php8.4-fpm
```

```bash
apt-cache policy php8.4-fpm
```

The installed version should come from `https://packages.sury.org/php`, not the PPA.

## 5. Composer

```bash
curl -sS https://getcomposer.org/installer | php
```

```bash
mv composer.phar /usr/local/bin/composer
```

## 6. Node.js 24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
```

```bash
apt install nodejs
```

## 7. MySQL Client

```bash
apt install mysql-client
```

## 8. Supervisor

Used to manage long-running processes (Horizon).

```bash
apt install supervisor
```

```bash
systemctl enable supervisor
```

## 9. Firewall (UFW)

```bash
apt install ufw
```

```bash
ufw allow 22    # SSH
```

Skip these two if behind a Cloudflare Tunnel:

```bash
ufw allow 80    # HTTP
```

```bash
ufw allow 443   # HTTPS
```

```bash
ufw --force enable
```

If behind a Cloudflare Tunnel, the AWS security group needs inbound 22 only. Keep the default
allow-all outbound rule: the tunnel connects out on 7844 (TCP and UDP), and apt uses 80 and 443.

Inbound 22 should only allow whitelisted IPs, not `0.0.0.0/0`: Envoyer's IP addresses (listed in
Envoyer's docs), or deploys can't connect, plus your own.

## 10. Unattended Upgrades

Keeps the server patched automatically.

```bash
apt install unattended-upgrades
```

```bash
dpkg-reconfigure -plow unattended-upgrades   # Choose <Yes>
```

---

## 11. Deploy User

Create a dedicated non-root user that **everything** will run as.

```bash
adduser --disabled-password --gecos "" $USERNAME
```

```bash
usermod -aG sudo $USERNAME
```

> Note: we do **NOT** add the user to the `www-data` group. Nothing in this setup uses `www-data`.

### SSH Keys

Copy the `ubuntu` user's authorized keys so the deploy user can SSH in. Not root's: on EC2,
root's key starts with a forced "Please login as the user ubuntu" command, and copying it would
lock the deploy user out the same way. This is one of the only two steps that needs a `chown`:
root creates the copy, so it must be handed to the deploy user.

```bash
mkdir -p /home/$USERNAME/.ssh
```

```bash
cp /home/ubuntu/.ssh/authorized_keys /home/$USERNAME/.ssh/authorized_keys
```

```bash
chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh
```

```bash
chmod 700 /home/$USERNAME/.ssh
```

```bash
chmod 600 /home/$USERNAME/.ssh/authorized_keys
```

### Passwordless Sudo

Grant the deploy user passwordless sudo for the services it needs to restart.

```bash
echo "$USERNAME ALL=(ALL) NOPASSWD: /usr/sbin/service php8.4-fpm *" >> /etc/sudoers.d/$USERNAME
```

```bash
echo "$USERNAME ALL=(ALL) NOPASSWD: /usr/sbin/service nginx *" >> /etc/sudoers.d/$USERNAME
```

```bash
echo "$USERNAME ALL=(ALL) NOPASSWD: /usr/bin/supervisorctl *" >> /etc/sudoers.d/$USERNAME
```

```bash
chmod 440 /etc/sudoers.d/$USERNAME
```

```bash
visudo -cf /etc/sudoers.d/$USERNAME
```

`visudo` must print `parsed OK`. A broken file in `/etc/sudoers.d` stops `sudo` working for
everyone, including the `sudo su - root` you log in with.

---

## 12. Run Web Server as the Deploy User

This is the key step that keeps everything single-user. Point **both** PHP-FPM and nginx
at `$USERNAME` instead of the default `www-data`.

### PHP-FPM pool

```bash
nano /etc/php/8.4/fpm/pool.d/www.conf
```

Set these lines appropriately (swap `$USERNAME` for the value you set it to):

```ini
user = $USERNAME
group = $USERNAME
listen.owner = $USERNAME
listen.group = $USERNAME
pm.max_children = 10
```

`pm.max_children` is how many requests PHP handles at once. The default of 5 stalls while the
post-deploy E2E run (4 at once) is going. 10 keeps the worst case (10 × the 512M `memory_limit`)
inside a 16 GB box.

Check them:

```bash
grep -E '^(user|group|listen\.owner|listen\.group|pm\.max_children) =' /etc/php/8.4/fpm/pool.d/www.conf
```

### Nginx

```bash
nano /etc/nginx/nginx.conf
```

Set the top line appropriately (swap `$USERNAME` for the value you set it to):

```nginx
user $USERNAME;
```

Check it:

```bash
head -n 1 /etc/nginx/nginx.conf
```

(The nginx master process stays as root — required to bind ports 80/443 — but its worker
processes will now run as `$USERNAME`.)

### Re-own nginx's working directories (IMPORTANT)

This is the **second** of the two legitimate `chown`s. `/var/lib/nginx/` (where nginx buffers
large upstream/FastCGI responses to temp files) is created owned by `www-data` at install time by
the nginx package — we can't create it as the deploy user. If the worker user changes to
`$USERNAME` but this directory stays `www-data`-owned, large responses fail to buffer with
`open() ".../fastcgi/..." failed (13: Permission denied)` and the browser sees
`ERR_INCOMPLETE_CHUNKED_ENCODING` — small pages work, heavy pages break. Re-own it:

```bash
chown -R $USERNAME:$USERNAME /var/lib/nginx
```

### Restart both

```bash
systemctl restart php8.4-fpm
```

```bash
systemctl restart nginx
```

Now web requests, CLI, cron, and queue workers all run as `$USERNAME` and create files
owned by `$USERNAME`. No `www-data` anywhere.

---

## 13. Nginx Site Configuration

```bash
envsubst '$USERNAME $SITE_PATH' > /etc/nginx/sites-available/$SITE_PATH <<'EOF'
server {
    listen 80;
    server_name $SITE_PATH;
    root /home/$USERNAME/$SITE_PATH/current/public;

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
EOF
```

### If behind a Cloudflare Tunnel

Every request arrives from `cloudflared` on 127.0.0.1, so without this the app sees every
visitor as 127.0.0.1 and per-IP rate limits (login, password reset, OTP) hit everyone at once.
Restore the real IP from Cloudflare's header (safe, because only `cloudflared` can reach nginx):

```bash
sed -i "s|^    server_name |    set_real_ip_from 127.0.0.1;\n    real_ip_header CF-Connecting-IP;\n\n    server_name |" /etc/nginx/sites-available/$SITE_PATH
```

`cloudflared` connects to `https://localhost:443`, and doesn't check the origin certificate
(`noTLSVerify`). Make a self-signed certificate, and swap `listen 80;` for a localhost-only
HTTPS listener:

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 3650 \
  -subj "/CN=$SITE_PATH" \
  -keyout /etc/ssl/private/$SITE_PATH.key \
  -out /etc/ssl/certs/$SITE_PATH.crt
```

```bash
sed -i "s|^    listen 80;|    listen 127.0.0.1:443 ssl default_server;\n    ssl_certificate     /etc/ssl/certs/$SITE_PATH.crt;\n    ssl_certificate_key /etc/ssl/private/$SITE_PATH.key;|" /etc/nginx/sites-available/$SITE_PATH
```

### Upload and PHP limits

By default nginx caps request bodies at 1M, and PHP caps each file at 2M (8M per request), but the
app takes uploads up to 50M.
These match production:

```bash
cat > /etc/nginx/conf.d/uploads.conf <<'EOF'
client_max_body_size 64M;
EOF
```

```bash
cat > /etc/php/8.4/fpm/conf.d/99-app.ini <<'EOF'
memory_limit = 512M
post_max_size = 64M
upload_max_filesize = 64M
EOF
```

```bash
systemctl restart php8.4-fpm
```

### Enable the site

```bash
ln -s /etc/nginx/sites-available/$SITE_PATH /etc/nginx/sites-enabled/
```

```bash
rm /etc/nginx/sites-enabled/default
```

```bash
nginx -t && systemctl restart nginx
```

## 14. SSL via Certbot

> **Behind a Cloudflare Tunnel? Skip this block** and go to
> [If behind a Cloudflare Tunnel](#if-behind-a-cloudflare-tunnel-1) below. Certbot fails there:
> its challenge can't get past Cloudflare Access.

```bash
apt install certbot python3-certbot-nginx
```

```bash
certbot --nginx -d $SITE_PATH   # Email: you@your-email.com | Y to ToS | N to data sharing
```

### If behind a Cloudflare Tunnel

Skip certbot: its HTTP-01 challenge can't get past Cloudflare Access, and §13 already made the
certificate the tunnel uses. Install `cloudflared` instead, from Cloudflare's apt repo:

```bash
mkdir -p --mode=0755 /usr/share/keyrings
```

```bash
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
```

```bash
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | tee /etc/apt/sources.list.d/cloudflared.list
```

```bash
apt update && apt install cloudflared
```

In the tunnel's Routes (Networking → Tunnels → the tunnel → Routes), the site's route must have:

- Service: `https://localhost:443`
- TLS → No TLS Verify: on (the certificate is self-signed, so without it you get a 502)
- HTTP Host Header: `$SITE_PATH`

Put the tunnel token (Zero Trust → Networks → Tunnels → the tunnel → Configure) in a file, so it
doesn't show in `ps`:

```bash
mkdir -p /etc/cloudflared
```

```bash
nano /etc/cloudflared/token
```

```bash
chmod 600 /etc/cloudflared/token
```

```bash
cat > /etc/systemd/system/cloudflared.service <<'EOF'
[Unit]
Description=Cloudflare Tunnel client
After=network-online.target
Wants=network-online.target

[Service]
TimeoutStartSec=15
Type=notify
ExecStart=/usr/bin/cloudflared --no-autoupdate tunnel run --token-file /etc/cloudflared/token
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
EOF
```

Enable it, but **don't start it yet**. Starting it puts this box on the tunnel, and there's no
app here until §23. It's started in §24.

```bash
systemctl daemon-reload
```

```bash
systemctl enable cloudflared
```

## 15. Docker

Used for ancillary services (MySQL, Redis, Mailpit, Typesense).

```bash
apt install docker.io docker-compose-v2
```

```bash
systemctl enable docker
```

Cap container logs before starting any containers. By default they grow until the disk fills:

```bash
cat > /etc/docker/daemon.json <<'EOF'
{ "log-driver": "local" }
EOF
```

```bash
systemctl restart docker
```

Publish every container port on `127.0.0.1` only (`-p 127.0.0.1:3306:3306`, not `-p 3306:3306`).
Docker writes its own iptables rules and ignores UFW, so a bare `-p` is open to anything the
security group lets through.

These values must match the app's `.env` (§21). The app connects as `root`
(`DB_USERNAME=root`). Keep the single quotes, so a `$`, `&` or space in a value doesn't break it:

```bash
DB_DATABASE='laravel'
DB_PASSWORD='secret'
TYPESENSE_API_KEY='...'
```

### MySQL

```bash
docker run -d --name mysql --restart unless-stopped \
  -p 127.0.0.1:3306:3306 \
  -e MYSQL_ROOT_PASSWORD="$DB_PASSWORD" \
  -e MYSQL_DATABASE="$DB_DATABASE" \
  -v mysql-data:/var/lib/mysql \
  mysql:8.0
```

### Redis

```bash
docker run -d --name redis --restart unless-stopped \
  -p 127.0.0.1:6379:6379 \
  redis
```

### Typesense

```bash
docker run -d --name typesense --restart unless-stopped \
  -p 127.0.0.1:8108:8108 \
  -v /home/$USERNAME/typesense:/data \
  typesense/typesense:26.0 \
  --data-dir /data --api-key="$TYPESENSE_API_KEY" --enable-cors
```

### Mailpit

The UI login lives in a `user:password` file. Create it **before** starting the container: if
it's missing, Docker creates a directory in its place and Mailpit won't start.

```bash
mkdir -p /home/$USERNAME/mailpit-auth
```

```bash
echo 'admin:dev' > /home/$USERNAME/mailpit-auth/ui-auth
```

```bash
docker run -d --name mailpit --restart unless-stopped \
  -p 127.0.0.1:8025:8025 \
  -p 127.0.0.1:1025:1025 \
  -e MP_DATABASE=/data/mailpit.db \
  -e MP_UI_AUTH_FILE=/auth/ui-auth \
  -v /home/$USERNAME/mailpit:/data \
  -v /home/$USERNAME/mailpit-auth/ui-auth:/auth/ui-auth:ro \
  axllent/mailpit
```

### Check

```bash
docker ps
```

```bash
ss -tlnp | grep docker-proxy
```

Every `docker-proxy` line should show `127.0.0.1`, never `0.0.0.0` or `[::]`.

---

## 16. Supervisor Programs

### Horizon

```bash
envsubst '$USERNAME $SITE_PATH' > /etc/supervisor/conf.d/horizon.conf <<'EOF'
[program:horizon]
directory=/home/$USERNAME/$SITE_PATH/current/
command=php8.4 artisan horizon
process_name=%(program_name)s_%(process_num)02d
autostart=true
autorestart=true
user=$USERNAME
numprocs=1
startsecs=1
redirect_stderr=true
stdout_logfile=/home/$USERNAME/logs/horizon.log
stdout_logfile_maxbytes=5MB
stdout_logfile_backups=3
stopwaitsecs=10
stopsignal=SIGTERM
stopasgroup=true
killasgroup=true
EOF
```

> The `stdout_logfile` directory (`/home/$USERNAME/logs`) is created as the deploy user in
> Part 2 (§18). Load the programs there, after the log directory exists.

## 17. Root Crontab

```bash
crontab -e   # Choose nano (option 1) if prompted
```

```cron
# Update Composer — daily at 06:00 AEST (20:00 UTC)
0 20 * * * /usr/local/bin/composer self-update >> /dev/null 2>&1

# Remove unused packages — weekly, Sunday 00:00 AEST (Saturday 14:00 UTC)
0 14 * * 6 { apt-get autoremove -y && apt-get autoclean -y; } >> /dev/null 2>&1
```

The deploy user's own crontab (the Laravel scheduler) is set up in Part 2 (§22).

---

# Part 2 — App Home Setup (as `$USERNAME`)

Everything below lives in the deploy user's home directory. Switch to the deploy user now — you're
still root from Part 1, so no password is needed:

```bash
su - $USERNAME
```

Set the [variables](#variables) again: `su -` dropped them.

From here on, files are **created directly by `$USERNAME`** and are therefore owned by
`$USERNAME` automatically. **No `chown` is required in this part.** Stay in this shell for all of
Part 2.

## 18. Log Directory

```bash
mkdir -p /home/$USERNAME/logs
```

Now that the directory exists, load the Horizon program defined in §16. `supervisorctl` needs
root; §11's sudoers entry allows it without a password:

```bash
sudo supervisorctl reread
```

```bash
sudo supervisorctl update
```

```bash
sudo supervisorctl status   # BACKOFF or FATAL is expected: the project code isn't deployed yet
```

## 19. Site Directory

```bash
mkdir -p /home/$USERNAME/$SITE_PATH
```

## 20. Composer Auth (Private Packages)

Required for Nova, Inertia UI, and Scramble.

```bash
mkdir -p /home/$USERNAME/.config/composer
```

```bash
nano /home/$USERNAME/.config/composer/auth.json
```

```json
{
    "http-basic": {
        "nova.laravel.com": {
            "username": "it@trilogycare.com.au",
            "password": "<from the password manager>"
        },
        "satis.inertiaui.com": {
            "username": "it@trilogycare.com.au",
            "password": "<from the password manager>"
        },
        "satis.dedoc.co": {
            "username": "it@trilogycare.com.au",
            "password": "<from the password manager>"
        }
    }
}
```

## 21. Environment File

Envoyer manages `.env`, so don't write it by hand. Once the server is in Envoyer (§23), tick it
in the project's Environment and save, and Envoyer writes `/home/$USERNAME/$SITE_PATH/.env`. A
file edited on the server gets overwritten the next time anyone saves the environment.

## 22. Deploy User Crontab

```bash
crontab -e   # Choose nano (option 1) if prompted
```

```cron
# Laravel Scheduler — every minute
* * * * * php8.4 /home/$USERNAME/$SITE_PATH/current/artisan schedule:run >> /dev/null 2>&1
```

Then swap in the real values:

```bash
crontab -l | sed "s/\$USERNAME/$USERNAME/g; s/\$SITE_PATH/$SITE_PATH/g" | crontab -
```

```bash
crontab -l
```

---

# Part 3 — First Deploy

## 23. First Deploy (via Envoyer)

Run these as the deploy user. If you've reconnected as root, set the [variables](#variables)
first, then `su - $USERNAME`, then set them again. With `USERNAME` empty, `su -` keeps you as
root, and anything artisan writes would then be owned by root.

1. In Envoyer, add the server to the project: user `$USERNAME`, project path
   `/home/$USERNAME/$SITE_PATH`. Envoyer shows a public key. Add it **before deploying**, or
   Envoyer can't connect:

   ```bash
   nano /home/$USERNAME/.ssh/authorized_keys
   ```

2. In the project's Environment, tick the new server and save (§21). A new project needs an
   `APP_KEY` in that environment first. Generate one and paste it in:

   ```bash
   php -r 'echo "base64:".base64_encode(random_bytes(32)).PHP_EOL;'
   ```

3. Trigger a deploy. Envoyer creates `releases/` under `$SITE_PATH`, with a timestamped folder
   per release (e.g. `20260101000000`), and points `current` at the newest.

### Post-Deploy Steps

Pick up the newest release:

```bash
export RELEASE=$(ls -1 /home/$USERNAME/$SITE_PATH/releases | tail -n 1) && echo $RELEASE
```

### Fix Permissions

Because Envoyer deploys over SSH **as `$USERNAME`**, every release file is already owned by the
deploy user — **no `chown` needed**. Only the writable-directory permission bits need setting:

```bash
chmod 755 /home/$USERNAME
```

```bash
chmod -R 775 /home/$USERNAME/$SITE_PATH/releases/$RELEASE/storage
```

```bash
chmod -R 775 /home/$USERNAME/$SITE_PATH/releases/$RELEASE/bootstrap/cache
```

### Restart Workers

```bash
sudo supervisorctl restart all
```

### Seed the Database and Search Index (new database only)

Envoyer installs with `composer install --no-dev`, but the seeders use factories, which need
Faker (a dev package). Install dev packages into this release just for the seed, then **deploy
again in Envoyer** straight after, to go back to `--no-dev`. Left in place, dev packages such as
Laravel Boost switch themselves on when `APP_DEBUG=true`.

```bash
cd /home/$USERNAME/$SITE_PATH/current
```

```bash
composer install --no-interaction
```

```bash
php artisan migrate --seed --force
```

```bash
php artisan scout:reindex
```

`scout:reindex` is tc-portal's command for importing every searchable model. It queues the work,
so Horizon has to be running (above). Other apps: run `php artisan scout:import` for each model.

## 24. Start the Tunnel (if behind a Cloudflare Tunnel)

As root. If this box replaces an old one, stop the old box's connector first, so Cloudflare doesn't
split requests between the two. On the old box:

```bash
systemctl disable --now cloudflared
```

Then on this box:

```bash
systemctl start cloudflared
```

```bash
systemctl status cloudflared
```

---

## Appendix A: Verify the single-user setup

After deploying, confirm nothing is running as `www-data`. Run as root, with the
[variables](#variables) set:

FPM, nginx and Horizon workers should all show `$USERNAME` (the nginx master stays root, which is
normal):

```bash
ps aux | grep php-fpm
```

```bash
ps aux | grep nginx
```

```bash
ps aux | grep horizon
```

New log files should be owned by `$USERNAME`:

```bash
ls -al /home/$USERNAME/$SITE_PATH/current/storage/logs/
```

nginx's working directories should be owned by `$USERNAME`, not `www-data`:

```bash
ls -ld /var/lib/nginx /var/lib/nginx/fastcgi
```

Load a page / trigger an action that writes a log, then re-check the logs directory —
the new file should be `$USERNAME:$USERNAME` and there should be no permission errors.
Also load a **heavy page** (e.g. a dashboard or list view that returns a large response) to
confirm nginx can buffer it — if you get `ERR_INCOMPLETE_CHUNKED_ENCODING`, `/var/lib/nginx`
still needs `chown -R $USERNAME:$USERNAME`.

---

## Appendix B: Mailpit Web UI (Optional)

To expose Mailpit's web interface on `$MAIL_HOST`. Run as root, with the [variables](#variables)
set: with `MAIL_HOST` empty, the config gets `server_name ;` and `nginx -t` fails.

### DNS

Add an A record for `$MAIL_HOST` pointing to the same EC2 IP.

### Nginx Reverse Proxy

```bash
envsubst '$MAIL_HOST' > /etc/nginx/sites-available/mailpit <<'EOF'
server {
    listen 80;
    server_name $MAIL_HOST;

    location / {
        proxy_pass http://localhost:8025;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
EOF
```

### If behind a Cloudflare Tunnel

Skip the A record and the certbot step below. Add `$MAIL_HOST` to the tunnel as a public
hostname instead, which creates the DNS record. Give the route the same settings as §14
(service `https://localhost:443`, No TLS Verify on), with HTTP Host Header `$MAIL_HOST`. Then put `$MAIL_HOST` behind Cloudflare Access (Zero Trust → Access →
Applications, with the "Allow TrilogyCare Staff" policy). Access is set per hostname, and Mailpit
holds every password reset and login code the app sends. Then reuse §13's self-signed certificate and localhost-only listener:

```bash
sed -i "s|^    listen 80;|    listen 127.0.0.1:443 ssl;\n    ssl_certificate     /etc/ssl/certs/$SITE_PATH.crt;\n    ssl_certificate_key /etc/ssl/private/$SITE_PATH.key;|" /etc/nginx/sites-available/mailpit
```

### Enable it

```bash
ln -s /etc/nginx/sites-available/mailpit /etc/nginx/sites-enabled/
```

```bash
nginx -t && systemctl reload nginx
```

### SSL

> **Behind a Cloudflare Tunnel? Skip this.** Certbot fails there: its challenge can't get past
> Cloudflare Access, and the tunnel uses §13's self-signed certificate instead.

```bash
certbot --nginx -d $MAIL_HOST
```

---

## Appendix C: If Installing pnpm

Only for apps that build with pnpm. tc-portal uses npm, which comes with Node (§6).

As root, install the library the pnpm standalone binary needs:

```bash
apt install -y libatomic1
```

As the deploy user, install pnpm with the standalone installer. It drops into the deploy user's
home (`~/.local/share/pnpm`) and wires up `PNPM_HOME`/`PATH` in the shell rc file.

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

```bash
source ~/.bashrc
```

```bash
pnpm --version
```

> **Envoyer / non-interactive shells:** the installer adds `PNPM_HOME` to `~/.bashrc`, which is only
> sourced by interactive shells. If Envoyer's deploy hooks can't find `pnpm`, call it by full path
> (`$HOME/.local/share/pnpm/pnpm`) in the hook.
