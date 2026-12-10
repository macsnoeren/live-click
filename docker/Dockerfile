# syntax=docker/dockerfile:1
#
# live-click-low-side-php
#
# LiveGig — projects/live-click — as one container: Apache with mod_php, the
# application's own PHP files, and nothing else. It is published at
# https://app.blastcoverband.nl/ through web-nginx, at the ROOT of a vhost of its
# own; see nodes/neo-jmnl-node/nginx/conf.d/app-blastcoverband-nl.conf.
#
# LiveGig is the drummer's tool of a cover band: the repertoire, the setlists,
# and a click track synthesised in the browser that keeps working on a stage
# with no internet. It has accounts with TOTP two-factor, bands with invitation
# links, public read-only setlist links, sheet-music PDF uploads, an audit log,
# and subscriptions paid through Mollie.
#
# THE BUILD CONTEXT IS THE APPLICATION, NOT THIS DIRECTORY.
#
#   docker build -f projects/live-click/docker/Dockerfile \
#                -t live-click-php:latest  projects/live-click
#
# which is how deployments/jmnl/nodes/neo-jmnl-node/node.yml in
# jmnl-external-servers builds it for neo.jmnl.nl. It used to live in that
# repository (dockers/live-click/) and moved here so the application packages
# its production image itself; a change to it reaches the node with a commit
# here and a new submodule pin there. The project's own ../Dockerfile stays
# what it was, for a laptop or a cluster (see below for why neo needs this one).
# Everything this file needs beyond the application is written inline below, in
# heredocs, because a COPY can only read from the context and the context is the
# application. That is what the 'syntax' line at the top is for.
#
# WHY NOT THE PROJECT'S OWN Dockerfile. projects/live-click has one, and it is a
# reasonable image for a laptop or a cluster. It is not used here for one reason
# that is a bug on this node and three that are house rules:
#
#   - NO mod_remoteip. Every request then arrives from web-nginx's bridge
#     address, and that is what clientIp() in includes/auth.php returns. The
#     login, TOTP and backup-code rate limits key on it — 'login:ip:<addr>',
#     twenty failures in ten minutes — so with the project's image twenty wrong
#     passwords from ANYONE lock EVERYONE out of the login for ten minutes, and
#     the audit log names web-nginx as every visitor. This image loads
#     mod_remoteip and believes X-Forwarded-For from a private address only.
#   - it listens on 80; everything on this node listens on an unprivileged port.
#   - AllowOverride All. A writable file that appeared in the document root
#     could then change how the server behaves; here the one rule the
#     application's .htaccess carries is written into the vhost instead.
#   - it copies the whole repository, the .git file and the documents included.
#
# The project's Dockerfile is the reference for the LAYOUT, which this one keeps
# exactly — /var/www/html as APP_ROOT — so that the two can be read side by side.
#
# WHAT IS DELIBERATELY NOT IN THIS IMAGE:
#
#   - the data. SQLite database, uploaded PDFs and the Spotify token cache are on
#     a named volume at /var/www/html/data; an app update replaces this image.
#   - includes/config.local.php. The application reads every setting from the
#     environment first, and on this node that is /etc/jmnl/live-click/
#     live-click.env. A config.local.php in the checkout would be baked into a
#     layer — and it is where a developer puts a Mollie key.
#   - the .md files, LICENSE, the project's own docker-compose.yml and Dockerfile.
FROM php:8.3-apache
# Every Debian package of the base brought to the build day's security fixes:
# the tag is rebuilt upstream only now and then. The deployment pulls the base
# fresh before each build, so this layer is not cached forever.
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*

# pdo_sqlite is the one extension the application needs that this base image
# does not have compiled in; curl (song search, Mollie), openssl (TOTP, tokens)
# and fileinfo (PDF upload checks) are already there. libsqlite3-dev is a build
# dependency only, and is replaced by the runtime library afterwards.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends libsqlite3-dev; \
    docker-php-ext-install -j"$(nproc)" pdo_sqlite; \
    apt-mark manual libsqlite3-0; \
    apt-get purge -y --auto-remove libsqlite3-dev; \
    rm -rf /var/lib/apt/lists/*; \
    php -m | grep -qi '^pdo_sqlite$'

# ---------------------------------------------------------------------------
# Apache
# ---------------------------------------------------------------------------
#
# 8080, not 80. Nothing here needs a privileged port — web-nginx owns 80 and 443
# on this node.
COPY <<'EOF' /etc/apache2/ports.conf
Listen 8080
EOF

# See the header: the rate limits are per client address, and without this
# module there is only one client.
RUN a2enmod remoteip

COPY <<'EOF' /etc/apache2/sites-available/000-default.conf
<VirtualHost *:8080>
    # APP_ROOT is /var/www/html — bootstrap.php takes it as two directories
    # above the document root — with includes/ and data/ beside htdocs/ and
    # therefore OUTSIDE what Apache serves. That is the application's own
    # design and the reason it can be published at the root of a vhost.
    DocumentRoot /var/www/html/htdocs/live-click

    # The one rule htdocs/live-click/.htaccess carries that matters
    # ('RewriteRule ^$ index.php'). Its other rule denies includes/ and data/,
    # which are not under this document root at all.
    DirectoryIndex index.php

    <Directory /var/www/html/htdocs/live-click>
        Options -Indexes +FollowSymLinks
        # No .htaccess: the application's is replaced by the line above, and a
        # file appearing in the document root must never change how this
        # server behaves.
        AllowOverride None
        Require all granted
    </Directory>

    # data.js is the band's old repertoire as a JavaScript array, 30 KB of it,
    # read from DISK by import.php (admin only, or CLI). Nothing in a page
    # loads it, so serving it would only hand out the setlist material of
    # whoever's file it is.
    <Files "data.js">
        Require all denied
    </Files>

    # Dotfiles, the .htaccess among them.
    <FilesMatch "^\.">
        Require all denied
    </FilesMatch>

    # The application derives the Secure flag of its session and remember-me
    # cookies, and whether to send HSTS, from $_SERVER['HTTPS'] OR
    # X-Forwarded-Proto (includes/auth.php, includes/security_headers.php), so
    # this line is not what makes them right today. It is here so that the
    # NEXT piece of code that only looks at $_SERVER['HTTPS'] — the usual PHP
    # idiom — gets the truth too. TLS terminates at web-nginx, and the header
    # is set by app-blastcoverband-nl.conf and by nothing else that can reach
    # this container: it publishes no port.
    SetEnvIf X-Forwarded-Proto "^https$" HTTPS=on

    # %a rather than %h: with mod_remoteip that is the visitor, not web-nginx.
    # To stdout/stderr, where the syslog driver in compose.d/94-live-click.yml
    # carries them into nodes.log.
    LogFormat "%a %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" proxied
    ErrorLog  /proc/self/fd/2
    CustomLog /proc/self/fd/1 proxied
</VirtualHost>
EOF

COPY <<'EOF' /etc/apache2/conf-enabled/zz-live-click.conf
ServerName live-click-php
ServerTokens Prod
ServerSignature Off
TraceEnable Off

# X-Forwarded-For comes from web-nginx on jmnl-network, which OVERWRITES it with
# $remote_addr. Only a proxy on a private address is believed: a header from
# anywhere else is ignored, so nobody can pick the address their failed logins
# are counted against.
RemoteIPHeader X-Forwarded-For
RemoteIPInternalProxy 172.16.0.0/12
RemoteIPInternalProxy 10.0.0.0/8
RemoteIPInternalProxy 192.168.0.0/16
EOF

# ---------------------------------------------------------------------------
# PHP
# ---------------------------------------------------------------------------
RUN mv "${PHP_INI_DIR}/php.ini-production" "${PHP_INI_DIR}/php.ini"

COPY <<'EOF' /usr/local/etc/php/conf.d/zz-live-click.ini
expose_php = Off

; Sheet-music PDFs of at most 10 MB: LG_PDF_MAX in htdocs/live-click/api/pdf.php.
; A little above that here, and client_max_body_size in the vhost a little above
; THIS, so that a file that is too large gets the application's own message in
; Dutch rather than an empty $_FILES or nginx's 413. Three ceilings in a row;
; raise them together or the outer one refuses first.
upload_max_filesize = 12M
post_max_size = 14M
memory_limit = 256M

; The session cookie's own flags are set by sessionStart() in includes/auth.php
; with an explicit session_set_cookie_params() call, which wins over these.
; Strict mode is not in that call, and is what refuses a session id the server
; never issued.
session.use_strict_mode = 1

; The audit log, invoices and subscription dates are written and read in this
; container only; what matters is that the zone does not change. The project's
; own image uses UTC and so does this one, so a database moved between the two
; keeps its meaning.
date.timezone = UTC
EOF

# ---------------------------------------------------------------------------
# The application
# ---------------------------------------------------------------------------
#
# THE LAYOUT IS LOAD-BEARING. bootstrap.php sets APP_ROOT to dirname(__DIR__, 2)
# of the document root, and includes/db.php opens __DIR__/../data/livegig.db —
# a hard-coded path with no environment variable behind it. Mount the volume
# anywhere but /var/www/html/data and the application silently creates a second,
# empty database inside the image layer, and loses it at the next update.
COPY htdocs/   /var/www/html/htdocs/
COPY includes/ /var/www/html/includes/
RUN rm -f /var/www/html/includes/config.local.php

# A health endpoint deliberately dumber than the application: up and serving
# PHP. It does not open the database, because getDB() runs every migration in
# includes/db.php on open, and a healthcheck should not be what does that.
COPY <<'EOF' /var/www/html/htdocs/live-click/healthz.php
<?php
header('Content-Type: text/plain');
echo 'ok';
EOF

# >>> THE DEFAULT ADMINISTRATOR. includes/db.php creates admin / admin the first
#     time ANY page opens an empty database — with must_change_password = 1, so
#     the first person to log in is the one who picks the real password. On a
#     public address that is a race with a credential that is in the
#     application's README.
#
#     This runs at every start, BEFORE Apache answers anything. It opens the
#     database through the application's own getDB() — which creates the
#     schema and seeds that account exactly as a page would — and then, while
#     the account 'admin' still has the password 'admin', replaces it with
#     LIVEGIG_ADMIN_PASSWORD from /etc/jmnl/live-click/live-click.env. Nothing
#     else is touched: once the password is anything other than 'admin' this
#     does nothing at all, so a restart never resets a password somebody
#     chose, and a restored or migrated database is left alone.
#
#     must_change_password stays 1, so the first login still asks for a new
#     one: the value in the env file is the way in, not the password to keep.
#
#     Without the variable it changes nothing and prints a block of capitals
#     into nodes.log at every start, for as long as admin / admin opens the
#     site.
COPY <<'EOF' /usr/local/lib/live-click/admin-guard.php
<?php
require '/var/www/html/includes/db.php';
$db  = getDB();
$row = $db->query("SELECT id, password_hash FROM users WHERE username = 'admin'")->fetch();
if (!$row || !password_verify('admin', $row['password_hash'])) {
    exit(0);
}
$new = (string) getenv('LIVEGIG_ADMIN_PASSWORD');
if ($new === '' || $new === 'admin') {
    fwrite(STDERR,
        "live-click: >>> THE ACCOUNT admin STILL HAS THE PASSWORD admin.\n" .
        "live-click: >>> ANYONE WHO OPENS THE SITE CAN TAKE IT. Set LIVEGIG_ADMIN_PASSWORD in\n" .
        "live-click: >>> /etc/jmnl/live-click/live-click.env, or log in and change it now.\n");
    exit(0);
}
$db->prepare('UPDATE users SET password_hash = ?, must_change_password = 1 WHERE id = ?')
   ->execute([password_hash($new, PASSWORD_DEFAULT), $row['id']]);
echo "live-click: the default admin password was replaced with LIVEGIG_ADMIN_PASSWORD\n";
EOF

COPY <<'EOF' /entrypoint.sh
#!/bin/sh
# Runs as root, hands the one writable directory to www-data, closes the
# default-password window, and then becomes Apache — which drops to www-data for
# every child that ever touches a request.
set -e

DATA_DIR=/var/www/html/data

# A fresh named volume is a copy of what the image has at that path, which is
# nothing, owned by root. SQLite needs the DIRECTORY writable — -wal and
# -journal are created next to the file — and the PDF uploads need pdfs/.
mkdir -p "${DATA_DIR}/pdfs"
chown -R www-data:www-data "${DATA_DIR}"
chmod 750 "${DATA_DIR}"

# As www-data, so that a database created here belongs to the user that serves
# the requests. A failure is reported and does not stop the site: the guard is
# a safety net, and a site that will not start is a worse outcome than a
# warning in the log.
su -s /bin/sh -c "php /usr/local/lib/live-click/admin-guard.php" www-data || \
    echo "live-click: admin-guard.php reported a problem, continuing" >&2

exec docker-php-entrypoint "$@"
EOF
RUN chmod +x /entrypoint.sh

EXPOSE 8080/tcp

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD php -r 'exit(@file_get_contents("http://127.0.0.1:8080/healthz.php") === "ok" ? 0 : 1);'

ENTRYPOINT ["/entrypoint.sh"]
CMD ["apache2-foreground"]
