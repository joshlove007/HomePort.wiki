# Plugins

Plugins are extras you turn on when you want them, on *Admin > Plugins* (`/admin/plugins`). Each is off until an
Admin or Co-Admin switches it on, has its own settings page, and keeps its settings and data when it's turned off
again. They keep Organizr's settings names, so the importer carries them over and Organizr's plugin routes under
`/api/v2/plugins/...` keep answering.

![Plugins](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-plugins-light.png)

## Bookmarks

Links in categories, each with an icon and its own colors, shown on a Bookmarks tab and on the
[Bookmarks homepage card](Homepage-widgets). Each bookmark has a group, so people only see the ones meant for them.
Manage them on *Admin > Plugins > Bookmarks*.

## Speed test

A speed test between someone's device and HomePort, from their account menu. HomePort sends random data that can't
be compressed and measures download, upload, ping and jitter in the browser. Each person keeps their own history (the
newest 50 tests), never anyone else's. Choose which groups may run it. Without a Speedtest-Tracker install, the
[Speedtest homepage card](Homepage-widgets) shows each person's own results from this plugin.

## Invites

Codes that let someone create their own account in a group you pick, without opening self-registration to everyone.

- A code looks like `ABCD-EFGH-JKLM`. HomePort shows it once, when it's made, and stores only a hash of it.
- Each invite has a group (never Admin, Co-Admin or Guest), a number of uses and an expiry.
- *Email the invite* sends a link with the code, once [email](Configuration#settings-in-the-admin-pages) is set up.
- People redeem it at `/signin/invite` and choose their user name and password.

## Chat

A shared chat room for signed-in people, in their account menu (`/plugins/chat`). Plain-text messages, for the groups
you choose (Co-Admins and up by default). Guests never.

## Health checks

Feeds [healthchecks.io](https://healthchecks.io/) (or your own Healthchecks server): for each service you list,
HomePort requests its address and pings its check, with `/fail` when the service didn't answer. This is the other side
of the Healthchecks homepage card, which shows the checks' states.

## ShuckStop

Watches deals on WD easystore, My Book and Elements external drives (8 to 20 TB) and emails new ones on the models and
sizes you tick, each deal once. HomePort doesn't ship a deal list: you point it at a JSON feed you trust.

## Who changes what

Co-Admins can switch plugins and change their limits and schedules. Who may use a plugin, and where it sends requests
or email (the ping server, the deal list, the recipients), are for Admins.

Full reference: [docs/plugins.md](https://github.com/joshlove007/HomePort/blob/main/docs/plugins.md).
