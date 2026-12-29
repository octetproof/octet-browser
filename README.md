<p align="center">
  <a href="https://octetproof.com">
    <img src="assets/banner.png" alt="octet-browser: country verdicts for web sessions" width="100%">
  </a>
</p>

<div align="center">

**Find out which country a web session is operating from, and how far to trust that answer, without asking the user for any permission.**

[![Release](https://img.shields.io/github/v/release/octetproof/octet-browser?style=flat-square&label=release)](https://github.com/octetproof/octet-browser/releases) [![Edge](https://img.shields.io/badge/edge-Linux%20amd64%20%7C%20arm64-3b82f6?style=flat-square)](#downloads) [![Docs](https://img.shields.io/badge/docs-browser-a0b80a?style=flat-square)](https://octetproof.com/docs/browser/) [![License](https://img.shields.io/badge/license-Octet%20Browser-3b82f6?style=flat-square)](LICENSE) [![Stars](https://img.shields.io/github/stars/octetproof/octet-browser?style=flat-square)](https://github.com/octetproof/octet-browser)

[![Website](https://img.shields.io/badge/website-octetproof.com-0a0a0a?style=for-the-badge)](https://octetproof.com) [![Docs](https://img.shields.io/badge/docs-octet%20browser-a0b80a?style=for-the-badge)](https://octetproof.com/docs/browser/) [![Quickstart](https://img.shields.io/badge/start-quickstart-e85d75?style=for-the-badge)](https://octetproof.com/docs/browser/getting-started/quickstart/)

</div>

> [!IMPORTANT]
> **Octet proves; you decide.** Octet Browser returns a verdict for each web session.
> It does not block, allow or change anything on your site or on your servers. Your
> backend fetches the verdict from Octet and decides what happens to the request:
> allow, challenge or log. If your backend ignores the verdict, nothing is enforced.

## What it is

Many services have to know where a user is before they allow something: a trade from a
sanctioned country, a withdrawal from a jurisdiction you aren't licensed in, content
outside its rights region. An IP address is easy to mask with a VPN or a proxy, and a
location the browser reports is only as trustworthy as the browser.

Octet Browser returns a **verdict** for each session, with three fields:

| Field | Meaning |
|---|---|
| `country` | The ISO 3166-1 alpha-2 code of the country the session is operating from, for example `"DE"`. Absent when Octet could not determine one. |
| `confidence` | From `0` to `1`: how certain Octet is of `country`. |
| `alarm` | `none`, `low`, `medium` or `high`: how strongly the session's signals contradict `country` or suggest the connection is masked. |

- **No prompts by default.** It asks for location, and for motion on iPhones, only if you
  set its `ask` option or call `requestPermissions()`. It never asks for camera,
  microphone or notifications permission.
- **First-party.** You serve the collector script from your own site, and it sends
  what it collects only to an edge you run on your own infrastructure.
- **The browser never gets the verdict.** Your backend fetches it from Octet directly,
  so a user can't read or change it.
- **Signed.** Each verdict carries a signed token. You, or your auditor, can check later
  that a stored verdict came from Octet unchanged, with Octet's public key.

## Get access

Octet Browser is self-serve, and free for your first 1,000 active users each month,
with no credit card ([pricing](https://octetproof.com/pricing/)):

1. Sign up for an Octet Account at
   [account.octetproof.com/signup](https://account.octetproof.com/signup?product=browser)
   with your work email, and accept the Browser License Agreement.
2. Octet emails you your licence token, the downloads and the quickstart.
3. Add the licence token to your edge's configuration. In the
   [Octet Portal](https://account.octetproof.com/portal/) (sign in at
   [account.octetproof.com/sign-in](https://account.octetproof.com/sign-in)), create the read
   tokens your backend uses.

## Downloads

Every version is on the [Releases](https://github.com/octetproof/octet-browser/releases)
page. Install the collector and the edge from the same release. Each release contains:

| File | What it is |
|---|---|
| `octet-collector.js` | The browser script, for a `<script>` tag |
| `octet-collector.js.sri` | Its Subresource Integrity hash, for the `integrity` attribute |
| `octet-collector.mjs` | The same script as an ES module |
| `octetproof-collector-<version>.tgz` | The npm package: `npm install <release URL of this file>` |
| `octet-edge-linux-amd64`, `octet-edge-linux-arm64` | The edge, a single static binary you run on your own Linux host |
| `SHA256SUMS` | Checksums for every file in the release |
| `SHA256SUMS.sig`, `SHA256SUMS.pem` | The signature over `SHA256SUMS` and its certificate |

## Quick start

An integration has three parts: the edge, the collector on your page, and your
backend. The [Quickstart](https://octetproof.com/docs/browser/getting-started/quickstart/)
walks through all three with a small Node.js server.

**1. Run the edge** on a Linux host with a public IP address and a DNS name, such as
`octet.example.com`, with your licence token, client certificate and signing key. The
edge must accept the browser's connection itself: no CDN, proxy or HTTP load balancer in
front of it, because they replace the browser's connection with their own (a passthrough
layer 4 load balancer is fine). See
[Deploy the Edge](https://octetproof.com/docs/browser/integration/deploy-edge/).

**2. Serve the collector from your site** and start it when the page loads. Your backend
creates a new, unguessable `sessionRef` for each page view and gets a one-time
challenge for it from Octet:

```bash
curl -s -X POST https://geo.octetproof.com/v1/challenge \
  -H "Authorization: Bearer $OCTET_READ_TOKEN" -H 'content-type: application/json' \
  -d '{"sessionRef":"<sessionRef>"}'
```

```json
{ "challenge": "v4.public.…", "exp": 1791000600 }
```

The challenge is valid for 10 minutes and works for one collection. Your backend keeps
the `sessionRef` in the user's server-side session, and writes it and the challenge
into the page it serves:

```html
<script src="/static/octet-collector.js"
        integrity="<contents of octet-collector.js.sri>" crossorigin="anonymous"></script>
<script>
  octet.start({
    apiUrl: 'https://octet.example.com',
    sessionRef: '<sessionRef, written by your backend>',
    challenge: '<challenge, written by your backend>',
  });
  // When the user acts: await octet.ready(), then tell your backend.
</script>
```

**3. Fetch the verdict on your backend**, with the `sessionRef` from the user's
server-side session, and apply your policy:

```bash
curl -s "https://geo.octetproof.com/v1/verdict/<sessionRef>?waitMs=5000" \
  -H "Authorization: Bearer $OCTET_READ_TOKEN"
```

```json
{ "country": "GB", "confidence": 0.9, "alarm": "none", "deviceKey": "dk1_…", "token": "eyJhbGciOi…" }
```

> [!TIP]
> Follow [Embed the Collector](https://octetproof.com/docs/browser/integration/embed-collector/)
> and [Fetch the Verdict](https://octetproof.com/docs/browser/integration/fetch-verdict/)
> for the full detail, including the npm package and your CSP.

## How it works

```text
  1. the user's browser          2. your edge                     3. Octet
 ┌─────────────────────┐ HTTPS  ┌──────────────────────┐ mutual  ┌──────────────────────┐
 │ the collector,      │ ─────► │ octet-edge on your   │  TLS    │ computes the verdict │
 │ served by your site │        │ infrastructure signs │ ──────► │ and signs it         │
 └─────────────────────┘        │ and forwards         │         └──────────┬───────────┘
                                └──────────────────────┘                    │ verdict + token,
                                                                            │ fetched with your
                                ┌─────────────────────────┐                 │ read token
                                │ 4. your backend checks  │ ◄───────────────┘
                                │ the verdict, then       │
                                │ decides: allow, step up │
                                └─────────────────────────┘
```

The collector encrypts each collection to Octet before it leaves the browser. Your edge
adds what it sees on the connection, signs the result and forwards it over mutual TLS
with your licence token. The edge answers the browser with `{ "ok": true }` and nothing
else. The logic that turns a collection into a verdict runs only on Octet's servers. See
[How It Works](https://octetproof.com/docs/browser/concepts/how-it-works/).

## Reading the verdict

| `alarm` | Meaning | What your backend might do |
|---|---|---|
| `none` | Nothing contradicts `country`. | Act on `country`. |
| `low` | A minor inconsistency with no sign of masking, such as a traveller. | Act on `country`. Don't block on `low` alone. |
| `medium` | The connection appears masked, for example by a VPN or proxy. | Don't trust `country`: step up or refuse. |
| `high` | The connection is masked, or the device is in a country under comprehensive sanctions. `country` is still where the user is. Sanctioned regions inside a country, such as Crimea, are not reliably detected. | Step up or refuse. |

An absent `country` means unknown, not a pass. Which action fits each answer is yours
to decide. See [Verdicts](https://octetproof.com/docs/browser/concepts/verdicts/).

> [!WARNING]
> **Read the verdict on your backend, never in the browser.** Anything the browser
> reports can be changed by the user. Fetch the verdict with the `sessionRef` from your
> server-side session, and check its signed `token` before you store it, as described
> in [Verify the Signed Token](https://octetproof.com/docs/browser/integration/verify-token/).

## Verifying the download

This repository's `sign-release.yml` workflow signs `SHA256SUMS` with
[Sigstore](https://www.sigstore.dev/) keyless signing when a release is published, so
the signing certificate names that workflow and the exact release tag. To check a
release yourself, download its files into one directory and run
([cosign](https://docs.sigstore.dev/cosign/system_config/installation/)):

```sh
V=v1.12.8
IDENTITY="https://github.com/octetproof/octet-browser/.github/workflows/sign-release.yml@refs/tags/$V"
cosign verify-blob --signature SHA256SUMS.sig --certificate SHA256SUMS.pem \
  --certificate-identity "$IDENTITY" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS                       # must print "Verified OK"
shasum -a 256 -c SHA256SUMS        # every file must print "OK"
```

A signature from any other workflow, repository or tag fails the `cosign` step. In the
page, the `integrity` attribute makes the browser refuse a collector that differs from
the released one. Keep the version you installed and its checksum with your deployment
records.

## Documentation

- [Octet Browser docs](https://octetproof.com/docs/browser/): concepts, integration
  guides and the reference.
- [Quickstart](https://octetproof.com/docs/browser/getting-started/quickstart/): from
  your licence to a verdict on your backend.
- [Network and CSP](https://octetproof.com/docs/browser/reference/network/): the hosts
  the collector and edge talk to.
- [Integrity and Audit](https://octetproof.com/docs/browser/concepts/integrity/) and
  [Privacy and Data](https://octetproof.com/docs/browser/concepts/privacy/).
- [`CHANGELOG.md`](CHANGELOG.md): changes that affect your integration.
- [octet-verify](https://github.com/octetproof/octet-verify): checks a stored verdict
  token offline, with `octet-verify browser-verdict`.

## About this repository

This repository holds the release files (under Releases), the changelog and this
README. It contains no source code. Each release is published by Octet's release
pipeline and tagged with its version. For questions about an integration, email
[developer@octetproof.com](mailto:developer@octetproof.com) with the `sessionRef` and
the time of the request. Never send a licence token, read token or private key.

## Security

Report a vulnerability privately to security@octetproof.com. See
[SECURITY.md](SECURITY.md).

## License

Use of Octet Browser is governed by the
[Octet Browser licence agreement](https://octetproof.com/terms/browser/). See
[LICENSE](LICENSE).
