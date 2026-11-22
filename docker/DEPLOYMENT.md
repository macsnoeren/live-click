# LiveGig

[live-click](..) — LiveGig — as a container on
`neo-jmnl-node`, published at **<https://app.blastcoverband.nl/>**.

The cover-band drummer's tool: the repertoire, the setlists, and a click track
synthesised in the browser that keeps working on a stage without internet once
the dashboard has synced. Accounts with TOTP two-factor, bands with invitation
links, public read-only setlist links, sheet-music PDFs, an audit log, and
subscriptions paid through Mollie.

## Containers

| Directory | Language | Role |
|-----------|----------|------|
| [`live-click-low-side-php`](live-click-low-side-php) | PHP 8.3 on Apache | the whole application: document root, includes, SQLite database |

## How it is wired

```
  internet ──► web-nginx ──jmnl-network──► live-click-php:8080
               (:80, :443)                      │
                                         live-click-data volume
                                         /var/www/html/data
```

| Where | What |
|-------|------|
| [`compose.d/94-live-click.yml`](../../../deployments/jmnl/nodes/neo-jmnl-node/compose.d/94-live-click.yml) | the container, its volume and its settings |
| [`nginx/conf.d/app-blastcoverband-nl.conf`](../../../deployments/jmnl/nodes/neo-jmnl-node/apps/web/files/etc/jmnl/nginx/conf.d/app-blastcoverband-nl.conf) | the vhost, in two halves until DNS points here |
| [`node.yml`](../../../deployments/jmnl/nodes/neo-jmnl-node/node.yml) | the app's `images` — built from the application's checkout with this Dockerfile |
| [`compose.d/50-web.yml`](../../../deployments/jmnl/nodes/neo-jmnl-node/compose.d/50-web.yml) | `app.blastcoverband.nl` in web-certbot's `DOMAINS`, as its own certificate |
| [`compose.d/97-backup.yml`](../../../deployments/jmnl/nodes/neo-jmnl-node/compose.d/97-backup.yml) | the volume (read-write: SQLite) and `/etc/jmnl/live-click` |
| [`apps/<app>/secrets/etc/jmnl/live-click/live-click.env`](../../../deployments/jmnl/nodes/neo-jmnl-node/apps/README.md) | the admin password, Mollie and search keys — gitignored |

## Three things about this application worth knowing

**Why not the project's own Dockerfile.** It has no `mod_remoteip`, and
`clientIp()` in `includes/auth.php` is `$_SERVER['REMOTE_ADDR']`. Behind
web-nginx that is the same address for every visitor, and the login, TOTP and
backup-code rate limits are keyed on it (`login:ip:…`, twenty failures in ten
minutes). With that image, twenty wrong passwords from anyone lock everyone out
of the login for ten minutes, and the audit log names web-nginx as every user.
This image believes `X-Forwarded-For` from a private address only, and the vhost
overwrites that header with `$remote_addr`. It also listens on 8080, replaces
the application's `.htaccess` with the one line of it that matters, and denies
`data.js`.

**It seeds `admin` / `admin`, and the image closes that.** `includes/db.php`
creates the account the first time any page opens an empty database. The
entrypoint opens the database first, through the application's own `getDB()`,
and while `admin` still has the password `admin` replaces it with
`LIVEGIG_ADMIN_PASSWORD` from the env file. Once the password is anything else
it does nothing, so a migrated database or a chosen password is never touched.

**The paywall and the cron are both off.** `LIVEGIG_MOLLIE_BILLING_ENFORCED` is
`0` — turning it on blocks every band whose leader has no paid subscription,
including today's — and nothing calls `api/cron.php`, which moves running
subscriptions onto a changed price. Both matter only once a Mollie key is in
the env file; `compose.d/94-live-click.yml` has the command to run the cron by
hand.

## Building it

The build context is the **application**, not this directory:

```sh
docker build -f projects/live-click/docker/Dockerfile \
             -t live-click-php:latest  projects/live-click
```

An uninitialised submodule is an empty context and the `COPY` fails the build
outright, which is the good case: `git submodule update --init projects/live-click`.
