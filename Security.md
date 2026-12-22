# Security

HomePort decides who reaches the apps behind it, so it's built to be careful by default. This page explains how it
handles secrets, what it tells you about, and how scripts and backups fit in. To report a vulnerability, use
[private reporting](https://github.com/joshlove007/HomePort/security/advisories/new), not a public issue.

## Secrets

- **Fewer secrets first.** Directory sign-in binds as the person signing in, so signing in needs no service account.
  The optional lookup account is the exception: if you set one, its password is stored (encrypted, as the secret
  `ldap.bindPassword`), and HomePort uses it for profile photos, the connection test, *Test as user*, the scheduled
  refresh of directory attributes and groups, and the directory groups page. Leave it empty if you don't need those.
  Microsoft Entra ID can use a certificate HomePort makes instead of a client secret.
- **Encrypted at rest.** API keys, tokens and passwords HomePort must keep are encrypted with ASP.NET Core Data
  Protection. The keys live in `/config/keys` (mode 700), outside the database, so the stored secrets in a stolen
  database, backup or export can't be decrypted without them. The database still holds password hashes (including
  imported Organizr hashes that haven't been replaced yet by a sign-in), email addresses and the audit log, so treat
  the database and every backup like a password store.
- **Write-only.** Secret fields show `***Secure***` when a value is stored. You can replace or clear it, never read it
  back, in the UI or the API. Secrets are never logged and never in diagnostics.
- **Bound to where they go.** A stored key only goes to the address it was saved with, as securely as when it was
  saved. Change an app's address, or weaken its TLS, and you type the key again. A changed address can't be used to
  send your key somewhere else.
- **Or not stored at all.** Single sign-on client secrets and the SMTP password can be read from a file instead, such
  as a Docker secret at `/run/secrets/oidc_client_secret`.
- **Never in the browser.** Homepage cards fetch their data on the server; API keys never reach the page.
- **The honest limit:** root on the host can read the keys. Encryption protects backups, exports and leaked files, not
  a compromised server.

## Sign-in protection

- Passwords are hashed with PBKDF2 (ASP.NET Core Identity). Imported Organizr hashes are checked once and replaced.
- Two-factor sign-in with an authenticator app, and recovery codes.
- Lockouts after repeated failures and rate limits on every sign-in path.
- Sessions are stored on the server, so they can be revoked: people can sign out their other devices, and admins can
  end anyone's sessions from *People > Users*.
- **HomePort's sign-in cookie stays on HomePort's own host** (`__Host-homeport_session` over https), whatever
  `HomePort__CookieDomain` says, so the other apps under your domain never receive it. The cookie domain only carries
  the Organizr-compatible cookie and the single sign-on cookies for other apps, and with a cookie domain set, that
  Organizr-compatible cookie by default only counts for forward auth and the gate, never as a sign-in to HomePort
  itself. HomePort's pages also tell the browser to keep them apart from sibling sites, so an app on another subdomain
  can't script them.
- Admin accounts are never linked to a single sign-on identity automatically by email.
- After an Organizr import, everyone signs in once: old Organizr sessions aren't carried over unless you choose to.

## Audit log

*Admin > System > Audit log* records sign-ins, failed sign-ins and every admin change, with who and when, never a
secret value. Filter by area and outcome, export CSV (Admins), and set how long entries are kept (365 days by
default).

## Security alerts

![Security alerts](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-security-alerts-light.png)

*Admin > System > Security alerts* (Admins only) tells you at once about:

- a new Admin or Co-Admin, however it happened;
- repeated failed sign-ins for one account or from one address, and every lockout;
- an Admin signing in from a new device;
- protection turned off: two-factor removed from an Admin, the built-in gate switched off, weaker TLS for the
  directory or app sign-on, the API key replaced;
- an Organizr import;
- a backup restore: when one is staged, and again when it's applied.

Alerts go by **email**, a signed JSON **webhook** (Discord, Slack or your own receiver), or **ntfy**, with a test button
for each and a list of recent deliveries. The webhook address and ntfy topic are stored as secrets, since they work
like passwords.

## API tokens

![API tokens](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-api-tokens-light.png)

Scripts that call the Organizr-compatible API (`/api/v2/...`) should use a token from *Admin > Access > API tokens*
instead of the install-wide API key:

| Scope | Allows |
| --- | --- |
| `config:read` | Reading settings (secrets still read `***Secure***`) |
| `config:write` | Changing a short list of settings, mainly rotating credentials such as the Entra client secret or an app's API key |
| `homepage:read` | Reading homepage card data |
| `forward-auth` | Passing the Organizr-compatible forward-auth check |
| `admin` | Everything the API key can do |

Every token ends (1 to 365 days), is shown once, is stored only as a fingerprint, names itself in the audit log and
can be revoked on its own. A token never signs anyone in and does nothing on HomePort's own pages, `/auth/check` or
the built-in gate. Send it in the `Authorization: Bearer` header, from a file or stdin rather than the command line.
Details and a secret-rotation example:
[docs/api-tokens.md](https://github.com/joshlove007/HomePort/blob/main/docs/api-tokens.md).

For HomePort's own API (`/api/admin/v1`), made for scripts and AI agents that set HomePort up, see
[Admin API for scripts and AI agents](Admin-API-for-scripts-and-AI-agents).

## Backups

*Admin > System > Backup & restore* (Admins only):

- **Backups on this server:** database copies made by hand, on a schedule, before every upgrade and before a restore.
  Secrets inside stay encrypted. The safety copy from before the newest restore is kept out of "keep the newest N", so
  you can always go back.
- **Encrypted export:** one `.hpbackup` file with the database, images and certificates, encrypted with your
  passphrase (at least 12 characters). Include the key ring only to restore on a new server; such a file is as
  sensitive as the whole data folder.
- **Restore** an export: HomePort checks the file strictly and rehearses the restore on a throwaway copy first, then
  applies it at the next start, keeping what it replaced.

A restore is careful about what comes back:

- Everyone signs in again: sessions, reset links and two-factor **recovery codes** are cleared, so make new recovery
  codes under *Account > Security* afterwards. API tokens come back as they were at the export, so revoke again any
  you revoked since.
- Stored secrets are protected again with this server's keys; the archive's keys never join them.
- Staging a restore and applying it both raise a [security alert](#security-alerts), so a restore nobody planned
  doesn't go unnoticed.
- HomePort never starts on a half-restored database: if the swap fails it puts the old database back, and if a later
  step fails it stops and says what's wrong. Fix the cause and start it again to finish.

Keep the database and `keys/` together and as safe as a password store. See [Configuration](Configuration#backups) and
[docs/backup.md](https://github.com/joshlove007/HomePort/blob/main/docs/backup.md).

## The container

The image runs as a non-root user with no shell or package manager; the example compose file adds a read-only root
filesystem, drops all capabilities and sets `no-new-privileges`. Publish its port on `127.0.0.1` only and put your
reverse proxy in front, and only trust that proxy's network for `X-Forwarded-*` headers. See
[Installation](Installation).
