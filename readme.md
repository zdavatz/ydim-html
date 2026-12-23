# ydim_html

* https://github.com/zdavatz/ydim-html.git

## DESCRIPTION:

ywesee Distributed Invoice Manager HTML Interface, Ruby

This is an application. Therefore it is not distributed as a gem, instead it has a Gemfile which specifies all dependencies.

It stores no data of its own: all debitors, invoices and auto-invoices live in a
separate `ydimd` DRb server (the `ydim` gem, backed by PostgreSQL via ODBA).
This process is the HTML/AJAX front-end in front of that service.

## INSTALL:

* bundle install

## CONFIGURATION:

Configuration is read by RCLConf from `/etc/ydim/ydim-htmld.yml` (see
`lib/ydim/html/config.rb` for the full list of keys and their defaults). Any key
may also be overridden on the command line as `key=value`.

The application will not start unless

* `email`, `md5_pass` and `root_key` are set (they default to `nil`),
* the DSA private key named by `root_key` is readable, and
* a `ydimd` server answers at `server_url` (default `druby://127.0.0.1:12375`).

## RUN:

    bundle exec rackup -p 8050

Pass the port explicitly. `config.ru` used to pin it with a `#\ -p 8050` magic
comment, which was dropped when the app moved to rackup 1.0; a bare `rackup`
now listens on 9292, while the example Apache configuration proxies to
`localhost:8050`.

## TEST:

There are currently no working unit or spec tests, and none run in CI
(`.github/workflows/codeql.yml` analyses JavaScript only).

`spec/` still refers to `YDIM::Html::Util::Server`, a class removed during the
rack port, and drives a real browser through watir against a WEBrick stub built
on the pre-rack SBSM request API. `test/` holds older Selenium RC tests that are
not wired up either. Both are kept for reference; verify changes by running the
application.

## AUTO-INVOICE REMINDERS:

Auto-invoices can recur monthly, quarterly, half-yearly, yearly, every two
years, or be generated manually only. `ydimd` sends the invoice on its date and
a reminder one month before it — for monthly auto-invoices that is the same day
the previous invoice goes out, so leave the reminder body empty if no reminder
is wanted.

The invoice date ("Rechnungsdatum") is mandatory: it is the date the next
invoice is generated and sent, so a new auto-invoice cannot be saved without it.

In an auto-invoice ("Vorlage"), a reminder body containing an
`<invoice></invoice>` block has that block replaced on save with a plain-text
table of the current items (quantity, text, currency, amount) and the net
total. Items without text render as empty lines.

## Howto deploy a working site

1. Install apache2
2. Compile and install ruby-320 under /usr/local (the daemontools run scripts in
   `example_site/service` call `/usr/local/bin/ruby-320` and
   `/usr/local/bin/bundle-320`)
3. Install yus (gem and initialize/load postgres database)
4. Install ydim (gem and initialize/load postgres database)
5. We use daemontools (run scripts under example_site/service) to start, supervise and log yus, ydim and ydim-html
6. Create a DSA key for ydim using sudo ssh-keygen -t dsa -f /etc/ydim/id_dsa
   We assume here that you entered 'xxx'.
   The key files must belong to the apache user. Therefore sudo chown -R apache /etc/ydim
7. Calling `ruby -e "require 'digest/md5'; p Digest::MD5::hexdigest(ARGV[0])" xxx` will return "f561aaf6ef0bf14d4208bb46a4ccb3ad"
8. Change the md5_pass to this value in /etc/ydim/ydim-htmld.yml
9. Adapt all values in /etc/ydim/*.yml to your needs
10. Configure apache for use with rack. See example_site/etc/apache
11. If you want to use a different port than 8050 for the rack service, adapt the run files and the apache conf
12. Install the gems into the site:

        cd /var/www/your_site
        bundle-320 config build.pg --with-pg-config=/usr/local/pgsql-10.1/bin/pg_config
        bundle-320 install --path=vendor --without debugger

A bash script covering steps 2 and 12 is found under
`example_site/install_needed_sw.sh`. Note that it still pins Ruby 2.4.0 and
PostgreSQL 10.1 — adapt `RUBY_VERSION` before using it.

## UPDATING THE LIVE SITE (ydim.ywesee.com):

The live service is not run from `example_site/service`. Its daemontools
directory is the untracked `svc/` in the checkout (`/etc/service/ydim-html`
links to it); `svc/run` starts `bundle exec rackup --port 8050` as `zdavatz`
with rbenv's Ruby 3.2.0 (`/home/zdavatz/.rbenv/versions/3.2.0/bin`) and the
gems in `vendor/` (`BUNDLE_DEPLOYMENT`, `BUNDLE_PATH: vendor`).

    cd /var/www/ydim.ywesee.com
    git pull
    PATH=/home/zdavatz/.rbenv/versions/3.2.0/bin:$PATH bundle install   # only if Gemfile.lock changed
    svc -h /etc/service/ydim-html                                       # restart

Code is loaded once at start, so every change needs the restart; `/etc/crontab`
also restarts the service daily at 06:00. Check with
`curl -sI http://localhost:8050/` (the `Server:` header shows the WEBrick
version) and by logging in and saving an auto-invoice.

When several Dependabot PRs touch `Gemfile.lock`, merging one usually makes
the next conflict; apply the remaining version bumps to `Gemfile.lock` by hand
on master and close the PR.

To update gems yourself (e.g. for Dependabot security alerts), the deployment
setting has to be lifted while the lockfile is rewritten, then restored:

    export PATH=/home/zdavatz/.rbenv/versions/3.2.0/bin:$PATH
    bundle config set --local deployment false
    bundle lock --update <gem> ... --conservative
    bundle config set --local deployment true
    bundle install

Before restarting the live service, a second instance can be smoke-tested with
`timeout 40 bundle exec rackup --port 8051` (it needs the same ydimd and
`/etc/ydim` config, and stops by itself).

## DEVELOPERS:

* Masaomi Hatakeyama
* Zeno R.R. Davatz
* Hannes Wyss (up to Version 1.0)
* Niklaus Giger (ported to Ruby 2.4.0 and rack)

See `CLAUDE.md` for an architecture overview (SBSM state machine, HtmlGrid
views, the DRb boundary and the two allow-lists that silently drop unregistered
events and form fields).

## LICENSE:

* GPLv2
