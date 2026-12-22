# Chrome and local network access

Chrome now asks before a website talks to devices on your home network. If you open HomePort at a public address and
it shows an app by a LAN address, you may see that question. This page explains what it is and what to do.

## What you see

When HomePort's page came from a public address (`https://homepage.example.com` from outside, or any name that
resolves to a public IP) and it frames or calls a private address, such as a tab pointing at
`http://192.168.1.20:8989`, Chrome shows a permission prompt asking whether HomePort's address may **look for and
connect to any device on your local network**.

- **Allow:** Chrome lets the tab reach the app.
- **Block** or dismiss: the tab stays blank or shows an error, because Chrome stopped the request.

Chrome remembers the answer for HomePort's address, so people only see it once per browser.

This is Chrome's **Local Network Access** protection (it replaced an earlier attempt called Private Network Access).
It stops random websites from poking at routers and other devices on your network. Chrome only asks when a page from
a *public* address reaches a *private* one: if you open HomePort by a name that resolves to your LAN at home, or by
its LAN address, Chrome normally doesn't ask.

## What to do

From best to quickest:

1. **Don't use LAN addresses in tabs.** Give the app an address of its own through HomePort's
   [built-in gate](The-built-in-gate-and-forward-auth), or in one click with
   [the HomePort bar and app addresses](HomePort-bar-and-app-addresses). The tab then points at
   `https://sonarr.example.com`, Chrome has nothing to ask, and the app also works away from home, over https.
2. **Open the tab in a new window.** A tab that opens in its own window isn't framed by HomePort, so the prompt
   doesn't come from HomePort's page.
3. **Allow it.** HomePort is your own site, so allowing it is reasonable on your own devices. To change your mind
   later, click the icon to the left of the address in Chrome, open **Site settings**, and set **Local network** to
   Allow, Block or Ask.
4. **Managed browsers:** an IT admin can allow HomePort's address for everyone with Chrome's
   [`LocalNetworkAccessAllowedForUrls`](https://chromeenterprise.google/policies/local-network-access-allowed-for-urls/)
   policy, so nobody sees the prompt.

Homepage cards aren't affected: HomePort's server fetches their data, not the browser.

## More from Chrome

- [New permission prompt for Local Network Access](https://developer.chrome.com/blog/local-network-access) (Chrome
  blog)
- [Local Network Access](https://developer.chrome.com/docs/modern-web-guidance/guides/security/local-network-access)
  (Chrome for Developers)
