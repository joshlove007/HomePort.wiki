# Sign-in and SSO

How people sign in to HomePort, and how HomePort signs them in to the apps behind it. Admin pages: *Admin > Sign-in*.

![Single sign-on providers](https://raw.githubusercontent.com/joshlove007/HomePort/main/docs/screenshots/admin-signin-sso-light.png)

## The sign-in page

*Sign-in > Sign-in* sets the layout when single sign-on buttons exist:

- **Single sign-on first**, with the password form behind a "Sign in with a password" link (the default look in the
  screenshots),
- **Password form first**, or
- **Single sign-on only**. `/signin?local=1` always shows the password form, so an Admin can still get in.

The same page sets the title and text, a background image, links for "forgot password" and "create account", how long
"remember me" lasts, and how many failed attempts lock an account and for how long. Public announcements show above the
form.

## Local accounts

Every account can have a HomePort password (at least 8 characters, stored with ASP.NET Core Identity's PBKDF2 hasher).
People manage their own account under *Account*: profile and picture, password, **two-factor sign-in** with an
authenticator app and recovery codes, linked sign-ins, and **Sessions**, where they can sign out other devices.

Admins add, edit and remove people on *People > Users*, and can reset someone's password or two-factor sign-in from
the person's menu. Without a working sign-in at all, the `admin` command does the same from the server
([docs/admin-cli.md](https://github.com/joshlove007/HomePort/blob/main/docs/admin-cli.md)).

Optional extras, all off by default: password reset by email, self-registration, and invite codes
([Plugins](Plugins#invites)). See
[docs/email-and-self-service.md](https://github.com/joshlove007/HomePort/blob/main/docs/email-and-self-service.md).

## LDAP and Active Directory

*Sign-in > Sign-in*, "Sign people in with a directory".

| Setting | Notes |
| --- | --- |
| Check passwords against | **HomePort accounts only**, **The directory, then HomePort accounts**, or **The directory only** |
| Directory type | Active Directory, OpenLDAP or FreeIPA |
| Servers | One or more, such as `ldaps://dc1.example.com, ldaps://dc2.example.com` |
| Security | **LDAPS** or **StartTLS**. The server certificate is checked; upload your directory's CA on the same page, or install it with `admin set-ldap-ca`. |
| Base DN, bind prefix and suffix | How a user name becomes the name HomePort binds with (`EXAMPLE\alice`, `alice@example.com`, `uid=alice,ou=people,...`) |
| Lookup account (optional) | Sign-in itself binds **as the person signing in** and never needs it. If you set one, its password is stored encrypted (the secret `ldap.bindPassword`, write-only) and HomePort uses it for profile photos, the connection test, *Test as user*, the scheduled refresh of directory attributes and groups, and the directory groups page. |

**Test LDAP** on the page checks the connection with a test user. Someone the directory accepts who has no HomePort
account yet gets one in the default group.

**Directory group mapping** (the *Directory groups* link on *Sign-in* and *Groups*, `/admin/signin/directory-groups`) gives directory
accounts their HomePort group from their directory groups: `memberOf`, groups that list the person, AD's nested groups
and primary group. The most privileged match wins. A move up to Co-Admin or Admin ends the account's other sessions;
the last active Admin is never moved out of the group.

## OpenID Connect

*Sign-in > Single sign-on*. Providers with presets: **Microsoft Entra ID**, **Synology SSO Server**, **Authentik**,
**Keycloak**, **Pocket ID**, **Zitadel**, **Google**, and **Other OpenID Connect** for anything else. Each provider page
has the discovery URL (or the tenant for Entra), the client id, the scopes, the group claim and a **Test discovery**
button.

The redirect URI to register at the provider is shown on the provider page:

```text
<HomePort__PublicUrl>/api/v2/oidc/<provider>/callback
```

for example `https://homepage.example.com/api/v2/oidc/entra/callback`. It's the same path Organizr used, so an existing
app registration keeps working.

**How HomePort proves itself** (the client credential):

- **A certificate HomePort makes** (Entra, recommended): HomePort creates a key pair, keeps the private key in
  `/config/keys` and gives you the public `.cer` to upload to the app registration under *Certificates & secrets*.
  It's valid two years. There's no client secret to leak.
- **A client secret**, typed in (write-only) or read from a file such as `file:/run/secrets/oidc_client_secret`.
- **Nothing**, for a public client that uses PKCE alone.

### New accounts and linking

- **Create an account on someone's first sign-in**, in the group the mappings give, or a default group.
- **Link a first sign-in to the account with the same verified email.** Never for Admin or Co-Admin accounts: admins
  link their own identity with **Link my account** on the provider card, or an Admin uses `admin link-oidc`.
- People can link and unlink providers from their own account page.

### Group mappings

Map an identity-provider group (by name or id, from the group claim, usually `groups`) to a HomePort group. Mappings
can be global or per provider. Choose what happens when several match (first match or most privileged), and whether
the group is updated on every sign-in or only when the account is created. "Who goes where" under the mappings
explains the result in words, and you can try it with someone's groups before saving.

### Straight to a provider

"Send the sign-in page straight to a provider" skips the sign-in page and goes to one provider.
`/signin?local=1` still shows the password form.

## Signing in to other apps (app sign-on)

*Sign-in > App sign-on* signs people in to apps when they sign in to HomePort, so those apps don't ask again. All three
need `HomePort__CookieDomain` so the app's host gets the cookie, except where the gate hands it over.

| App | How |
| --- | --- |
| **Jellyfin** | HomePort signs in to Jellyfin (with the person's password, or Quick Connect for single sign-on users) and hands the session to Jellyfin's web client through the `jellyfin_credentials` cookie, which the [Organizr SSO plugin for Jellyfin](https://github.com/joshlove007/jellyfin-plugin-organizr-sso) reads. Behind the built-in gate, Jellyfin's host also gets its own copy through a quick round trip to HomePort, so the shared cookie can be short-lived. |
| **Seerr / Overseerr** | Someone who linked their Plex account is signed in to a Plex-backed Seerr with their Plex token, whichever way they signed in to HomePort. Otherwise Seerr's Jellyfin or local sign-in with their password, then an optional fallback account. Seerr's session cookie is reissued on the shared domain. |
| **Plex** | Each person links their Plex account once (Plex's own PIN sign-in) on their account page; HomePort keeps the token encrypted. This only signs Plex Web in when Plex is served under HomePort's own address (for example `https://homepage.example.com/plex/web/`), because Plex Web keeps its token in its own site's storage. |

The details and the trade-offs, honestly stated, are in
[docs/sso.md](https://github.com/joshlove007/HomePort/blob/main/docs/sso.md).

## Where the sign-in cookie lives

HomePort's own sign-in cookie only ever goes to HomePort's address, even with `HomePort__CookieDomain` set, so the
other apps under your domain never receive it. Apps still know who you are:

- behind **forward auth** or an nginx gate, through the Organizr-compatible cookie on the parent domain;
- behind the **built-in gate**, through that cookie or a quick handshake with HomePort that gives the app's host a
  sign-in of its own.

Upgrading from an older version that put the session on the parent domain signs nobody out: HomePort moves the session
to the new cookie on the next visit. More in [Security](Security#sign-in-protection).

## Profiles

*People > Profiles* fills in people's pictures and attributes (display name, email and so on) from the directory or
the identity provider, and can refresh directory photos on a schedule.

## Coming from Organizr

The importer brings over Organizr's sign-in settings: the directory and the single sign-on providers with their
secrets. Organizr's password hashes are checked at the next sign-in and replaced with HomePort's. Old
sessions are not carried over unless you choose to, so everyone signs in once after the switch. See
[Migrating from Organizr](Migrating-from-Organizr).
