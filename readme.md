# VPS Manager CLI

A command line hosting manager for your VPS: websites, PHP-FPM pools, MySQL, SSL, chroot and backups.

VPS Manager sets up and manages a LEMP stack (Linux, NGINX, MySQL, PHP-FPM) on an Ubuntu VPS. Each website ("hosting") gets its own configuration:

- creates a new hosting user with directories and correct, secure permissions
- creates and manages NGINX hosts, PHP-FPM pools and MySQL databases for each hosting
- manages Let's Encrypt SSL certificates (certbot) and updates the NGINX configuration to match
- optionally locks the hosting user into an isolated **chroot** SSH/SFTP environment
- backs up whatever you need: websites, databases, custom directories (NGINX, PHP, MySQL configs, crontabs...)
- backs up into an encrypted, deduplicated [restic](https://restic.net) repository on an SFTP server (e.g. Hetzner Storage Box) or a local directory, with email notifications on errors

Everything is ready out of the box. You configure the features with the installation commands. If you only need backups, you can set up just the backups.

---

## Table of contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Configuration reference](#configuration-reference)
4. [How it works (architecture)](#how-it-works-architecture)
5. [Managing hostings](#managing-hostings)
6. [SSL certificates](#ssl-certificates)
7. [Monitor: protection against scanners](#monitor-protection-against-scanners)
8. [Chroot environments](#chroot-environments)
9. [MySQL databases](#mysql-databases)
10. [Backups](#backups)
11. [Server settings](#server-settings)
12. [Laravel queues and Octane](#laravel-queues-and-octane)
13. [Updating](#updating)
14. [Local development with Docker](#local-development-with-docker)
15. [Code style](#code-style)

---

## Requirements

- **Ubuntu server** (other Debian based systems may work). The tool is built around `apt`, `systemd`/`service`, `useradd` and `/etc/*` paths.
- **root access.** Every command checks `whoami` and refuses to run as any user other than `root`.
- **PHP 8.3 or newer** (8.3, 8.4, 8.5) for running the CLI itself (Composer dependencies: Symfony Console 7.4 LTS, Carbon 3, PHPMailer 7). `composer.json` pins the platform to PHP 8.3, so Composer resolves the same packages on every supported version and `composer install` / `composer update` work on all of them.
- **NGINX**
- **PHP-FPM** in one or more supported versions: `8.2`, `8.3`, `8.4`, `8.5`
- **MySQL** (the installer offers MySQL 9.7 LTS)
- **certbot** with the NGINX plugin (`python3-certbot-nginx`) for SSL certificates
- For backups: `restic` 0.17 or newer (`backup:setup` installs the pinned release), `mysqldump`, `ssh` for an SFTP repository

`wamp_setup.sh` installs all of these for you (see below).

---

## Installation

```bash
cd /root/
git clone https://github.com/MarekGogol/vpsmanager-cli vpsmanager && cd vpsmanager
bash install.sh
```

VPS Manager lives in **`/root/vpsmanager`** on every server: the alias `vpsmanager` in `/root/.bashrc`, the jobs of `backup:run` and `monitor:collect` in `/etc/cron.d/vpsmanager` use this path. To move an older installation from `/root/vpsmanager-cli`, wait until no `vpsmanager` process runs, `mv /root/vpsmanager-cli /root/vpsmanager` and run `backup:setup` or `monitor:install` again to rewrite `/etc/cron.d/vpsmanager`, and replace the path in the alias in `/root/.bashrc`.

`install.sh` runs three steps:

1. `bash wamp_setup.sh` prepares the server (packages, PHP, MySQL, NGINX...).
2. `composer install --no-plugins --no-scripts` installs the PHP dependencies.
3. `php vpsmanager install --vpsmanager_path=$(pwd)` starts the interactive configuration of VPS Manager.

### What `wamp_setup.sh` does

The script must run as root. First it checks your VPS for PHP, MySQL, NPM, NodeJS, Composer and more. It then asks before installing each missing component (`[Y/n]`). If a component is already installed, it only prints a green "is installed" message.

| Step | What happens |
|---|---|
| System update | `apt-get update && apt-get upgrade` |
| Timezone | `timedatectl set-timezone Europe/Bratislava` |
| Base packages | `zip`, `unzip`, `ssl-cert`, `gcc`, `libpng-dev`, `make`, `software-properties-common`, `fail2ban` (enabled), `rsyslog` (`/var/log/auth.log` for the `sshd` jail of fail2ban) |
| Locales | generates `sk_SK`, `cs_CZ`, `de_DE`, `pl_PL`, `ru_UA` (plain and `.UTF-8`) |
| NGINX | `apt install nginx` and starts the service |
| ImageMagick | `apt install imagemagick` |
| PHP 8.2 / 8.3 / 8.4 / 8.5 | each version is offered separately, from `ppa:ondrej/php` / `packages.sury.org`. Installs `fpm`, `cli`, `soap`, `mysql`, `zip`, `gd`, `mbstring`, `curl`, `xml`, `bcmath`, `redis`, `common`, `imagick`, `intl`, `tidy`, `sqlite3`, and adds `Restart=always` to the `phpX.Y-fpm` systemd unit |
| certbot | `certbot` + `python3-certbot-nginx` |
| NodeJS | NodeSource LTS setup, `nodejs` + `npm` |
| MySQL 9.7 LTS | adds the official MySQL APT repository (preselected `mysql-9.7-lts`), installs `mysql-server`, runs `mysql_secure_installation` and `scripts/protect-mysql-from-oom.sh`. That script adds a systemd override that protects MySQL from the OOM killer |
| Composer | installs into `/usr/local/bin/composer` |
| Image optimization (optional) | `jpegoptim`, `optipng`, `pngquant`, `gifsicle`, `webp`, and `svgo` through npm |
| journald | limits the journal size (`SystemMaxUse=300M`, `SystemKeepFree=500M`, `SystemMaxFileSize=200M`, `SystemMaxFiles=10`, `MaxRetentionSec=3month`) and restarts `systemd-journald` |

### The `install` command

```bash
php vpsmanager install
```

The command:

1. Adds the shell alias `alias vpsmanager="php /path/to/vpsmanager"` to `~/.bashrc`, once. After you open a new shell you can run `vpsmanager <command>` from anywhere.
2. Asks for each configuration value below. Press enter to keep the current value, or the default on a first install.
3. If you choose a default PHP version that is installed, it switches the system `php` CLI to it with `update-alternatives --set php /usr/bin/phpX.Y`.
4. It lets the NGINX default server (`sites-available/default`) refuse HTTPS of the names no website knows (`ssl_reject_handshake on`, NGINX 1.19.4+); an older NGINX gets the self signed snakeoil certificate, created by `make-ssl-cert` when it is missing. There is no question, see `nginx-default` of [Server settings](#server-settings).
5. It saves everything into `src/config.php`.

Options:

| Option | Description |
|---|---|
| `--vpsmanager_path`, `--host`, `--open_basedir`, `--no_chmod` | Options for the (currently unused) VPS Manager web interface hosting. `install.sh` passes `--vpsmanager_path` |

You can run `install` again at any time to change the configuration. Values you already set are offered as defaults.

---

## Configuration reference

All configuration lives in **`src/config.php`**, a plain PHP file that returns an array. The file is git-ignored. It is written by `install` and `backup:setup`, and each save runs `chown root:root` and `chmod 600` on it, because it contains passwords. Never commit or share it.

### Server keys (`install`)

| Key | Default | Description |
|---|---|---|
| `nginx_path` | `/etc/nginx` | NGINX configuration directory (`sites-available`, `sites-enabled`, `conf.d`) |
| `nginx_is_proxied` | `false` | Set to `true` if the server sits behind a load balancer that sends proxied SSL requests. HTTPS `listen` directives then get `proxy_protocol` |
| `php_path` | `/etc/php` | PHP configuration directory. Pools are stored in `{php_path}/{version}/fpm/pool.d/` |
| `ssl_path` | `/etc/letsencrypt/live` | Directory with Let's Encrypt certificates |
| `ssl_email` | a placeholder address | Email passed to certbot (`-m`). Must be a valid address |
| `php_version` | `8.5` | Default PHP version for new hostings. One of `8.2`, `8.3`, `8.4`, `8.5` |
| `www_path` | `/var/www` | Root directory of all hostings |
| `self_signed_ssl` | `true` | The NGINX default server answers HTTPS of unknown names (refused, or the snakeoil certificate before NGINX 1.19.4) |
| `mysql_user` | `root` | MySQL admin user that creates and removes databases |
| `mysql_pass` | empty | Password of `mysql_user`. The prompt shows it masked |
| `mysql_host` | `localhost` | Host part of created MySQL users (`localhost`, `192.168.1.%`, `%`...). The CLI itself always connects to `localhost` |
| `monitor_url` | `https://monitor.marekgogol.sk` | Url of the monitor, set by `monitor:install` |
| `monitor_token` | - | Token of the server in the monitor (button Inštalovať of the server), set by `monitor:install` |
| `monitor_collect` | `false` | `monitor:collect` runs from `/etc/cron.d/vpsmanager`, set by `monitor:install` (`false` by `--remove`) |

### Backup keys (`backup:setup`)

| Key | Default | Description |
|---|---|---|
| `backup_server_name` | `MyVpsServer` | Name of this server. The host of its snapshots and the name in email subjects |
| `backup_repository_type` | `sftp` | `sftp` (a repository on an SFTP server) or `local` (a local directory or a mounted disk) |
| `backup_local_path` | `/var/vpsmanager_backups/restic` | Directory of a local repository, created with `chmod 700` |
| `backup_sftp_host` | | Address of the SFTP server, e.g. `u123456-sub1.your-storagebox.de` |
| `backup_sftp_user` | the sub-account of a Storage Box host | SSH user of the SFTP server |
| `backup_sftp_port` | `23` for a Storage Box, else `22` | SSH port of the SFTP server |
| `backup_sftp_path` | `restic` | Directory of the repository, relative to the home of the user |
| `backup_sftp_key` | `/root/.ssh/vpsmanager_backup` | SSH key of the SFTP server, generated (ed25519) when it does not exist |
| `backup_password` | random | Password of the server in the repository, generated by `backup:setup`. Keep the recovery password in your password manager, see [Recovery password](#recovery-password) |
| `backup_keep_databases` | `['within' => '1d', 'daily' => 7, 'weekly' => 4, 'monthly' => 6]` | Retention of every database, the `--keep-*` options of `restic forget` |
| `backup_keep_data` | `['daily' => 7, 'weekly' => 4, 'monthly' => 3]` | Retention of every website and of the directories |
| `backup_www_path` | `/var/www` | Directory whose subdirectories (one per website) are backed up |
| `backup_directories` | `/etc/nginx;/etc/php;/etc/mysql --exclude="*/debian.cnf";/etc/ssh/sshd_config;/var/spool/cron/crontabs` | `;`-separated list of extra paths. After the first space only `--exclude=pattern` is supported. Use `-` to back up no directories. `backup:setup` offers only the paths which exist on the server, e.g. no `/etc/nginx` on a database server |
| `email_notifications` | `true` | Send an email when a backup error occurs |
| `email_receiver` | | Address that receives notifications |
| `email_server` | | SMTP server as `host:port`. Port `465` uses SMTPS, any other port uses STARTTLS. With no port, `465` is used |
| `email_username` | | SMTP username, also used as the sender address |
| `email_password` | | SMTP password. You type it hidden and it is shown as `********` |
| `crontab_add` | `true` | Run the backups from `/etc/cron.d/vpsmanager`: everything daily at 4 AM, the maintenance on Sundays at 5 AM, at `backup_cron_minute` |
| `backup_cron_minute` | derived from `backup_server_name` | Minute (0-59) of all backup jobs, so the servers on one storage do not start at once. Set once by `backup:setup`, change it here and run `cron:write` |
| `backup_databases` | `true` when MySQL or MariaDB is installed | Back up the databases of this server. Off on an application server whose databases are on another server, then `mysqldump` is not required and cron has no job of the databases |
| `backup_databases_interval` | `6` | The databases are backed up also every 1, 2, 3, 4, 6, 8 or 12 hours, `0` only daily |

The `backup_local_path` key is asked only for a local repository, the `backup_sftp_*` keys only for an SFTP repository, the email keys only when `email_notifications` is on. The retention keys are not asked, change them in `src/config.php`.

---

## How it works (architecture)

```
vpsmanager                  # entry script (Symfony Console application "VPS Manager")
install.sh                  # server setup + composer install + `install` command
wamp_setup.sh               # apt based server provisioning
scripts/                    # extra shell scripts (MySQL OOM protection)
src/
├── Application.php         # base class: config, console I/O, helper container, path helpers
├── config.php              # generated configuration (git-ignored, chmod 600)
├── Command/                # Symfony console commands (user interaction only)
│   ├── InstallManagerCommand.php
│   ├── SSLCreateCommand.php
│   ├── Hosting/            # hosting:create, hosting:remove
│   ├── Chroot/             # chroot:create, chroot:update, chroot:remove
│   ├── Mysql/              # mysql:create, mysql:reset, mysql:remove
│   ├── Backup/             # backup:setup, backup:run, backup:list, backup:restore, backup:maintenance,
│   │                       #   backup:restic, backup:test, backup:test-mail
│   ├── Laravel/            # laravel:queue, laravel:octane
│   ├── Settings/           # setup:run, swap:refresh
│   └── Monitor/            # monitor:install, monitor:collect, monitor:listen, monitor:ip:list, monitor:ip:allow,
│                           #   monitor:ip:deny, monitor:report
├── Helpers/                # the actual server logic
│   ├── helpers.php         # global functions (vpsManager(), isValidDomain(), createDirectories()...)
│   ├── Hosting.php         # orchestrates create/remove of a whole hosting
│   ├── Server.php          # linux users, groups and the domain directory tree
│   ├── Nginx.php           # NGINX hosts, sites-enabled symlinks, config test/reload/restart,
│   │                       #   managed vpsmanager files and includes in the hosts (monitor)
│   ├── Fail2ban.php        # jails against scanners, bans, unbans, rsyslog for auth.log
│   ├── Monitor.php         # access log rotation and the report of monitor:report
│   ├── MonitorAgent.php    # agent of the monitor (monitor:collect): metrics, windows of requests, shared bans
│   ├── RequestStats.php    # hosts of server_name, reading the logs from the last position (listen, collect)
│   ├── PHP.php             # PHP-FPM pools, versions, restart, default CLI version
│   ├── MySQLHelper.php     # databases and users via mysqli
│   ├── Certbot.php         # Let's Encrypt certificates + NGINX HTTPS rewrite
│   ├── Chroot.php          # chroot jail building and removal
│   ├── Backup.php          # backups into restic, retention, email
│   ├── Restic.php          # restic binary: installation, repository, commands
│   ├── SSH.php             # sshd config test and restart
│   ├── Settings/           # settings of setup:run, one class each (Setting.php is their base),
│   │                       #   SystemInfo.php (memory, swaps), SwapRefresh.php (swap:refresh)
│   ├── Stub.php            # tiny template engine for files in src/Stub
│   └── Response.php        # success/error result object with console output
├── Stub/                   # templates: nginx.template.conf, nginx.redirect.conf,
│                           #   php-pool.conf, hello.php, banner.txt, fail2ban.scanners.conf
├── Resources/nginx/        # shared NGINX config copied into /etc/nginx
│   ├── nginx.conf
│   ├── conf.d/webp.conf, conf.d/vpsmanager-scanners.conf, conf.d/vpsmanager-monitor.conf
│   └── vpsmanager/         # general.conf, fastcgi-php.conf, cors-preflight.conf,
│                           #   scanners.conf, scanners.html, monitor.conf
├── Resources/fail2ban/     # filter.d and fail2ban.d files of the monitor
├── Resources/monitor/      # logrotate configuration and hourly cron of the access log, metrics.sh of the agent
└── Traits/
    └── PHPSettingsTrait.php # supported PHP versions and per-pool php_admin_value settings
```

### Flow of a command

1. `vpsmanager` loads the Composer autoloader, including `src/Helpers/helpers.php`, registers all commands and runs the Symfony application.
2. A command calls `vpsManager()->bootConsole($output, $input, $helper)`. `vpsManager()` returns a single shared `Application` instance. Booting stores the console I/O, which lets helpers ask follow-up questions, and it checks that the user is `root`.
3. The command collects its input (arguments, options or interactive questions) and calls a helper, for example `vpsManager()->hosting()->create($domain, [...])`.
4. **Helpers** extend `Application`, so each one has `config()`, the path helpers and access to the other helpers (`$this->nginx()`, `$this->php()`, `$this->mysql()`...). Each helper is created once and cached (`Application::boot()`).
5. Helpers return a **`Response`** object: `success`, `error` or plain `message`. `->writeln()` prints it to the console, and `->isError()` lets the caller stop the flow.

### Stubs and resources

- `Stub` loads a file from `src/Stub`, replaces placeholders (`{host}`, `{path}`, `{php_sock_name}`, `{{user}}`...), can add lines before or after the content, and saves it to the target path.
- The first time an NGINX host is created, the contents of `src/Resources/nginx` are copied into `nginx_path`: the `vpsmanager/` snippets, `nginx.conf` and `conf.d/*`. This happens only if `{nginx_path}/vpsmanager` does not exist yet. The snippets add security headers, deny access to dotfiles, set static asset caching, serve WebP/JXR images when the browser accepts them, and hold the FastCGI and CORS preflight settings used by every host.

### Naming conventions

For a domain like `blog.example.com`:

| Thing | Value |
|---|---|
| Linux user and group | `example.com` (subdomains are stripped, see `toUserFormat()`) |
| User directory | `{www_path}/example.com` |
| Web data directory | `{www_path}/example.com/data` |
| PHP-FPM pool | `{php_path}/{ver}/fpm/pool.d/example.com.conf`, pool name `[example.com]` |
| PHP-FPM socket | `/run/php/php{ver}-fpm-example.com.sock` |
| NGINX host | `{nginx_path}/sites-available/blog.example.com`, symlinked into `sites-enabled` |
| MySQL database and user | `blog_example_com` (every non-alphanumeric run becomes `_`) |
| Supervisor programs | `/etc/supervisor/conf.d/example.com.conf`, programs `example.com-web-queue`, `example.com-sub-api-octane`... |

All hosting users are also members of the `vpsmanager_hosting_user` group. Chrooted users are also in `vpsmanager_chroot_user`.

---

## Managing hostings

### Create new hosting

```bash
sudo php vpsmanager hosting:create [domain] [--php_version=8.5]
```

| Argument / option | Description |
|---|---|
| `domain` (argument or `--domain`) | Domain of the hosting. You are asked for it if it is missing or invalid |
| `--php_version` | PHP version of the pool. If omitted, you choose from `8.2`, `8.3`, `8.4`, `8.5` (default from config). The version must be installed |

You are also asked whether to create a **chroot** environment and a **MySQL user and database**. The default for both is no.

What happens, step by step:

1. **Pre-checks.** The domain must be valid and the PHP version installed. If an NGINX host, linux user or PHP pool already exists, you are asked whether to continue with the existing one. Otherwise the command stops.
2. **Linux user.** `useradd` creates user `{domain}` with its own group, adds it to the `vpsmanager_hosting_user` group, and sets a random 16 character password. The password is printed once. The home directory is the web data directory, or `/data` for chroot users.
3. **MySQL** (optional). Creates database `{db_name}` (`utf8mb4_general_ci`) and user `{db_name}@{mysql_host}` (`caching_sha2_password`) with a random 20 character password and all privileges on that database. The password is printed once.
4. **Directory tree** (`/var/www/{domain}`):

   ```
   /var/www/example.com             710  (755 root:root with chroot)
   └── data                         710  web data, user home
       ├── web                      710
       │   └── public               710  document root of www.example.com (hello index.php)
       ├── sub                      710  subdomains
       │   └── {sub}/public         710  created when you create a subdomain hosting
       ├── logs                     750  root:{user}  NGINX error.log + php.log
       └── .ssh                     710  {user}:{user}
   ```

   Directories are owned by `{user}:www-data` with the setgid bit, unless the tree above says otherwise. NGINX can enter them, but other hosting users cannot. Each new `public` directory gets a placeholder `index.php`.
5. **Chroot** (optional). See [Chroot environments](#chroot-environments).
6. **PHP-FPM pool.** `{php_path}/{ver}/fpm/pool.d/{user}.conf` is generated from `src/Stub/php-pool.conf`. It runs as `{user}:{user}` and listens on `/run/php/php{ver}-fpm-{user}.sock` (owner `www-data`), with `pm = dynamic` and `max_children = 5`. The following `php_admin_value` settings are added:
   - `error_log = {data}/logs/php.log`
   - `memory_limit = 256M`, `upload_max_filesize = 40M`, `post_max_size = 40M`
   - `open_basedir = {www_path}/{user}:/tmp`
   - `disable_functions =` a long list of dangerous functions (`exec`, `shell_exec`, `system`, `passthru`, `popen`, `proc_*`, `pcntl_*`, `posix_*`, `eval`...)
7. **NGINX host.** `sites-available/{domain}` is generated from the stubs and symlinked into `sites-enabled`. It contains three `server {}` blocks, each marked with a comment. The SSL command finds the blocks by these comments, so **do not delete the comments**:
   - `# Default domain redirect (non www to www)`: `example.com` → `$host`
   - `# Default host configuration`: `www.example.com`, root `data/web/public`, PHP through the pool socket
   - automatic subdomains: `www.{sub}.example.com` → `{sub}.example.com`, and `~^(?<sub>.+)\.example\.com$` served from `data/sub/$sub/public`. A new subdomain only needs its directory.
8. **Reload.** `nginx -t` runs, then `service nginx restart` and `service php{ver}-fpm restart`. If the NGINX test fails, NGINX is not restarted and the error is printed.

### Remove hosting

```bash
sudo php vpsmanager hosting:remove [domain]
```

You are asked whether to **permanently delete the storage data** (`/var/www/{domain}`) and the **MySQL user and database**. The default for both is no. The domain must have an existing NGINX host.

1. Removes the NGINX host from `sites-enabled` (including a dangling symlink) and from `sites-available`
2. Removes the PHP-FPM pool of the domain from every PHP version where it exists
3. Tests and restarts NGINX, and restarts each affected PHP-FPM version
4. Removes the linux user (`userdel`)
5. Optional: drops the database and the user `{db_name}@{mysql_host}`
6. Optional: unmounts and removes the chroot, then deletes all web data with `rm -rf`

---

## SSL certificates

```bash
sudo php vpsmanager hosting:ssl [domain]
```

This command generates Let's Encrypt certificates with certbot and updates the NGINX host to use them.

1. Fails if a certificate for the domain already exists in `ssl_path`.
2. Runs `certbot certonly --nginx --agree-tos -n -m {ssl_email} -d example.com -d www.example.com`. For a subdomain only `-d sub.example.com` is passed. If certbot fails, the command to run manually is printed.
3. Rewrites `sites-available/{domain}`:
   - **Domain**: the redirect block now listens on port 80 for both `example.com` and `www.example.com` and redirects to `https://`. The default host block switches to `listen 443 ssl http2` (IPv4 and IPv6), serves both names, gets the `ssl_certificate` / `ssl_certificate_key` / `options-ssl-nginx.conf` / `ssl-dhparams.pem` directives, and redirects `https://example.com` to `https://www.example.com`.
   - **Subdomain**: adds a `# Redirect to https for subdomain ...` block (port 80 to https) and a `# HTTPS host for subdomain ...` block that reuses the existing PHP-FPM socket.
   - When `nginx_is_proxied` is on, `proxy_protocol` is added to the HTTPS listeners.
4. Tests and restarts NGINX.

Certificate renewal is handled by certbot's own systemd timer or cron job.

---

## Monitor: protection against scanners

Bots scan every domain of a server all day: WordPress paths (`/wp-login.php`, `/wp-content/plugins/…`), secrets (`/.env`, `/.git/config`), backups (`/backup.sql`) and known exploits. Without protection every such request boots the application in PHP-FPM, and a scan of a few dozen paths occupies all workers of a small pool for a moment. The monitor answers them in NGINX without PHP, bans the scanners in the firewall for all websites of the server, and keeps a week of access log to find what else should be banned.

| Command | What it does |
| --- | --- |
| `monitor:install` | Installs or updates the whole monitor: NGINX rules, fail2ban jails, access log, agent of the monitor. `--dry-run`, `--without-access-log`, `--url=`, `--token=`, `--remove` |
| `monitor:collect` | Agent of the monitor, run by cron every 5 minutes: metrics, requests of the hosts and bans to the monitor, shared bans back, see [Agent of the monitor](#agent-of-the-monitor-monitorcollect). `--dry-run` (`-v` prints the data) |
| `monitor:listen` | Live requests of the hosts: per minute, per second, since the start, 5xx, response time, blocked. `--host=`, `--all`, `--interval=2`, `--limit=30`, `--duration=` |
| `monitor:ip:list` | Banned addresses of all fail2ban jails (also `sshd`) with the time of the ban and its end. `--jail=` |
| `monitor:ip:allow <ip>` | Unbans the address on all servers: in all jails here, forgets its previous bans (the next one starts from a day) and hides it in the monitor, the other servers unban it within 5 minutes. `--local` only here, `--jail=` only in one jail here |
| `monitor:ip:deny <ip>` | Bans the address now here (or on the routers) and shares the ban through the monitor, the other servers ban it within 5 minutes. `--days=1\|7\|30` (30), `--local` only here |
| `monitor:report` | Summary of the access log for an analysis (also by AI). `--hours=24`, `--limit=20`, `--json` |

### Install and update

```bash
cd /root/vpsmanager && git pull
sudo php vpsmanager monitor:install --dry-run
sudo php vpsmanager monitor:install
```

Run `monitor:install` on every server after every update of VPS Manager. It writes only what changed and is safe to run again: the second run reports `already up to date` three times. The output has four parts, `Rules against scanners`, `Access log`, `fail2ban` and `Agent of the monitor`.

New hosts and sections need no other run: `hosting:create`, `hosting:ssl` (HTTPS sections of subdomains) and `laravel:octane` add the same includes as `monitor:install` (rules, rules against `.php` files without a password, access log). Only the parts installed on the server are added, recognized by their files in `conf.d`, so a server without the monitor creates hosts without it.

- Every part tests its configuration first (`nginx -t`, `fail2ban-client -t`) and restores all hosts and files when it is not valid, so NGINX and fail2ban keep running with the previous configuration.
- `--without-access-log` installs the rules and fail2ban only.
- `--remove` removes everything: includes from the hosts, fail2ban jails, the access log with its rotation (also with `--without-access-log`, the access log uses the log format of the rules and is removed first). It brings back `access_log off;` of the hosts.
- It works on Debian 12 and Ubuntu 20.04+ (NGINX 1.18+, fail2ban 0.11+), the server needs `fail2ban` (installed by `wamp_setup.sh`).
- The first run asks for the url of the monitor and the token of the server (button Inštalovať of the server in the monitor), later runs offer the saved ones. `--url=` and `--token=` answer without questions. A server with the old bash agent of the monitor offers its url and token and the agent is removed, see [Agent of the monitor](#agent-of-the-monitor-monitorcollect).
- A server without NGINX (`nginx_path` does not exist, e.g. a router) gets the agent of the monitor only.

### How it works

```text
request ─▶ firewall (iptables) ─▶ NGINX server section ─▶ location ─▶ PHP-FPM / proxy
            │                       │
            │  f2b-vpsm-recidive    │  vpsmanager/scanners.conf (rewrite phase, before any location)
            │  f2b-vpsmanager-…     │    scanner path ─▶ 403 + scanners.html, line in vpsmanager-scanners.log
            │  (banned → rejected)  │  vpsmanager/monitor.conf
            │                       │    other request ─▶ line in /var/log/vpsmanager/access.log
            ▲                       │
            └── fail2ban reads vpsmanager-scanners.log, bans repeating addresses for all websites
```

1. **NGINX rules** (`vpsmanager/scanners.conf` and `vpsmanager/scanners-php.conf`) answer paths which no Laravel application serves with `403` and a static page in English and Slovak (`vpsmanager/scanners.html`, a link to the homepage). The request never reaches PHP. The rules are `if` blocks of the server level, they run in the rewrite phase before any `location`, so the position of the include does not matter. `418` is only an internal marker of the rules (`error_page 418 =403`), the visitor receives `403`, other `403` pages of the hosts are not changed. The block page has `auth_basic off`, hosts protected by a password show it too instead of asking for the password.
2. **fail2ban** reads the log of the blocked requests and bans an address in the firewall for every website of the server: an hour after 5 blocked requests in 10 minutes, then a day, 7 days and 30 days for a scanner which comes back (see [Levels of the bans](#levels-of-the-bans)).
3. **Access log** (`vpsmanager/monitor.conf`) logs all other requests for a week, `monitor:report` turns it into a summary of addresses and paths which may need a ban.

### Blocked paths

| Rule | Examples |
| --- | --- |
| Dot files, except Let's Encrypt challenges (`.well-known`) | `/.env`, `/api/.env`, `/.git/config`, `/.aws/credentials`, `/.htaccess` |
| WordPress, also under a directory | `/wp-admin`, `/wp-content/…`, `/blog/wp-includes/…`, `/wp-login.php`, `/xmlrpc.php`, `?rest_route=` |
| Backups and leftovers of editors, in any directory except uploads | `*.sql`, `*.sql.gz`, `*.sql.zip`, `*.bak`, `*.old`, `*.orig`, `*.save`, `*.swp`, `*~` |
| Archives of the whole site, in the root only | `/backup.zip`, `/www.tar.gz`, `/public_html.zip`, `/db.zip` |
| Secrets and project files, in the root only | `/id_rsa`, `/credentials.txt`, `/docker-compose.yml`, `/composer.json`, `/package.json`, `/artisan`, `/phpinfo.php` |
| Deployment and AI gateway configuration, in the root only | `/serverless.yml`, `/template.yaml`, `/samconfig.toml`, `/main.tf`, `/terraform.tfvars.json`, `/terraform.tfstate`, `/litellm_config.yaml`, `/litellm/config.yaml` |
| Private keys, certificates, secrets and Docker files, in the root only | `/server.key`, `/key.pem`, `/secrets.json`, `/credentials.json`, `/Dockerfile` |
| Exploits of other software | `/cgi-bin/…`, `/vendor/phpunit/…`, `eval-stdin.php`, `/rest/api/1.0/application-properties` (Jira, Confluence), `/_profiler/…` (Symfony), `/_ignition/…` (Laravel in debug mode) |
| Other `.php` files than `index.php` (`scanners-php.conf`) | `/worksec.php`, `/r5t.php`, `/admin/simple.php`, `/info.php` |

What is never blocked:

- `index.php` in any directory (`/index.php`, `/index.php/produkt/x`, `/pma/index.php`) and PHP files of CrudAdmin under `/vendor/crudadmin/` (the connector of CKFinder).
- Anything in sections marked by the comment `# vpsmanager:no-scanners` (e.g. phpMyAdmin of a tools host behind a password, whose own requests look like scans). They get no rules and no bans, the access log stays; `monitor:install` removes the rules of a section marked later.
- Any `.php` file in sections marked by the comment `# vpsmanager:allow-php` (an application serving its own PHP file besides `index.php`, e.g. `/booking/proxy.php` of owe.hu). The other rules stay.
- Any `.php` file in sections protected by a password (`auth_basic` of the server level, e.g. phpMyAdmin, adminer and `php/83/info.php` of `tools.*`) and in WordPress sections, they do not get `scanners-php.conf`. A legacy PHP website with other entry files than `index.php` needs a password, or the include of `scanners-php.conf` has to be removed from its section after every `monitor:install`.
- Uploads and downloads: `.zip`, `.gz`, `.pdf` anywhere (`/uploads/export.zip`, `/admin/files/imports_files/file/import.zip`).
- Backups in the storage of uploads of the applications, at least three directories deep with `uploads`: `/uploads/{table}/{field}/dump.sql.gz` is served, `/uploads/dump.sql` and `/uploads/x/dump.sql` are blocked.
- Paths which only resemble a rule: `/blog`, `/wordpress`, `/data`, `/backup`, `/search?q=wp-admin`, `/zmluva.old.pdf`.

The include is added to every server section of the enabled hosts which serves an application: after `include vpsmanager/general.conf;`, or at the end of sections without it (Nuxt, Node and other applications behind `proxy_pass`). Sections without any `location` (redirects to https or www) are skipped. Sections serving WordPress (`include vpsmanager/wordpress.conf`) keep their configuration, the rules would block WordPress itself; `Skipped WordPress sections of …` is printed for them. A WordPress which does not include `wordpress.conf` is not recognized, include the file in its host before running the command. `general.conf` also denies dot files with the default NGINX page, for hosts without the rules.

`include vpsmanager/scanners-php.conf;` follows right after `include vpsmanager/scanners.conf;` in every section without `auth_basic` of the server level; `Sections of … protected by a password serve all .php files.` is printed for the others. When a password is added to a section later, the next `monitor:install` removes the include from it.

New rules belong into `src/Resources/nginx/vpsmanager/scanners.conf` of this repository, never into the file on a server: `monitor:install` replaces the managed files on every run. After a change, test the rules in a local NGINX (both blocked and allowed paths), commit, `git pull` and `monitor:install` on the servers.

### fail2ban jails

| Jail | Ban | Ports | iptables chain |
| --- | --- | --- | --- |
| `vpsmanager-scanners` | 5 blocked requests in 10 minutes, banned for an hour | http, https | `f2b-vpsmanager-scanners` |
| `vpsmanager-http-auth` | 30 requests refused by `auth_basic` (wrong or missing password) in 10 minutes, banned for an hour | http, https | `f2b-vpsmanager-http-auth` |
| `vpsmanager-scanners-recidive` | 3 bans of the jails above in a day: a day, the next time 7 days, then 30 days | http, https (SSH stays reachable from a shared address) | `f2b-vpsm-recidive` |
| `vpsmanager-shared-1d`, `-7d`, `-30d` | addresses banned by the other servers, shared by the monitor (`monitor:collect`), in the jail of their level | http, https | `f2b-vpsmanager-shared-1d`… |
| `sshd` (default of fail2ban) | default of the distribution | ssh | `f2b-sshd` |

- `vpsmanager-http-auth` reads `/var/log/nginx/vpsmanager-auth.log`, written by `vpsmanager/monitor.conf` (it needs the access log part). Only refusals of NGINX itself with a password are logged (`$status:$upstream_status` is `401:` and the request has an `Authorization` header), `401` of the applications (API without a token) have the status of their upstream and never count. Requests without a password never count: a browser is refused once before it asks for the password and it fetches the web manifest without credentials on every page (22 refusals in 2 seconds banned the developer of `demo.korfs.sk`), a bot guessing passwords sends one with every request and is refused thousands of times (6 115 refusals in 10 minutes on `dev.trinityfinance.sk`).
- Servers with nftables (`banaction = nftables` of the distribution, e.g. wms) ban into the sets of `nft list table inet f2b-table` instead of iptables chains, `iptables -S f2b-…` prints nothing there.
- iptables chains are named `f2b-<name>` and may have 28 characters at most. The recidive jail therefore bans with `name=vpsm-recidive`; servers set up before this fix logged `chain name too long` into `/var/log/fail2ban.log` and their recidive bans were not blocked. `git pull` and `monitor:install` fix them.
- A chain is created at the first ban of its jail. `iptables -S f2b-sshd` of a jail without bans prints `chain … is incompatible, use 'nft' tool`: iptables-nft prints this also for a chain which does not exist, it is not an error.
- When fail2ban files change, `monitor:install` **restarts** fail2ban. A reload flushes the bans of a changed action and creates the chain only at the next ban; the start applies the bans of the database again with the current actions.
- `fail2ban.d/vpsmanager.conf` sets `dbpurgeage = 60d`. The default of Debian is one day, the database would forget the long bans and the previous bans of an address, which raise its next ban, and a restart would not apply them again.

### Levels of the bans

A scanner which comes back gets a longer ban each time, a single mistake (an employee, a shared address of a mobile operator) costs a day. Every level is shared with the other servers.

| Level | When | Ban on the server | Shared with the other servers |
| --- | --- | --- | --- |
| 0 | 5 blocked requests (or 30 refused passwords) in 10 minutes | 1 hour (`vpsmanager-scanners`, `vpsmanager-http-auth`) | no |
| 1 | 3 bans of level 0 in a day | 1 day (`vpsmanager-scanners-recidive`) | 1 day (`vpsmanager-shared-1d`) |
| 2 | level 1 again within 60 days | 7 days | 7 days (`vpsmanager-shared-7d`) |
| 3 | level 2 again within 60 days, and every next time | 30 days | 30 days (`vpsmanager-shared-30d`) |

- fail2ban raises the bans itself (`bantime = 1d`, `bantime.increment = true`, `bantime.multipliers = 1 7 30`, tested on fail2ban 0.11.2 and 1.0.2: 1×, 7×, 30×, 30×…). It counts the previous bans of the address in its database, after 60 days without a ban (`dbpurgeage`) the address starts again from a day.
- `monitor:collect` reports the level and the end of each ban once, the monitor shares the address with the highest level and until the latest end any server reported, repeated reports of one ban do not move its end. The other servers ban it in the jail of its level, so the ban expires by itself also without the monitor.
- `monitor:ip:allow <ip>` unbans the address, forgets its previous bans in the database of fail2ban and hides it in the monitor. `monitor:ip:deny <ip>` bans it by hand in the shared jail of its level and shares it, also an address hidden before.
- Never banned: localhost, all addresses of the server (`hostname -I`, the server calls its own websites, e.g. an API of one hosting from another one), private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`) and proxies trusted by NGINX (`set_real_ip_from` of any file in `/etc/nginx`, comments skipped). A router or a load balancer in front of the server sends all requests from its own address; its ban dropped all websites of auttia and optisia on 2026-10-04. No scanner of the internet comes from a private network.
- Search engines and AI crawlers are never banned either: Googlebot (also special crawlers), Bingbot, Applebot, DuckDuckBot, GPTBot, OAI-SearchBot, ChatGPT-User (links shared in ChatGPT), ClaudeBot and Perplexity. A real crawler follows links to blocked paths it finds on the web (Googlebot requested `/Config/admin.php` of `docs.crudadmin.com`), it still receives `403`, but its address is never banned. Scanners often send the user agent of Googlebot, so crawlers are recognized only by their published networks (`Fail2ban::CRAWLERS`, about 1 460 networks): `monitor:install` downloads the lists, a list which cannot be downloaded is taken from `src/Resources/fail2ban/crawlers.json` (refresh it with `php -r` and `downloadCrawlerNetworks()` before a release). fail2ban checks the list only for a line of its log, not for every request, and the firewall does not change, so the list costs nothing. `jail.d/vpsmanager-scanners.conf` keeps it once in `[DEFAULT]` (`vpsmanager_ignoreip`) for all its jails.
- Own addresses which must never be banned (office, home, CI) belong into `/etc/fail2ban/jail.d/vpsmanager-scanners.local`, which is never overwritten, then `fail2ban-client reload`:

  ```ini
  [vpsmanager-scanners]
  ignoreip = %(known/ignoreip)s 203.0.113.10

  [vpsmanager-http-auth]
  ignoreip = %(known/ignoreip)s 203.0.113.10

  [vpsmanager-scanners-recidive]
  ignoreip = %(known/ignoreip)s 203.0.113.10
  ```

- Debian 12 logs into journald only, so the default `sshd` jail does not find `/var/log/auth.log` and fail2ban does not start at all (`Have not found any log file for sshd jail`). When the file is missing, `monitor:install` installs `rsyslog`, which writes the classic log files again. `wamp_setup.sh` installs it on new servers.

### Logs

| Log | Content | Rotation |
| --- | --- | --- |
| `/var/log/nginx/vpsmanager-scanners.log` | blocked requests: `IP - - [time] "request" 403 size "referer" "agent" "host"` (format `vpsmanager_fail2ban`, the combined format with the host at the end) | NGINX logrotate of the distribution (daily, 14 days) |
| `/var/log/vpsmanager/access.log` | other requests: `IP [time] "host" "METHOD url" status size duration "referer" "agent" "content type" content-length` (format `vpsmanager_monitor`, older lines have no content type and length) | hourly by VPS Manager: daily and over 100 MB, compressed, deleted after 7 days |
| `/var/log/fail2ban.log` | bans and unbans of all jails | logrotate of the distribution |

The address starts every line, fail2ban and the commands rely on it.

The access log:

- does not log static files which exist (images, CSS, JS, fonts, video), they are most of the requests. A missing static file is rewritten to the application and logged, its `404` is useful for the analysis;
- logs the url as requested by the client (`$request_uri`), not the one rewritten to `/index.php` by `try_files`;
- masks query strings with secrets: a parameter name containing `token`, `code`, `pass`, `secret`, `key`, `hash`, `signature` or `auth` turns the query into `?[masked]` (e.g. `access_token` of a socialite pairing);
- never fills the disk: `/etc/cron.hourly/vpsmanager-monitor` runs logrotate with `/etc/vpsmanager/logrotate-monitor.conf` and its own state file every hour. The configuration is outside of `/etc/logrotate.d`, so the daily logrotate does not rotate it twice. At most about 100 MB of the current log and 7 compressed logs exist;
- needs the hosts to log: `access_log off;` of the server level would cancel it, so `monitor:install` comments it out (`# access_log off; (replaced by vpsmanager/monitor.conf)`) and `--remove` brings it back. `access_log off` of locations stays. WordPress hosts are logged too.

The access log holds addresses of visitors for a week, mention it in the privacy policy of the websites.

### Agent of the monitor: monitor:collect

`monitor:collect` sends everything the monitor (monitor.marekgogol.sk) knows about the server in one call every 5 minutes, and bans the addresses the monitor shares. It replaces the bash agent of the monitor (`/etc/server_monitor`) and the 3-hourly `monitor:sync`.

1. **Metrics** of the server (RAM, disk, load, CPU, network, ping): `src/Resources/monitor/metrics.sh`, the logic of the old bash agent, prints `key=value` lines. The counters of the previous run are in `/var/lib/vpsmanager/monitor-metrics.state`. Without ext4 the file system of `/` is measured.
2. **Requests of the hosts** by windows of 5 minutes from the access log and the log of the blocked requests: requests, blocked requests, `5xx` errors and the sum of their duration, for every host. A host is the name of its `server_name` without `www.` (`www.example.com` and `example.com` are one host), subdomains of a wildcard or a regular expression by their own name, hosts which no section names (scanners with a random Host header or an address) are one host `other`. Static files are not in the access log, so they are not counted. A window is sent 15 seconds after its end (NGINX writes the log every 5 seconds), the first run starts at the end of the logs and skips its incomplete window.
   - WebSockets (status `101`) are counted apart as `websockets`. NGINX logs a WebSocket only when it closes, with the whole connection as its duration (minutes, hours, e.g. Laravel Reverb `GET /app/{key}`), so it is never a request: not in the requests, the errors, the duration, the histogram nor the endpoints. `monitor:listen` shows them in the column `WS/min`.
   - A histogram of the durations goes with every window: requests under 100 ms, 250 ms, 500 ms, 1 s, 2.5 s, 5 s, 10 s and slower. Histograms of windows add up, so the monitor shows the median and the 90th percentile of any period next to the exact average.
   - Endpoints of every host: the method and the path without the query, numbers, uuids, hashes and tokens of the path replaced (`GET /blog/{id}`). Each with its requests, total and longest duration, `5xx` errors and the url of its slowest request (secrets of the query are masked by the access log). The 20 most requested endpoints and the 20 with the longest total duration are sent, the rest is one endpoint `(ostatné)`, so scanners of random paths do not grow the window. The monitor keeps them 6 hours by 5 minutes, then 7 days by hours, and shows the most requested and the slowest endpoints (by total duration) of all hosts above the table Hosty and of one host in its form.
3. **Bans** of the recidive jail which the monitor does not know yet, with their level and end. Every report counts in the monitor, so a ban is reported once.
4. **Active hosts**: the names of the `server_name` of the enabled sites (without `www.` and wildcards). The monitor adds the sites without requests and marks the other hosts of the server inactive, e.g. `xyz.example.com` tried by a bot and caught by `*.example.com`, or a removed site (filters Aktívne / Neaktívne of the table Hosty).
5. **Backups** which the monitor did not accept right after `backup:run` (`/var/lib/vpsmanager/monitor-backups.json`), see [Backups in the monitor](#backups-in-the-monitor). Results of `backup:maintenance` not accepted right after it (`/var/lib/vpsmanager/monitor-backup-checks.json`) are sent the same way.
6. **Shared bans** in the answer: the whole list in the first call, then the changes since the previous call. The server keeps the list and bans the new addresses in the jail of their level (`vpsmanager-shared-1d`, `-7d`, `-30d`), moves an address whose level changed and unbans those the monitor does not share any more, with `fail2ban-client set … banip|unbanip`. fail2ban is never reloaded or restarted.

- The monitor is optional. When it does not answer, the windows wait for the next run (an hour at most), nothing is banned nor unbanned and the jails of the server work as before. The shared bans last the days of their level, so they expire also when the monitor is gone.
- Own addresses, private networks, proxies and crawlers are never banned (the same list as `ignoreip`), the addresses of the recidive jail are not banned twice. Hiding an address in the monitor (or `monitor:ip:allow`) unbans it on all servers within 5 minutes.
- The url and the token are `monitor_url` and `monitor_token` of the configuration, without them `monitor:collect` sends nothing. The API is `/api/agent/*` of the monitor with `Authorization: Bearer <token>`. `monitor:install` offers the url and the token of the old bash agent (`/etc/server_monitor/monitor.sh`) when it replaces it.
- `monitor:install` checks the token by a call of the monitor, writes its job into `/etc/cron.d/vpsmanager` (every 5 minutes from a minute derived from the hostname, `--spread` waits up to 40 more seconds) and removes the old bash agent: its user `server_monitor` with its crontab, `/etc/server_monitor`, the setuid bit its installer set on `ping`, and `/etc/cron.d/vpsmanager-monitor-sync`. Then it runs `monitor:collect` once. Behind a router the shared jails live on the router.
- State between the runs: `/var/lib/vpsmanager/monitor-collect.json` (positions in the logs, unsent windows, reported and shared bans). A lock (`monitor-collect.lock`) never runs two of them at once.

```bash
sudo php vpsmanager monitor:collect --dry-run -v
sudo php vpsmanager monitor:collect
```

The monitor shows the hosts of all servers in the admin module Hosty with their windows (5 minutes for a day, then grouped into hours for 7 days by its hourly `app:compact-host-stats`) and charts of the requests on its dashboard.

### Live requests: monitor:listen

`monitor:listen` follows the access log and the log of the blocked requests and refreshes a table of the hosts every 2 seconds, until Ctrl+C:

| Column | Meaning |
| --- | --- |
| Req/min | requests of the last 60 seconds |
| Req/s | the same per second |
| Avg req/s | requests since the start of the command per second |
| Total | requests since the start |
| 5xx/min, Avg ms | errors and the average duration of the last 60 seconds |
| Blocked/min, Blocked | requests blocked by the rules against scanners |

Hosts are counted as by `monitor:collect`, `--all` shows the unknown hosts by their name instead of one row `other`. The first table already holds the last minute (the end of the logs is read at the start). NGINX writes the log every 5 seconds, so the numbers come in steps.

```bash
sudo php vpsmanager monitor:listen
sudo php vpsmanager monitor:listen --host=shop --interval=5
```

### Servers behind a router

A server without a public address behind a router or a load balancer (`nginx_is_proxied`, e.g. auttia: router `ar1`, server `as1`) gets every connection from the router. Only NGINX of the server knows the visitor (`proxy_protocol`), the router does not see the requested path (HTTPS passes through it encrypted). A ban in the firewall of the server would drop the router and all websites, it happened on 2026-10-04. Therefore the server finds the scanners and the router bans them:

```text
scanner ─▶ router: iptables (fail2ban of the router) ─▶ server: NGINX, /.env → 403
                ▲                                              │ syslog UDP 514, sent by NGINX itself
                └── /var/log/vpsmanager/scanners.log ◀── rsyslog of the router
```

- `monitor:install` on the server manages the router over SSH, the router needs no VPS Manager and no own scripts. `monitor:ip:list`, `monitor:ip:allow`, `monitor:ip:deny`, `monitor:collect` and `monitor:report` of the server read, ban and unban on the router too (jails `router <address>: …`).
- The server: `conf.d/vpsmanager-realip.conf` sets the real address for the whole `http` context (also the default server without `general.conf`), `vpsmanager/router-scanners.conf` and `router-auth.conf` send the blocked and refused requests to syslog of the router, the local logs stay. The server has no jails `vpsmanager-*`, only its own `sshd` (SSH comes through DNAT of the router with the real address).
- The router (Alpine): `rsyslog` replaces `syslogd` of BusyBox (system logs stay in `/var/log/messages`), `/etc/rsyslog.d/vpsmanager.conf` listens on the internal address only and accepts the internal network only, `/etc/logrotate.d/vpsmanager` keeps a week, the jails are the same as on other servers. Lines end with the address of the server which sent them.
- Setup of a new server behind a router: the configuration of the server gets the list of SSH destinations of its routers (`monitor_routers`, default `ssh://root@<default gateway>`; `monitor_router` with one destination works too), root of the server gets SSH access to every router limited to the internal network:

  ```bash
  # src/config.php of the server
  'nginx_is_proxied' => true,
  'monitor_routers' => [
      'ssh://root@192.168.1.1:1000',
      // 'ssh://root@192.168.1.2:1000', more routers in front of the same server
  ],

  # /root/.ssh/authorized_keys of the router: the key of root of the server
  from="192.168.1.0/24" ssh-rsa AAAA… root@server
  ```

- Without the router (no SSH access, unknown address) `monitor:install` stops before any change.
- Several servers behind one router share its jails: a scanner found by one of them is banned for all. A server behind several routers (e.g. two load balancers) sends every blocked request to all of them, each router bans in its own firewall, `monitor:ip:list` shows the jails of every router (`router 192.168.1.1: …`).

### Files on the server

| File | Owner |
| --- | --- |
| `/etc/nginx/vpsmanager/scanners.conf`, `scanners-php.conf`, `scanners.html`, `monitor.conf` | managed, replaced by `monitor:install` |
| `/etc/nginx/conf.d/vpsmanager-scanners.conf`, `vpsmanager-monitor.conf` | managed (log formats and maps of the `http` context) |
| `/etc/nginx/vpsmanager/general.conf`, `wordpress.conf`, other files | yours, copied only when missing, never replaced |
| `/etc/nginx/sites-available/*` | yours, the command only adds or removes `include vpsmanager/scanners.conf;`, `include vpsmanager/scanners-php.conf;`, `include vpsmanager/monitor.conf;` and comments out `access_log off;` |
| `/etc/fail2ban/filter.d/vpsmanager-scanners.conf`, `vpsmanager-scanners-recidive.conf`, `vpsmanager-http-auth.conf`, `jail.d/vpsmanager-scanners.conf`, `fail2ban.d/vpsmanager.conf` | managed |
| `/etc/fail2ban/jail.d/vpsmanager-scanners.local` | yours (own addresses never banned) |
| `/etc/vpsmanager/logrotate-monitor.conf`, `/etc/cron.hourly/vpsmanager-monitor` | managed |
| `/etc/cron.d/vpsmanager` | managed (jobs of the monitor and the backups) |
| `/var/lib/vpsmanager/monitor-collect.json`, `monitor-metrics.state`, `monitor-collect.lock` | state of `monitor:collect` |
| `/var/lib/vpsmanager/monitor-backups.json` | backups not yet accepted by the monitor |
| `/var/lib/vpsmanager/monitor-backup-checks.json` | results of `backup:maintenance` not yet accepted by the monitor |
| `/etc/nginx/vpsmanager/router-scanners.conf`, `router-auth.conf`, `/etc/nginx/conf.d/vpsmanager-realip.conf` | generated for the server (a comment only when it is not behind a router) |
| Router: `/etc/rsyslog.d/vpsmanager.conf`, `/etc/logrotate.d/vpsmanager`, fail2ban files as above | managed over SSH by `monitor:install` of the server behind it |

### Everyday operations

```bash
# banned addresses and their blocked requests
sudo php vpsmanager monitor:ip:list
grep "^203.0.113.10 " /var/log/nginx/vpsmanager-scanners.log

# unban on all servers, e.g. an office behind a shared address
sudo php vpsmanager monitor:ip:allow 203.0.113.10

# ban by hand on all servers for 7 days
sudo php vpsmanager monitor:ip:deny 203.0.113.11 --days=7

# live requests of the hosts
sudo php vpsmanager monitor:listen

# which websites and paths are scanned most
awk -F'"' '{print $(NF-1)}' /var/log/nginx/vpsmanager-scanners.log | sort | uniq -c | sort -rn
awk '{print $7}' /var/log/nginx/vpsmanager-scanners.log | sed 's/?.*//' | sort | uniq -c | sort -rn | head -30

# bans of the last days and the state of the firewall
grep -E "\] (Ban|Unban) " /var/log/fail2ban.log | tail -50
iptables -S f2b-vpsm-recidive
iptables -L INPUT -n --line-numbers
```

`monitor:ip:list` prints the jails with the number of banned addresses and a table of the bans. The numbers of a jail and of REJECT rules in its iptables chain must be equal; when a jail has bans and its chain is missing, check `ERROR` lines of `/var/log/fail2ban.log`.

### Analysis by AI

`monitor:report` summarizes the access log of the last `--hours` (24 by default, the log keeps a week):

- requests by host and status;
- addresses with failed requests which are not banned (addresses of the server and localhost are skipped), with their peak of requests per minute, number of hosts and failed paths;
- failed paths with the number of addresses, candidates for new rules of `scanners.conf`;
- the busiest addresses, banned ones marked;
- user agents of failed requests.

```bash
sudo php vpsmanager monitor:report --hours=168 --limit=50 --json > report.json
```

An analysis by AI should look for: paths requested by many different addresses which no application of the server serves (new rule for `scanners.conf`), addresses with many failed requests over several hosts (scanners which the rules do not catch yet), very high peaks per minute (crawlers or brute force), and user agents of tools (`python-requests`, `Go-http-client`, `curl`, empty). Before adding a rule, check that no application serves the path: a rule must never block real users, and uploads under `/uploads/{table}/{field}/` must stay downloadable.

### Rules for working on a server (also for AI agents)

- Run `--dry-run` first and read what would change.
- Never edit managed files on a server, they are overwritten. Change them in this repository.
- Test from the server itself, the address of the tester is not banned then: `curl -sk --resolve api.example.com:443:127.0.0.1 https://api.example.com/.env` must print the block page with `403`, `/admin` of the same host its usual status.
- Testing bans: use a documentation address, e.g. `fail2ban-client set sshd banip 203.0.113.250` and `monitor:ip:allow 203.0.113.250 --local`. Never ban real addresses for a test.
- Do not enable or start `nftables.service`: its start loads `/etc/nftables.conf` and flushes the whole ruleset, the bans of fail2ban included. The `nft` command itself is safe for reading (`nft list chain ip filter INPUT`).
- `iptables-legacy` commands load empty legacy tables, then iptables warns `iptables-legacy tables present`; it is harmless and disappears after a reboot.
- After `monitor:install` check: the second run reports `already up to date`, websites answer as before, blocked paths answer `403`, jails and iptables chains have the same numbers of bans.
---

## Chroot environments

A chrooted hosting user can log in over SSH/SFTP but is locked inside `/var/www/{domain}`. The user sees their web data as `/data` and has a small set of tools: bash, coreutils, nano, git, ssh, zip/unzip, wget, openssl, php (all installed versions), composer, node/npm/npx/pm2, gcc/make.

```bash
sudo php vpsmanager chroot:create [domain]   # create or refresh the chroot of one hosting
sudo php vpsmanager chroot:update            # refresh all existing chroots (e.g. after PHP/node upgrades)
sudo php vpsmanager chroot:remove [domain]   # turn a chrooted hosting back into a normal one
```

**`chroot:create`** asks for the PHP CLI version used inside the jail, then:

1. Sets `/var/www/{domain}` to `root:root 755`, as sshd requires. Adds the user to the `vpsmanager_chroot_user` group and changes their home to `/data`.
2. If the hosting has an old flat layout without `data/`, moves all existing files into `data/`.
3. Creates `.hushlogin`, `tmp` (700, owned by the user), `proc`, device nodes (`/dev/null`, `tty`, `random`, `urandom`), `usr/include`, `usr/lib/x86_64-linux-gnu` and a writable `usr/local`.
4. Copies the allowed binaries into the jail, together with their shared libraries (resolved with `ldd`). Also copies terminfo, CA certificates, timezones, DNS resolving (`resolv.conf`, `libnss_dns`), filtered `/etc/passwd` and `/etc/group`, all installed PHP versions with their `cli` configs and extensions, composer, and NodeJS/npm. The chosen PHP version becomes `/usr/bin/php`, and `/proc` is bind-mounted.
5. The first time it runs, it appends this to `/etc/ssh/sshd_config`, switches `Subsystem sftp` to `internal-sftp`, installs a login banner and restarts ssh:

   ```
   Match Group vpsmanager_chroot_user
       ChrootDirectory /var/www/%u
       AuthorizedKeysFile /var/www/%u/data/.ssh/authorized_keys
       Banner /etc/ssh/vpsmanager_banner.txt
   ```

**`chroot:update`** goes through every directory in `www_path` that is a chroot (it has `etc/passwd`, `data` and `lib`) and runs the create step again.

**`chroot:remove`** unmounts `proc` and deletes `bin`, `dev`, `etc`, `lib`, `lib64`, `proc`, `tmp` and `usr` from the user directory, keeping `data`. It then restores `{user}:www-data 710` permissions, removes the user from the chroot group, sets their home back to the data directory and deletes `.hushlogin`.

---

## MySQL databases

These commands work on any valid database name (`[0-9a-zA-Z$_]+`) or domain. A domain is converted to a database name (`example.com` → `example_com`). The database and the user always have the same name. The CLI connects to `localhost` as `mysql_user` / `mysql_pass`.

```bash
sudo php vpsmanager mysql:create [name]   # CREATE DATABASE + CREATE USER name@mysql_host + GRANT ALL; prints the password
sudo php vpsmanager mysql:reset  [name]   # ALTER USER with a new random password; prints it
sudo php vpsmanager mysql:remove [name]   # DROP DATABASE + DROP USER IF EXISTS name@mysql_host
```

`name` can also be passed as `--name`. `mysql:reset` fails if the database does not exist. `mysql:remove` does nothing if the database does not exist.

---

## Backups

VPS Manager backs up the databases, the websites and the server directories into a [restic](https://restic.net) repository, on an SFTP server (e.g. a Hetzner Storage Box) or in a local directory (also a mounted disk).

- Each database, each website and the directories are their own snapshots, a failure of one does not stop the others
- Only changed data is stored: restic splits the files into chunks and stores every chunk once, compressed. A daily backup of an unchanged website takes almost no space, so many versions can be kept
- The repository is encrypted on the server, the storage sees only encrypted chunks
- A backup is written whole or not at all: a failed `mysqldump` creates no snapshot
- Nothing is written on the disk of the server, the dumps are streamed into restic
- Old backups are removed by the [retention](#retention), the repository is checked every week
- Email notifications when an error occurs, and the [monitor](#backups-in-the-monitor) checks that everything is backed up each day

### Backup setup

```bash
sudo php vpsmanager backup:setup
```

The command asks for every [backup key](#backup-keys-backupsetup) and then:

1. **Installs restic** when it is missing or older than 0.17: the pinned release from GitHub into `/usr/local/bin/restic`, verified by its SHA256. The packages of Debian 12 (0.14) and Ubuntu 22.04 (0.12) are too old, `--stdin-from-command` comes with 0.17.
2. For an SFTP repository, **generates the SSH key** `backup_sftp_key` when it does not exist and prints its public key. Add it into `.ssh/authorized_keys` of the user on the SFTP server, then press enter. On a Storage Box sub-account, the file is `.ssh/authorized_keys` in the directory of the sub-account (from the main account: `{directory of the sub-account}/.ssh/authorized_keys`). Use port 23, keys of this file are accepted there.
3. **Connects to the repository** with the password of the server (`backup_password`, generated on the first setup):
   - the repository does not exist: it is created (`restic init`),
   - the password opens it: nothing changes,
   - the repository exists with other passwords (e.g. a reinstalled server): you type a password which opens it, e.g. the recovery password, and the password of the server is added into it.
4. Asks for the **recovery password** when the repository has none, otherwise offers to add another one, see below.
5. **Deletes the old tar.gz backups** of the previous versions in `{backup_path}/local` after a confirmation and removes the obsolete keys (`backup_path`, `backup_www_max_limit`, `remote_*`) from the configuration.
6. Writes `/etc/logrotate.d/vpsmanager-backup` and the jobs of the backups into `/etc/cron.d/vpsmanager` (see [Crontab](#crontab)).

### Recovery password

A repository can be opened by more passwords. Every repository has two:

- **the password of the server** (`backup_password` in `src/config.php`), random, used by the cron jobs,
- **your recovery password**, required by `backup:setup` while the repository has none. A new one is typed twice (it is not saved anywhere to catch a typo), one which opens the repository already once. When the repository has a recovery password, `backup:setup` only offers to add another one (`y/N`). It is never saved on the server.

Keep the recovery password in your password manager. **Without a password the backups cannot be read by anybody, nor restored.** With one recovery password for all servers you open the repository of any server, also when the server is lost.

### Restore without the server

From any computer with restic (`brew install restic` on a Mac) and access to the storage, e.g. the main account of a Storage Box, which sees the directories of all sub-accounts:

```bash
restic -r sftp:u123456@u123456.your-storagebox.de:backups/ms/restic snapshots
restic -r sftp:u123456@u123456.your-storagebox.de:backups/ms/restic dump latest /databases/shop.sql > shop.sql
restic -r sftp:u123456@u123456.your-storagebox.de:backups/ms/restic restore latest --tag www --path /var/www/example.com/data --target ./restore
```

restic asks for the password, type the recovery password. Port 22 of a Storage Box needs the key in its other format, `ssh -p 23` works with `.ssh/authorized_keys`, set it with `-o sftp.command="ssh -p 23 u123456@u123456.your-storagebox.de -s sftp"`.

### Run backup

```bash
sudo php vpsmanager backup:run                    # back up everything
sudo php vpsmanager backup:run --databases        # back up only databases
sudo php vpsmanager backup:run --databases --dirs # back up databases and custom directories
sudo php vpsmanager backup:run --www              # back up only web directories
```

Before it starts, the command checks that `backup:setup` has been run, that restic 0.17 or newer and, with `backup_databases`, `mysqldump` are installed. **A server with the old configuration (tar.gz backups) stops here** with an error in the log and an email, until `backup:setup` is run. A run then does the following:

1. **Checks the space and the repository.** At least 2000 MB must be free in a local repository, or in `/root` for the cache of restic. Stale locks of a crashed run are removed (`restic unlock`), the repository must open.
2. **Databases**, when `backup_databases` is on (otherwise they are skipped with a note). Every database except `information_schema` and `performance_schema` is dumped with `mysqldump --single-transaction --quick --routines --events --triggers` straight into restic (`--stdin-from-command`), one snapshot of `/databases/{db}.sql` each, tagged `databases`. The MySQL credentials go through a temporary option file, not through the command line. A failed dump is reported and creates no snapshot.
3. **Directories.** All entries of `backup_directories` are one snapshot tagged `dirs`. Their `--exclude=` patterns are respected, for example `/etc/mysql --exclude="*/debian.cnf"`. A missing directory is reported.
4. **WWW.** Each subdirectory of `backup_www_path` is one snapshot tagged `www`. For the new layout only the `data/` folder is backed up. Always excluded:
   - `node_modules`, `vendor`, `cache` directories and `laravel.log` anywhere in the project
   - home directory clutter: `.config`, `.cache`, `.local`, `.npm`, `.pm2`, `.nano`, `.gnupg`, `.bash_history`, `.selected_editor`
   - everything listed in `.backups_ignore` (see below)
5. **Retention.** `restic forget` of the backed up types, see [Retention](#retention). The data of the forgotten snapshots is removed by `backup:maintenance`.
6. **Notifications.** If any error occurred and `email_notifications` is on, one email with all errors is sent.
7. A summary line (types, duration) is appended to `/var/log/vpsmanager/backup.log`. Errors are logged there too.
8. **Monitor.** With the monitor installed (`monitor:install`), the backed up databases, directories and websites are sent to it, see below.

restic and `mysqldump` run under `nice -n 15 ionice -c2 -n7` with `GOGC=25`, to keep the load and the memory low on a live server. restic also gets the soft memory limit `GOMEMLIMIT` of a quarter of the RAM, but at most 60 % of the available memory (`MemAvailable`, at least 256 MiB, e.g. `978MiB` on 4 GB, `443MiB` on ms with a full swap, a `GOMEMLIMIT` of the environment is kept): near it Go collects the garbage more often, the limit is soft and does not stop restic. When the kernel kills restic (SIGKILL, mostly the OOM killer), the error says so instead of `unknown error`. The first backup of a website uploads all its data, the next ones only the changes.

### List backups

```bash
sudo php vpsmanager backup:list                       # the latest backup of each database, website and the directories
sudo php vpsmanager backup:list --type=databases      # only databases (www, dirs)
sudo php vpsmanager backup:list --name=shop_sk        # all backups of one database or website with their IDs
```

The list ends with the size of the repository.

### Restore

The restore never writes over the live data, it restores into `/root/restore` (readable by root only) or the given target, which must not exist or be empty.

```bash
sudo php vpsmanager backup:restore databases shop_sk                          # /root/restore/databases/shop_sk-2026-11-15_12-00.sql
sudo php vpsmanager backup:restore databases shop_sk --database=shop_sk_old   # into a new database, which must not exist
sudo php vpsmanager backup:restore www example.com                            # /root/restore/www/example.com-2026-11-15_04-00/var/www/example.com/data
sudo php vpsmanager backup:restore dirs /etc/nginx                            # only /etc/nginx of the directories
sudo php vpsmanager backup:restore www example.com --snapshot=1a2b3c4d        # an older backup, its ID from backup:list --name
```

Files keep their original paths under the target. Move what you need into place yourself.

### Maintenance

```bash
sudo php vpsmanager backup:maintenance
```

Removes the unused data of the forgotten snapshots (`restic prune`) and checks the repository with one twentieth of its data (`restic check --read-data-subset=N/20`). N follows the count of weeks since 1970, so a weekly maintenance reads every chunk of the repository in any 20 weeks in a row. It waits for a running backup, prune needs the repository alone. A failed prune is followed by `restic unlock`, so the lock of a killed prune (e.g. out of memory) does not fail the check. Errors are logged and sent by email. `backup:setup` adds it to `/etc/cron.d/vpsmanager` on Sundays at 5 AM.

The result is sent to the monitor **also when it succeeded** (`POST /api/agent/backup-checks`: status, errors, the checked part, the end). When the monitor does not answer, it waits in `/var/lib/vpsmanager/monitor-backup-checks.json` for the next `monitor:collect`. The monitor alerts a failed check and a server without a successful check, see [Backups in the monitor](#backups-in-the-monitor), so damaged backups are found by the weekly check and not by a restore a year later, even without the email notifications.

### restic commands

Any restic command with the repository and the password of the backups, put `--` before the options of restic:

```bash
sudo php vpsmanager backup:restic snapshots
sudo php vpsmanager backup:restic -- snapshots --tag www --latest 3
sudo php vpsmanager backup:restic -- stats --mode raw-data
```

### Backups in the monitor

At the end of every `backup:run` the server sends the monitor (`POST /api/agent/backups`) the name of the run (`Y-m-d_H-00-00` in the `Europe/Bratislava` timezone, runs within the same hour share it), and for each type its end and the databases, directories and users of the websites which were backed up. A failed one is not sent. When the monitor does not answer, they wait in `/var/lib/vpsmanager/monitor-backups.json` for the next `monitor:collect`.

- **Zálohy**: one row of each run with the end of the backup of the databases, the websites and the directories, the users of the backup under it. `backup:run --databases` and `backup:run --www` in one hour fill one row.
- **Kontroly záloh**: one row of each `backup:maintenance` with its result, the checked part of the data and its errors. The metric `backup_check_missing_hours` is the count of hours since the last successful check (a server which never reported a check is not checked), `backup_check_failed` is `1` when the last check failed, with its error in the detail. Alerts, e.g. `backup_check_missing_hours > 192` (8 days) and `backup_check_failed > 0`, are created in the administration of the monitor.
- **Sledované zálohy**: every user, database and directory backed up at least once, with its last backup. The metric `backup_missing_hours` of the server is the age of the oldest of them in hours, an alert (e.g. `backup_missing_hours > 48`) sends an email. The monitor checks all alerts every 5 minutes (`app:check-alerts`) and sends one summary email of all servers when the alerts change, without a change it repeats it after 12 hours. A removed website or database stops being checked once it is unpublished there.

### Retention

Every database, every website and the directories have their own history (`restic forget --group-by host,paths`):

- **Databases** (`backup_keep_databases`): every backup from the last day, then the newest backup of each of the last 7 days, 4 weeks and 6 months.
- **Websites and directories** (`backup_keep_data`): the newest backup of each of the last 7 days, 4 weeks and 3 months.

The periods count from the newest backup, so backups which stopped running are never all removed. A removed website or database keeps its last backups, remove them with `backup:restic -- forget --path ... --prune`.

### Excluding files from the www backup: `.backups_ignore`

To exclude folders, subdomains or files from the www backup, create a `.backups_ignore` file in the web data root of the domain:

- new layout: `/var/www/example.com/data/.backups_ignore`
- old layout without `data/`: `/var/www/example.com/.backups_ignore`

Put one path per line, relative to that directory. Empty lines and lines starting with `#` are ignored. Directories are excluded together with all their contents. Patterns of restic (`*`) work too.

```
# big subdomain that has its own backup
sub/subdomain1
web/my-exclude-folder
web/storage/app/huge.zip
```

### Crontab

All jobs of VPS Manager are in one file, **`/etc/cron.d/vpsmanager`**, generated from the configuration by `backup:setup`, `monitor:install` and `cron:write`. Each of them rewrites it whole, with the jobs of the backups (when they are configured and `crontab_add` is on) and of the monitor (`monitor_collect`), so manual changes are overwritten. On ms with the databases every 6 hours and the minute 29:

```
# Jobs of VPS Manager, managed by backup:setup, monitor:install and cron:write, changes are overwritten.

# Sends the metrics of the server, the requests of its hosts and its bans to the monitor every 5 minutes and
# bans the addresses shared by the monitor. The minute is derived from the hostname (monitor:install).
0-59/5 * * * * root '/usr/bin/php8.5' '/root/vpsmanager/vpsmanager' monitor:collect --spread > /dev/null 2>&1

# Backups into the restic repository: everything daily, the databases more often, the maintenance on Sundays
# (backup:setup). The minute is derived from the name of the server (backup_cron_minute).
29 4 * * * root '/usr/bin/php8.5' '/root/vpsmanager/vpsmanager' backup:run > /dev/null 2>&1
29 0,6,12,18 * * * root '/usr/bin/php8.5' '/root/vpsmanager/vpsmanager' backup:run --databases > /dev/null 2>&1
29 5 * * 0 root '/usr/bin/php8.5' '/root/vpsmanager/vpsmanager' backup:maintenance > /dev/null 2>&1
```

- All backup jobs start at `backup_cron_minute`, derived from the name of the server (0-59), so ten servers on one Storage Box do not start at once. The monitor spreads `monitor:collect` the same way.
- The databases are backed up every `backup_databases_interval` hours, except at 4 AM, when the daily backup saves them.
- `php vpsmanager cron:write` rewrites the file from the configuration (`--dry-run` prints it), e.g. after an update or a change of `backup_cron_minute`.
- The output goes nowhere, the results are in `/var/log/vpsmanager/backup.log` and errors are sent by email.
- Writing the file removes the old ones: `/etc/cron.d/vpsmanager-monitor-collect` (its state is kept as `monitor_collect`) and the lines of `backup:run` and `backup:maintenance` in the crontab of root.

`backup:run` holds the lock `/var/lib/vpsmanager/backup.lock` until its end: a second run started meanwhile ends at once, `backup:maintenance`, `swap:refresh` and `setup:run` (stunnel) wait for its end. `backup:maintenance` holds the same lock and `/var/lib/vpsmanager/backup-maintenance.lock`, a `backup:run` started during the maintenance waits for its end instead of skipping.

### Test the repository

Connects to the repository with the password of the server and prints the count of the snapshots.

```bash
sudo php vpsmanager backup:test
```

### Test email notifications

This command tests the SMTP configuration. A test email is sent to `email_receiver`. If it fails, the SMTP error is printed and the command exits with failure.

```bash
sudo php vpsmanager backup:test-mail
```

---

## Server settings

`setup:run` sets the recommended settings of a server with the web, PHP (Octane) and MySQL together. It reads the server and prints a table of the settings, nothing is changed without `--execute`, which applies only what differs. A second run on a set server changes nothing.

```bash
sudo php vpsmanager setup:run                         # only the table, nothing is changed
sudo php vpsmanager setup:run --execute               # asks once, the risky steps ask again
sudo php vpsmanager setup:run --only=swap,swappiness  # only the table of the given settings
sudo php vpsmanager setup:run --execute --yes         # no questions, the risky steps included
```

```
+--------------+---------------------------+---------------------------+----------------------------------------------+
| Setting      | Current                   | Recommended               | Action                                       |
+--------------+---------------------------+---------------------------+----------------------------------------------+
| swap         | 2.0 GB (1.4 GB used)      | 2.0 GB                    | up to date                                   |
| swappiness   | 60                        | 10                        | write /etc/sysctl.d/60-vpsmanager.conf, …    |
| mysql        | 1024 MB, ps=ON            | 512 MB, ps=OFF            | write zz-vpsmanager.cnf, comment out …       |
| ssh          | password yes, root yes    | password no, root …       | write 00-vpsmanager.conf, restart ssh        |
+--------------+---------------------------+---------------------------+----------------------------------------------+
```

Why: on a server with 2 GB of RAM, a buffer pool of 1 GB, `performance_schema`, two Octane servers and the default `vm.swappiness=60` moved the active data (the buffer pool, PHP workers) into the swap. Every short peak (e.g. `monitor:collect`) then stalled the requests for 5-25 s and the OOM killer ended MySQL. Linux never empties the swap by itself, the fix is memory settings under which the active data fit into RAM.

Every changed file is copied first to `/var/backups/vpsmanager/YYYYmmdd-HHMMSS/<its path>` (one directory of each run, readable by root only), the configuration directories stay clean. A run is undone by `cp -a /var/backups/vpsmanager/<run>/. /` and a restart of the changed services. Files written by the command start with `Managed by VPS Manager (setup:run)`. A new setting is a new subclass of `Helpers/Settings/Setting` (`key()`, `current()`, `recommended()`, `plan()`, `apply()`, `isRisky()`) registered in `SetupRunCommand::settings()`.

RAM is the nominal size: `MemTotal` rounded up to 512 MB, a server with 2 GB has `MemTotal` of about 1.9 GB.

| Setting | Recommended | How |
| --- | --- | --- |
| `swap` | RAM < 2 GB: 2 × RAM, 2-8 GB: 1 × RAM, 8-64 GB: 0.5 × RAM (4 GB at least), over 64 GB: 4 GB. At most 10 % of the disk and 20 % of the disk stays free, less than 1 GB is no swap. A swap differing by less than 25 % is kept. | Only a swap file: `swapoff` (only when `MemAvailable` holds the used swap + 256 MB, otherwise a second file `/swapfile2` adds the missing size), `fallocate` (`dd` on btrfs, xfs or when it fails), `chmod 600`, `mkswap`, `swapon`, one line in `/etc/fstab`. Swap partitions are never changed. |
| `swappiness` | `vm.swappiness = 10`: the kernel frees the cache of the files rather than moving the memory of processes into the swap. 0 leads to the OOM killer sooner. | `/etc/sysctl.d/60-vpsmanager.conf`, applied at once by `sysctl -p`. `vm.swappiness` in `/etc/sysctl.conf` and other files of `/etc/sysctl.d` is commented out. |
| `journald` | the journal takes at most 200 MB in files of 32 MB | `/etc/systemd/journald.conf.d/60-vpsmanager.conf` (wins over `journald.conf`), restart of journald, `journalctl --rotate` and `--vacuum-size`. With files of 200 MB journald cannot keep `SystemMaxUse` (qualit had 520 MB with 300M). Skipped without systemd. |
| `laravel-logs` | `storage/logs/*.log` of `data/web` and `data/sub/*` of every hosting rotate monthly (or above 1 GB), 12 kept, compressed | `/etc/logrotate.d/vpsmanager-laravel`, a block with `su <owner> <group>` for each directory (logrotate refuses directories writable by another user), `copytruncate`. Daily logs `laravel-YYYY-MM-DD.log` are skipped. Checked by `logrotate -d`. A big log which needs more free disk for its first rotation is reported. |
| `php-fpm` | `pm.max_requests = 500` in every pool, `pm = ondemand` with `pm.process_idle_timeout = 10s` for pools with `pm.max_children` up to 5, the pool `www` of a version off when no NGINX host uses its socket | Pools are changed with a backup, `www.conf` is moved into the backups of the run (only when the version has other pools), `php-fpm<version> -t`, graceful reload (systemd, or `USR2` to the master), the turned off pools must have no processes then. Reported when `pm.max_children` × the average process exceeds 60 % of RAM. New pools of `hosting:create` have these values already. |
| `mysql` | `innodb_buffer_pool_size`: RAM ≤ 2 GB: 25 %, ≤ 4 GB: 20 % (30 % left no room for restic prune on ms), ≤ 16 GB: 40 %, more: 50 %; a database server without NGINX and PHP-FPM (e.g. adb1, sdb1): ≤ 4 GB: 60 %, ≤ 16 GB: 70 %, more: 75 %; at most 1.5 × the InnoDB data and indexes, 128 MB at least, a multiple of chunk × instances (1 instance below 1 GB, 1 per GB up to 8). `performance_schema = OFF` up to 4 GB of RAM (it takes 200-400 MB). Fixed options of all servers: `innodb_ft_min_token_size = 2` and `innodb_ft_enable_stopword = OFF` (fulltext finds words of 2 characters), `table_open_cache = 4000` (more is cut by `open_files_limit` of systemd anyway), `innodb_redo_log_capacity = 512M` (MySQL ≥ 8.0.30, replaces `innodb_log_file_size`), `innodb_flush_method = O_DIRECT` (MySQL < 8.4, the default since 8.4: data are not cached twice), `skip_name_resolve = ON` only when every user is defined by an address and no application user is `@localhost` (a database server of the LAN, no DNS lookup of every connection; a client over TCP from `127.0.0.1`, e.g. Laravel, matches `user@localhost` only by the resolved name), `log_error_verbosity = 2` (warnings stay in the log), `disable_log_bin` (not on a server which replicates) and `bind_address = 127.0.0.1` with `mysqlx_bind_address = 127.0.0.1` when no user may connect from another host (packages of MySQL listen on all addresses, ports 3306 and 33060 were open to the internet). | `/etc/mysql/mysql.conf.d/zz-vpsmanager.cnf` (read as the last one), the same options in the other option files of the `[mysqld]` sections are commented out (e.g. `innodb_buffer_pool_size=1G` after `!includedir` of `/etc/mysql/mysql.cnf`, which would win). `mysqld --validate-config` checks the files, an error puts them back. The buffer pool is resized online (`SET GLOBAL`) when the running chunk × instances allow it, `performance_schema` and other sizes need a restart, which asks (default no) or takes effect with the next restart. Dynamic fixed options are set online (`SET GLOBAL`), `innodb_ft_min_token_size` and `disable_log_bin` need a restart. `innodb_log_file_size`, `innodb_log_files_in_group`, `log_bin`, `binlog_expire_logs_seconds` and `replica_parallel_workers` of the other files are commented out (the binary log and the replication options stay on a server which replicates). The old binary logs of the data directory are removed once the server writes none (`PURGE BINARY LOGS` does not work then, qualit kept 1.6 GB). Reported: `max_connections` reached, `telescope_entries` over 256 MB. A change of the fulltext options reports the tables whose FULLTEXT indexes need a rebuild. |
| `stunnel` | tunnels of the client mode (e.g. the CIFS mount of the backup storage through `//localhost`) accept on `127.0.0.1` only, `debug = warning`, a `pid` file | `/etc/stunnel/*.conf`: `accept = 445` listens on all addresses, SMB scanners of the internet connect through it to the remote storage and each connection writes 5 lines into the log. Tunnels of the server mode are not changed. Without a `pid` file the init script cannot stop stunnel, so the old process is stopped by its ports and stunnel is started again, not during `backup:run`. |
| `nginx-default` | the default server refuses TLS of the names no website knows (`ssl_reject_handshake on`), NGINX older than 1.19.4 keeps the snakeoil certificate | `sites-available/default` gets `listen 443 ssl default_server` with `ssl_reject_handshake on` instead of `include snippets/snakeoil.conf`, `nginx -t`, reload, an unknown name must get no certificate. A DNS wildcard (`*.kampo.sk`) or the address of the server over HTTPS ends with a failed connection instead of a warning of the self-signed certificate `CN=<hostname>`, scanners do not learn the name of the server. HTTP of the unknown names is unchanged. `install` does the same without a question. |
| `apt-keys` | no expired signing key of the APT repositories | Keys of `signed-by` of the sources (also `Signed-By` of `.sources`), `/etc/apt/trusted.gpg.d` and `/etc/apt/trusted.gpg`. A key is copied to the server once and its copy expires while the vendor extends the same key; the package which would bring it (`mysql-apt-config`, `debsuryorg-archive-keyring`) lives in the refused repository, so `unattended-upgrades` silently stops updating MySQL or PHP (in 2026 the servers missed a year of MySQL). Known keys (MySQL, Sury) are downloaded from their vendors and replaced only with the same fingerprint, then `apt-get update` must have no key errors. Other expired keys and a release without support (e.g. Ubuntu 18.04) are reported. |
| `reboot` | not required | Only reported: the server waits for a reboot after updates (`/var/run/reboot-required`) and its packages. Never rebooted by the command. |
| `ssh` | `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin prohibit-password` (`no` and `forced-commands-only` are kept) | `/etc/ssh/sshd_config.d/00-vpsmanager.conf`: sshd takes the first value, so it wins over `50-cloud-init.conf`. `sshd_config` gets only the missing `Include`. Asks always (default no). Stops unless `/root/.ssh/authorized_keys` has a key and this session logged in by a key (`SSH_CONNECTION` or `who -m`, `Accepted publickey` in the journal or `/var/log/auth.log`). Checks `sshd -T` before the restart (an error puts the files back), restarts by `SSH::restart()` (`sshd -t` first). Open a new login in another window before you log out. |

### Swap refresh by hand

Linux never empties the swap by itself, pages come back into RAM only when a process needs them. A full but quiet swap does no harm: it mostly holds memory nobody uses. A server which reads from the swap all the time (`si` of `vmstat 1`) is short of memory, `setup:run` fixes it by the sizes of MySQL and PHP-FPM, not by emptying the swap.

`swap:refresh` loads the swap back into RAM by hand, e.g. after a peak which pushed a busy buffer pool into the swap: `swapoff` and `swapon` of each active swap listed in `/etc/fstab`, under `nice -n 19` and `ionice -c3`. Nothing runs it by cron. It skips when:

- 64 MB or less is in the swap,
- `MemAvailable` − used swap would leave 25 % of RAM or less free,
- `backup:run` is running (its lock `/var/lib/vpsmanager/backup.lock`),
- another `swap:refresh` is running (`/var/lib/vpsmanager/swap-refresh.lock`).

```bash
sudo php vpsmanager swap:refresh --dry-run
sudo php vpsmanager swap:refresh
tail /var/log/vpsmanager/swap-refresh.log   # swap before and after, duration, reasons of skipping
```

---

## Laravel queues and Octane

Laravel applications of a hosting are found automatically: every directory with an `artisan` file in `data/web` and `data/sub/*` is offered (`web`, `sub/api`, `sub/dev-api`...). Programs run in **supervisor**, which `wamp_setup.sh` installs. All programs of one hosting are stored together in **`/etc/supervisor/conf.d/{domain}.conf`**, each in its own `[program:...]` section, and `hosting:remove` stops and removes them.

Programs run as the hosting user with the PHP version of the hosting pool (`/usr/bin/php{ver}`).

### Queue workers

```bash
sudo php vpsmanager laravel:queue example.com [--path=sub/api] [--workers=2] [--queue=high,default]
sudo php vpsmanager laravel:queue example.com --path=sub/api --remove
```

| Option | Description |
|---|---|
| `domain` | Hosting domain. You are asked for it if it is missing |
| `--path` | Application path (`web`, `sub/api`...). If omitted, you choose from the found applications |
| `--workers` | Number of worker processes (`numprocs`), default `2` |
| `--queue` | Queues to process, passed to `queue:work --queue` |
| `--remove` | Stop the workers and remove the program |

The program `{domain}-{app}-queue` runs `artisan queue:work --sleep=3 --tries=3 --max-time=3600`. Output goes to `storage/logs/worker.log` (10 MB × 5 files).

- `stopwaitsecs=3600`: supervisor waits up to one hour for the running job to finish when it stops a worker. It must be at least as long as your longest job.
- `startsecs=1`, `autorestart=true`: a crashed worker (for example during a database outage) is started again forever, so queues recover on their own. With a longer `startsecs`, repeated quick crashes would end in the `FATAL` state and the queue would stay down until a manual restart.
- Run the command again to apply changed options. After each deploy run `php artisan queue:restart`.

### Octane (RoadRunner)

```bash
sudo php vpsmanager laravel:octane example.com [--path=web] [--nginx|--no-nginx] [--port=8100]
sudo php vpsmanager laravel:octane example.com --path=web --remove
```

Only the RoadRunner server is supported. The application needs `laravel/octane`, `spiral/roadrunner-cli` and `spiral/roadrunner-http` in `composer.lock`, and the `rr` binary, either in its root (`php artisan octane:install --server=roadrunner`, add `/rr` to `.gitignore`) or installed globally in `PATH` (the Docker image has it in `/usr/local/bin/rr`). The command lists what is missing.

**Settings live in the application `.env`**, so each project sets what it needs. Supervisor only runs `artisan octane:start`:

```ini
OCTANE_SERVER=roadrunner
OCTANE_HOST=127.0.0.1
OCTANE_PORT=8100
OCTANE_WORKERS=2
OCTANE_MAX_REQUESTS=500
OCTANE_MAX_EXECUTION_TIME=30
```

- When `OCTANE_PORT` is missing, the command offers the first free port from `8100` (or `--port`) and writes `OCTANE_SERVER`, `OCTANE_HOST` and `OCTANE_PORT` into `.env`. Ports of all applications on the server are read from their `.env` files, so they never collide.
- RoadRunner RPC listens on `OCTANE_PORT - 1999` (for example `6101` for `8101`).
- `OCTANE_HOST` must be `127.0.0.1`, NGINX proxies to it.
- Octane reads `host` and `port` from `.env` directly, but workers, max requests and max execution time only when `config/octane.php` contains them. The command warns when they are missing:

```php
'host' => env('OCTANE_HOST', '127.0.0.1'),
'port' => env('OCTANE_PORT', 8000),
'workers' => env('OCTANE_WORKERS', 'auto'),
'max_requests' => env('OCTANE_MAX_REQUESTS', 500),
'max_execution_time' => env('OCTANE_MAX_EXECUTION_TIME', 30),
```

**NGINX** (`--nginx`, or answer yes): every server section of the application (HTTP, and HTTPS after `hosting:ssl`) serves existing static files directly and proxies everything else to Octane (`try_files $uri @octane;` plus a `location @octane` between `# Octane start/end` comments). A subdomain application gets its own server section (`# Octane host (...)`), because all subdomains otherwise share one regex host. `--remove` restores the PHP-FPM configuration. An invalid configuration is rolled back automatically.

- Run the command again after you change `OCTANE_*` in `.env`, it restarts the server and updates the NGINX port.
- After each deploy run `php artisan octane:reload`.
- If you set up SSL for a subdomain after enabling Octane, run `laravel:octane --remove` and enable it again, so the new HTTPS section is proxied too.
- PHP-FPM pool settings (`php_admin_value[...]` like `memory_limit`, `upload_max_filesize` or `open_basedir`) **do not apply** to Octane and queue workers. They run as PHP CLI processes and use `/etc/php/{ver}/cli/php.ini`.

---

## Updating

```bash
cd /root/vpsmanager
git pull
composer install --no-plugins --no-scripts
```

After an update run `php vpsmanager monitor:install` on servers with the monitor, it brings the new versions of the rules, jails and log formats (see [Monitor](#monitor-protection-against-scanners)).

`src/config.php` is git-ignored, so updates keep your configuration. If a new version adds config keys, run `php vpsmanager install` or `php vpsmanager backup:setup` again. Your current values are offered as defaults. After PHP or NodeJS upgrades, run `php vpsmanager chroot:update` to refresh the binaries inside chroot environments.

---

## Local development with Docker

The repository contains a `Dockerfile` and `docker-compose.yml` that simulate a fresh Ubuntu 24.04 VPS with NGINX, PHP-FPM (8.5 by default, set with the `PHP_VERSION` build arg), MySQL, certbot, cron and SSH. This lets you test the commands safely.

```bash
docker compose up -d --build
docker compose exec vpsmanager bash

# inside the container
vpsmanager install
vpsmanager hosting:create example.test
```

- The image ships a `/usr/local/bin/vpsmanager` wrapper, so the `vpsmanager` command works right away without the `.bashrc` alias that `install` adds on a real server.

- The repository is mounted to **`/root/vpsmanager`**, so your local changes are live inside the container.
- Ports: **`8000` → 80** (HTTP), **`8443` → 443** (HTTPS), **`2200` → 22** (SSH, for testing chroot logins).
- Only `/var/lib/mysql` is stored in a named volume (`mysql`). `/var/www` is not persisted on purpose: linux users in `/etc` are recreated with different UIDs, so persisted hosting data would belong to wrong users.
- `docker/entrypoint.sh` starts ssh, mysql, php-fpm, nginx and cron (there is no systemd in the container). On the first start it runs `composer install` if `vendor/` is missing.
- The container runs with `SYS_ADMIN` and no AppArmor profile, so `mount --bind /proc` for chroot works.
- Real Let's Encrypt certificates cannot be issued for local domains, so `hosting:ssl` will fail locally.

`run.sh.example` shows the same setup with plain `docker build` / `docker run`.

### Testing the agent against a local monitor

The monitor (Laravel, `projects/monitor/api`) served by Valet as `monitor.test` is reachable from the container with `extra_hosts` in `docker-compose.override.yml`:

```yaml
services:
  vpsmanager:
    extra_hosts:
      - 'monitor.test:host-gateway'
```

Add a server in the local monitor (its button Inštalovať shows the token), then in the container `vpsmanager monitor:install --url=http://monitor.test --token=…`. The container has no systemd: install `fail2ban` and `rsyslog` with apt and start fail2ban with `fail2ban-client -x start`. `monitor:listen` and `monitor:collect --dry-run -v` show the counted requests without waiting for the cron.

### Serving a local Laravel project from the container

A local project can run inside a test hosting, for example the billing API as `marekgogol.sk`, reachable from the Mac through Valet at `http://marekgogol.sk.vpsmanager.test`.

**1. Mounts and MySQL** — `docker-compose.override.yml` (gitignored, loaded automatically by `docker compose`):

```yaml
services:
  vpsmanager:
    environment:
      # Forward 127.0.0.1:3306 inside the container to MySQL on the Mac (brew)
      MYSQL_FORWARD_HOST: host.docker.internal
    volumes:
      # The project, under the same path as on the Mac
      - /Volumes/SSD/www/root/home/projects/billing/api:/Volumes/SSD/www/root/home/projects/billing/api
      # Local composer path packages, used by symlinks in the project's vendor/ (read only)
      - /Volumes/SSD/www/root/home/packages/admin/dependencies:/Volumes/SSD/www/root/home/packages/admin/dependencies:ro
      - /Volumes/SSD/www/root/home/packages/autoajax:/Volumes/SSD/www/root/home/packages/autoajax:ro
      - /Volumes/SSD/www/root/home/packages/helpers:/Volumes/SSD/www/root/home/packages/helpers:ro
      - /Volumes/SSD/www/root/home/packages/invoices:/Volumes/SSD/www/root/home/packages/invoices:ro
```

- Mount the project and the packages under **the same absolute path as on the Mac**. If `vendor/` symlinks use a different letter case (for example `/volumes/ssd/...`), mount the packages under that path too, linux paths are case sensitive. `vendor/` symlinks of composer path repositories and Laravel's `bootstrap/cache` contain absolute Mac paths.
- With `MYSQL_FORWARD_HOST` set, the entrypoint does not start the local MySQL server and forwards `127.0.0.1:3306` to the Mac instead, so the project's `.env` (`DB_HOST=127.0.0.1`) works without changes. Remove the variable to use MySQL inside the container again.

**2. Hosting inside the container.** Only `/var/lib/mysql` is stored in a volume. The linux user, the PHP-FPM pool, the NGINX host and `/var/www` are not persisted, so **they are gone whenever the container is recreated** (`docker compose up` after a change of the compose files, `--build`, `docker compose down`). Recreate them with:

```bash
docker compose up -d --build
docker compose exec vpsmanager bash -c '
    DOMAIN=marekgogol.sk
    PROJECT=/Volumes/SSD/www/root/home/projects/billing/api
    PACKAGES=/Volumes/SSD/www/root/home/packages
    D=/var/www/$DOMAIN/data

    # 1. Create the hosting on an empty path (removes the old www data of this domain only)
    rm -rf /var/www/$DOMAIN
    vpsmanager hosting:create $DOMAIN --php_version=8.5 -n

    # 2. Point the web directory to the project
    rm -rf $D/web && ln -s $PROJECT $D/web

    # 3. Let NGINX answer for the Valet host too
    sed -i "s/server_name www.$DOMAIN;/server_name www.$DOMAIN $DOMAIN.vpsmanager.test;/" /etc/nginx/sites-available/$DOMAIN

    # 4. Allow PHP to open files of the project and packages (open_basedir)
    sed -i "s#/var/www/$DOMAIN:/tmp#/var/www/$DOMAIN:$PROJECT:$PACKAGES:/tmp#" /etc/php/8.5/fpm/pool.d/*$DOMAIN*

    service nginx restart && service php8.5-fpm restart

    # 5. Start Octane again (settings are kept in the project .env)
    vpsmanager laravel:octane $DOMAIN --path=web --nginx
'
```

> **Never run `hosting:create` while `data/web` points to the project.** It writes the welcome `public/index.php` into `data/web/public`, which would overwrite the project's `index.php` on the Mac. Always create the hosting first, then replace `data/web` with the symlink.

Step 5 is needed only when the project runs under Octane; without it, the project is served by PHP-FPM. Steps 3 and 4 are local test tweaks only; they are not generated by VPS Manager.

**3. Valet on the Mac** (only once, it survives container rebuilds):

```bash
valet proxy marekgogol.sk.vpsmanager http://127.0.0.1:8000
```

Remove it with `valet unproxy marekgogol.sk.vpsmanager`.

**Troubleshooting**

| Symptom | Cause |
|---|---|
| `502 Bad Gateway` from Valet (`nginx/1.2x` of Homebrew) | The container is not running or its NGINX is stopped: `docker compose exec vpsmanager service nginx start` |
| `open_basedir restriction in effect` in `data/logs/error.log` | Step 4 is missing, or the project is mounted under a different path than on the Mac |
| `Failed opening required .../vendor/...` | A composer path package is not mounted (see `readlink vendor/*/*` in the project) |
| `service nginx restart` fails | The container runs without `init: true` (zombie processes); it is set in `docker-compose.yml` |

---

## Tests

```bash
composer install
composer test
```

Unit tests in `tests/Unit` cover the logic which decides about bans without a server: levels of the bans, jails of the shared bans and the plan of `monitor:collect` (`SharedBans`), and addresses never banned (`Fail2ban::isIgnoredIp()`). `RequestStatsTest` covers the hosts of `server_name` and reading the logs across the rotation. `SettingsTest` covers the computations of `setup:run` with given values instead of the system: the swap by RAM and the disk, the buffer pool by RAM and the data with its rounding, `/etc/fstab`, commented out options, the effective options of sshd by the files of `sshd_config.d` and the conditions of `swap:refresh`.

## Code style

- PHP code is formatted with **Laravel Pint** using the project's `pint.json`. The rules follow crudadmin conventions: short arrays, single quotes, ordered imports, no unused imports, `! $x` spacing, trailing commas in multiline calls, Laravel style docblocks. `src/Stub` and `src/Resources` are excluded.

  ```bash
  composer lint     # pint --test (check only)
  composer format   # pint (fix)
  ```

- `.editorconfig`: UTF-8, LF, 4 spaces (2 for YAML), final newline.
- Conventions used across the codebase:
  - All comments, docblocks and console messages are in **English**.
  - Every method has a docblock with a short description, `@param` and `@return`, and native return types where possible. No closing `?>` tags.
  - Commands contain only input and questions. Server logic belongs in a `Helpers/*` class that extends `Application` and is reached through `vpsManager()->{helper}()`.
  - Helpers return a `Response` (`success()` / `error()` / `message()`) instead of printing directly or throwing. Commands return `Command::SUCCESS` or `Command::FAILURE`.
  - Shell arguments built from user input are escaped with `escapeshellarg()`.

---

## License

MIT, © Marek Gogol
