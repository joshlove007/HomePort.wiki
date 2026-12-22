# HomePort bar and app addresses

Some apps refuse to be shown inside HomePort, and opening them in a new window leaves people without a way back. The
**HomePort bar** solves that: the app opens full page, at an address of its own, and HomePort stays one click away.

The full reference is
[docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#homeport-bar-and-app-addresses).

## What the bar is

The bar is HomePort's own controls, added to the app's pages by the [built-in gate](The-built-in-gate-and-forward-auth).
There are two styles:

| Style | What people see |
| --- | --- |
| **Pill** (recommended, and the default for apps made from tabs) | A small button in the bottom-left corner with the logo, "HomePort" and the 9-dot app launcher. People can move it to the right or shrink it to the logo. It fits every app. |
| **Top bar** | HomePort's header across the top of the page: the app launcher, the logo, the app's own name and icon (its tab's; for an app added on the gate page, a name made from its address), the settings gear for Co-Admins and Admins, and the person's profile picture, which leads to their HomePort account. People can fold it into the pill and back. |

Both look and feel like HomePort:

- **The launcher** lists the same tabs as HomePort's own launcher, for whoever is signed in, and opens them the way the
  portal would. In the pill, it also has the account and settings links.
- **One theme everywhere.** Under the tiles, **Theme** (System, Light or Dark) is HomePort's own setting: change it in
  any app's bar and HomePort and every other app's bar follow, and a choice made in HomePort shows on the bars too.
- **Crisp icons.** The bar draws its icons, tab icons included, as SVG, so it needs no fonts. It also keeps to itself,
  so nothing of the app's styling leaks in or out.

### Making room for the top bar

The top bar has **Make room for it** (on by default), which keeps the whole app in view below the bar, with no frame
around it:

- the page moves down by the bar's height;
- headers an app pins to the top of the window move down too, so **Jellyfin's own header** and its menu stay visible;
- pages sized to the window, like Sonarr's, Radarr's and qBittorrent's, get shorter by the same amount, so their
  bottom row stays in sight.

It keeps up as the app changes view or the window is resized. If an app keeps undoing what the bar changed, the bar
**falls back to the pill** on that page by itself. With **Make room for it** off, the top bar lies over the top of the
page. The pill never changes anything on the page, so it's the safe choice for any app.

### Good to know

- **The app needs https.** Browsers only send the header the gate looks for to https sites, so an `http://` address
  never gets the bar.
- **The bar runs inside the app's pages.** The app's own scripts can hide it, move it or read what HomePort tells the
  bar (tab names, icons and addresses, the theme, the address of the person's picture and whether they may open
  settings; never a session, a token, a user name or an email). That's fine for your own apps. Leave the bar off for
  any app you don't trust that much, and don't treat the bar as the way to reach HomePort's sign-in page: that's
  always your HomePort address.
- **Any gated app can have it.** Apps made from a tab are set up in the tab editor (below). For any other gated app,
  on *Admin > Access > Gate*, open the app, then *Inside HomePort*: **Off** (the default there), **Pill** or **Top
  bar**.

## Setting it up in the tab editor

Everything about an app is set up where its tab is. Open *Admin > Portal > Tabs* and edit the tab (or **Add tab**).
The editor starts with one question, **How should people open it?**:

| Answer | What happens |
| --- | --- |
| **Inside HomePort** | The app shows in a frame inside the portal. |
| **Full page with the HomePort bar** | The app opens in the browser window itself, at an address of its own, with the bar. |
| **In a new window** | The app opens in a new window. It can get an address of its own and the bar too, if you like. |

For the last two, the **Address and HomePort bar** section has the rest:

- **Its own address.** *Full page with the HomePort bar* always gets one. *In a new window* offers it: **Give it its
  own address: [jellyfin].example.com**. The app then opens in a new window at that address, through HomePort, with
  the bar, so people can switch apps from there too. **Keep the address it has** (or later **Go back to the app's own
  address**) undoes it.
- **Name:** the first part of the address, made from the tab's name (`Home Assistant` becomes `home-assistant`) and
  yours to edit. The editor checks it as you type (lower-case letters, digits and single hyphens, not taken by another
  app) and shows the address it will get.
- **HomePort bar on its pages:** Pill (recommended), Top bar (with **Make room for it**) or Off, each with a small
  picture of where it goes.
- **Where it really runs:** the app's own address, if the tab's address opened a page inside the app rather than the
  app itself.

Then **Save**. HomePort (for an Admin, since this changes the gate):

- **checks the name reaches this HomePort.** Your reverse proxy may already send a name somewhere else. If something
  else answers, nothing is saved and the editor says so plainly, for example "jellyfin.example.com is already used by
  something else on your network", and offers the next free name. Opening a saved tab checks its address again;
- **gives the app its address** and points the tab at it;
- **adds a gated app** for it on *Admin > Access > Gate*, marked "for a tab". The backend is where the app really
  runs, usually the address the tab had (`http://192.168.1.10:8096/`);
- **lets the same people in** who see the tab: sign-in is required and the highest group allowed is the tab's;
- **keeps the two in step.** Change the tab's group and the app's follows. Switch between full page and a new window
  and the app stays. Choose **Inside HomePort** (or give the address back) and the app is removed and the tab gets its
  old address back. Delete the tab and the app goes too;
- **moves it when you ask:** a new name moves the app to that address, and the old one stops opening it;
- **says what happened** right away: the new address and, for a path, whether the app works there.

The gate has to be on. If it's off but already has LAN networks, the editor offers to let HomePort answer for its apps
when you save; otherwise set it up on *Admin > Access > Gate* first.

## Subdomain or path

HomePort uses one of two kinds of address:

| | Subdomain (recommended) | Path on HomePort's address |
| --- | --- | --- |
| Example | `https://jellyfin.homeport.example.com/` | `https://homeport.example.com/jellyfin/` |
| What you set up | Wildcard DNS, a wildcard certificate and a reverse proxy catch-all, once ([below](#setting-up-subdomains)) | Nothing |
| The app runs | On its own origin, apart from HomePort | **On HomePort's origin** |
| The app must | Nothing special | Work under a path (a base URL setting, or only relative links) |
| Which tabs | Full page and new window | Full page only |

HomePort uses a subdomain whenever subdomains work. A path is the last resort, and only for full-page tabs: without
working subdomains the editor first says what's missing, with **Test again**, and a new-window tab keeps its address.

**Paths mean trusting the app.** An app on a path shares HomePort's origin, so its pages could act in HomePort as
whoever is signed in, admins included. That's why **Use HomePort's address instead (/jellyfin/)** asks you to tick, once
per app, that its pages will run as part of HomePort, and why subdomains are the safer choice.

Apps need to know their path, too. Set the app's base URL to the path and restart it (Jellyfin: *Dashboard >
Networking > Base URL* `/jellyfin`; Sonarr, Radarr and friends: *Settings > General > URL Base*), or tick **Strip the
prefix** for apps that only use relative links (qBittorrent, Portainer). Home Assistant can't run under a path, so it
needs a subdomain. After saving, HomePort tests the app at its new path and says plainly what's wrong, if anything.

Apps keep the address they got. Once subdomains work, a path-mode app's tab offers **Give it a subdomain of its own
instead**.

## Setting up subdomains

**App domain** (*Admin > Access > Gate > App addresses*) is the domain apps get names under. Empty means HomePort's
own host name: with HomePort at `https://homeport.example.com`, apps become `<name>.homeport.example.com`.

You need three things, once, for that domain:

1. **Wildcard DNS:** a record `*.homeport.example.com` pointing where `homeport.example.com` points (a `CNAME` to it,
   or the same `A` record).
2. **A wildcard certificate** covering `*.homeport.example.com`. Wildcard certificates need a DNS challenge.
3. **A reverse proxy catch-all** that sends every `*.homeport.example.com` name to HomePort, keeping the host name
   and allowing WebSockets.

Then press **Test again** on *Admin > Access > Gate > App addresses*. HomePort calls a random name under the app
domain itself and checks that the answer comes from it. If it doesn't, the page says what's missing: the name doesn't
resolve, the certificate doesn't cover it, or something else answered.

With the catch-all in place, any name under the domain reaches HomePort. Names that aren't HomePort's own or a gated
app's get a plain 404, never the portal (see
[Unknown host names](The-built-in-gate-and-forward-auth#unknown-host-names)).

### On a Synology NAS

DSM's reverse proxy rules only match the exact host name they're made for, so a rule can't take a wildcard host. The
catch-all is a small custom nginx file instead. It sits next to DSM's rules, and nginx always prefers an exact name
over a wildcard, so every rule you already have keeps its host.

- **Certificate.** DSM's own Let's Encrypt only issues wildcard certificates for Synology DDNS names
  (`*.yourname.synology.me`). For your own domain, get one with a DNS challenge (for example `acme.sh` with your DNS
  provider's API) and import it on *Control Panel > Security > Certificate*. The file below uses DSM's default
  certificate, which DSM's own pages also use, so if you make this one the default it must cover those names too
  (`example.com`, `*.example.com` and `*.homeport.example.com` in one certificate, say). Or point the file at the
  imported certificate instead, as [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#optional-upgrade-subdomains)
  shows.
- **The catch-all file**, `/usr/local/etc/nginx/conf.d/http.homeport_edge.conf` (as root; `8090` is HomePort's port
  from the compose file):

  ```nginx
  server {
      listen 443 ssl;
      listen [::]:443 ssl;
      server_name *.homeport.example.com;

      include /usr/syno/etc/www/certificate/system_default/cert.conf*;
      include /usr/syno/etc/security-profile/tls-profile/config/dsm.conf*;

      location / {
          proxy_pass http://127.0.0.1:8090;
          proxy_http_version 1.1;
          proxy_set_header Host              $host;
          proxy_set_header X-Forwarded-Host  $host;
          proxy_set_header X-Forwarded-For   $remote_addr;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_set_header Upgrade           $http_upgrade;
          proxy_set_header Connection        $connection_upgrade;
          proxy_buffering         off;
          proxy_request_buffering off;
          client_max_body_size    0;
          # Let each app's idle timeout in the gate decide, not nginx's 60 second default.
          proxy_read_timeout      86400s;
          proxy_send_timeout      86400s;
      }
  }
  ```

- **Check and load it:**
  `sudo nginx -t -c /etc/nginx/nginx.conf.run && sudo /usr/syno/bin/synosystemctl reload nginx`. A reload doesn't
  restart DSM's web services. If the check fails, move the file out of `conf.d` right away: DSM reloads nginx by itself
  when you save a rule or at the next start, and would then load the broken file. Moving the file away and reloading
  also undoes it later.
- DSM doesn't manage this file, and a DSM update can wipe it, so keep a copy and check it's still there after an
  update.
- Then **Test again** in HomePort.

### A name that already has a rule

Because exact names win, a name your proxy already sends somewhere else (an old `jellyfin.homeport.example.com` rule,
say) never reaches HomePort, and the wildcard test can't see that, since it uses a random name. That's what the tab
editor's name check is for: it asks for the exact name before saving, and if something else answers it says the name
is already used by something else on your network and offers a free one. Pick that, or retire the old rule first.

## Chrome and local addresses

If HomePort is on a public address and a tab shows an app by a LAN address (`http://192.168.1.20:8989`), Chrome may
ask whether HomePort may connect to devices on your local network. Giving the app an address through HomePort, as on
this page, avoids that. See [Chrome and local network access](Chrome-and-local-network-access).

Full reference: [docs/gate.md](https://github.com/joshlove007/HomePort/blob/main/docs/gate.md#homeport-bar).
