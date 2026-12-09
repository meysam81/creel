<p align="center">
  <img src="icons/icon-128.png" alt="" width="96" height="96">
</p>

<h1 align="center">Creel</h1>

<p align="center">
  <strong>Record the JSON API responses a site makes while you browse, and download them as one ZIP: real data for fixtures, mocks and reverse-engineering, with no proxy and no devtools export.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/creel/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/creel/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/creel/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/creel?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/creel?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/creel"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://chromewebstore.google.com/detail/jngfalgkjpgejpdhoimhkckkpofkjehm"><img alt="Chrome Web Store version" src="https://img.shields.io/chrome-web-store/v/jngfalgkjpgejpdhoimhkckkpofkjehm?label=chrome%20web%20store&logo=googlechrome&logoColor=white&style=flat-square"></a>
  <a href="https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3"><img alt="Manifest V3" src="https://img.shields.io/badge/manifest-v3-4285F4?logo=googlechrome&logoColor=white&style=flat-square"></a>
  <a href="#privacy"><img alt="Data stays in your browser" src="https://img.shields.io/badge/data-stays%20in%20your%20browser-2ea44f?style=flat-square"></a>
</p>

To mock an API or work out how a site talks to its backend, you usually need a proxy, or a pile of
copy-pasted responses from the devtools Network tab. Creel is a Chrome extension that does it while
you click around: press Record on a site, browse as usual, and press Download ZIP. You get one
`.json` file per response, plus an index of the request behind each one.

```text
shop.example.com-2026-12-09-1000/
  products.json
  cart.json
  products-2.json
  _requests.json
```

That is the shape of a real ZIP, built by Creel's own ZIP code from three sample requests. The
files are named after the last part of each URL.

## Install

[**Add Creel from the Chrome Web Store**](https://chromewebstore.google.com/detail/jngfalgkjpgejpdhoimhkckkpofkjehm),
open the site you want to record and click the Creel icon. It needs Chrome 123 or newer.

Prefer not to use the store? Each [release](https://github.com/meysam81/creel/releases/latest)
has a `creel.zip`: unpack it, open `chrome://extensions`, turn on Developer mode and choose
**Load unpacked**.

## Use it

1. Open the site you want to record and click the Creel icon. The first time,
   Creel shows what it keeps and asks you to press **I understand**.
2. Press **Record**. The first time on a site, Chrome asks you to let Creel
   access it. Tabs of that site that are already open start recording right
   away.
3. Browse as usual, in as many tabs of that site as you like. The badge counts
   the captured responses.
4. Press **Stop** to pause. **Record** on the same site carries on with the same
   session.
5. Press **Download ZIP** whenever you like. **Clear** (available while stopped) deletes the
   session.

Creel holds one site at a time: to record another site, download or clear the first one.

The ZIP holds one folder, named after the site and the time. In it is a `.json` file per
response, named after the last part of its URL (repeats become `name-2.json`, `name-3.json`, ...),
and `_requests.json`, which lists the URL, method, request body, status, page and time behind each
file.

## What gets captured

`fetch` and `XMLHttpRequest` responses in the recorded site's pages (the top
frame of each tab, not embedded frames), when the request goes to the same site
and the body is a JSON object or array. Same site means the same registrable domain under the
[public suffix list](https://publicsuffix.org/), so `api.example.co.uk` matches
`shop.example.co.uk` but not `other.co.uk`, and `a.github.io` does not match `b.github.io`. Request bodies are kept when they are
text; form data, files and streams are not. Responses larger than 32 million characters (about
32 MB) are counted as skipped. Nothing else is recorded: images, video, audio, fonts, PDFs and archives are
never read, and other sites' requests, WebSockets and iframes are left out.

## Privacy

Last updated 2026-11-05. Creel is published by Developer Friendly OÜ.

**What Creel handles.** Only while you press Record on a site, Creel reads the
JSON responses that the pages of that site receive from the same site. For each
one it keeps the response body, the request URL (query string included), the
request method, the request body when it is text, the status, the address of the
page that made the request, and the time. It also keeps the site you chose and
the state of the recording. A response or a request body can hold whatever the
site returns or sends, including personal data (names, email addresses) and
credentials (a recorded login holds the password or token that was sent). Creel
does not look inside them, redact them or pick anything out.

**What it is used for.** Only to build the ZIP you ask for, and to show a count
and the latest file names in the popup. Nothing else uses it.

**Where it goes.** Nowhere. Creel makes no network request of its own, has no
account, no analytics and no server. All of it stays on your device, in your browser's
extension storage (IndexedDB and `chrome.storage`), until you press **Clear**.
The ZIP is saved to your Downloads folder, in `creel/`, when you press
**Download ZIP**. Creel does not encrypt the stored data or the ZIP: anyone with
access to your browser profile or to the file can read it. What you do with the
ZIP is up to you.

**Permissions.** Creel asks Chrome for access to one site at a time, when you
press Record. Without that access it reads nothing.

**Consent.** Before your first recording the popup tells you what Creel keeps
and asks you to press **I understand**. Chrome also asks you to let Creel
access the site.

**How to delete it.** Press **Clear** in the popup to delete the recorded
responses. Delete the ZIP files from `Downloads/creel/` yourself. Removing the
extension deletes everything Creel stores in the browser.

**Limited Use.** Creel's use of information it receives from the sites you
record adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq),
including the Limited Use requirements. It is used only to provide Creel's
single purpose, recording a site's JSON API responses and downloading them as a
ZIP. It is not transferred to anyone, not used or transferred for advertising,
not sold, and no person at Creel reads it, because it never leaves your device.

**Contact.** Questions, or a request about your data: open an issue at
<https://github.com/meysam81/creel/issues> or write to
contact@developer-friendly.blog.

## Sponsors

[![GitHub Sponsors](https://img.shields.io/badge/GitHub-Sponsors-ea4aaa?logo=github)](https://github.com/sponsors/meysam81)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/meysam)
[![Patreon](https://img.shields.io/badge/Patreon-support-F96854?logo=patreon&logoColor=white)](https://patreon.com/meysam81)

## Contributing and security

Bug reports and fixes are welcome: [CONTRIBUTING.md](CONTRIBUTING.md) covers building from source.
Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE).

---

If Creel saved you a proxy setup, a [star](https://github.com/meysam81/creel) helps other people
find it.
