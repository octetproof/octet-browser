# Changelog

All notable changes to Octet Browser are listed here. Each version's files are on the [Releases](https://github.com/octetproof/octet-browser/releases) page, and the [docs](https://octetproof.com/docs/browser/) describe every option.

## [1.12.9]

- **Fewer false alarms when a phone changes network during a check.**
- No collector change. No edge change needed.

## [1.12.8]

- **Sign up and the portal are now on the Octet Account.** Sign up at [account.octetproof.com/signup?product=browser](https://account.octetproof.com/signup?product=browser), sign in at [account.octetproof.com/sign-in](https://account.octetproof.com/sign-in) and find the portal at [account.octetproof.com/portal/](https://account.octetproof.com/portal/). The old sign-up and portal links redirect there.
- **Sanctions follow OFAC's comprehensive programmes.** Syria is no longer treated as an embargoed country, because OFAC revoked its Syria programme in 2025. Cuba, Iran, North Korea and the Crimea, Donetsk and Luhansk regions of Ukraine still are. Visitors linked to Syria now get fewer high alarms.
- No collector change. No edge change needed.

## [1.12.7]

- **People living abroad are no longer placed in the country they come from.** Some device settings show where a device was set up, which is often where its owner is from, not where they are. Octet no longer names a country from those settings alone. Someone from Iran who lives in Germany and uses a VPN was reported in Iran with a high alarm; they are now reported with their network's country and a medium alarm, and without a VPN they pass with no alarm. A device that really is in another country is still reported there.
- **More precise borders.** Small territories, enclaves and border towns now get the right country, among them Vatican City, Gibraltar, Ceuta and Melilla, Baarle-Hertog, Büsingen, Campione d'Italia, Llívia and Point Roberts. Gibraltar is reported as its own country, GI.
- **Overseas regions have their own country codes.** French Guiana (GF), Réunion (RE), Martinique (MQ), Guadeloupe (GP), Mayotte (YT), Bonaire, Sint Eustatius and Saba (BQ), Svalbard and Jan Mayen (SJ), Christmas Island (CX) and the Cocos (Keeling) Islands (CC) are reported with their own ISO 3166-1 code, as IP geolocation databases list them, instead of France, the Netherlands, Norway or Australia. If your rules compare the verdict's country with a list, add these codes where you need them.
- **Disputed areas use ISO codes.** Crimea is reported as Ukraine (UA), the Golan Heights as Syria (SY) and Western Sahara as EH, as ISO 3166-1 and IP geolocation databases list them.
- No collector change. No edge change needed.

## [1.12.6]

- **Fewer false VPN or proxy alarms on phones.** Some honest visitors on mobile networks, T-Mobile US among them, were marked as masked. They now pass.
- **Steadier Tor detection after a restart.** Octet recovers its list of Tor exits within minutes when a source is briefly unavailable.
- The collector has a small fix. Updating it is optional, because Octet's servers apply the fix either way. No edge change needed.

## [1.12.5]

- **iCloud Private Relay users stay unmasked.** Octet now refreshes Apple's list of Private Relay addresses every day, so a visitor using Private Relay is no longer read as using a VPN when Apple adds new relay addresses.
- **Device position kept under 2 minutes, hard.** When you ask for the device's position, Octet now discards it no more than 2 minutes after receiving it, on every path, as the terms promise.
- No collector change. No edge change needed.

## [1.12.4]

- **Active devices in your usage.** Octet now counts the distinct browsers that pass a check on your site each month, so the portal can show your active devices. Nothing is sent or stored on the device for this, and verdicts and tokens are unchanged.
- No collector change. No edge change needed.

## [1.12.3]

- **Device position for every licence.** Any licence can now ask for the device's position in a session, with `"location": true` on `POST /v1/challenge`. You no longer need to ask us to enable it, and the challenge no longer answers `location_not_allowed`. Sessions that don't ask get the same verdict and token as before. See [Device Position](https://octetproof.com/docs/browser/integration/device-position/).
- No collector change. Update your edge when convenient.

## [1.12.2]

- **Device position, per licence.** Your backend can ask Octet for the device's position in one session, with `"location": true` on `POST /v1/challenge`. That session's verdict reply then carries `location`, and its token is version 5. The coordinates and their accuracy come only when Octet's spoofing check passed (`check` is `clean`). Otherwise `location` carries `check` alone. Octet turns this on per licence, so ask us to enable it. Sessions that don't ask get the same verdict and token as before. See [Device Position](https://octetproof.com/docs/browser/integration/device-position/).
- **Verify version 5 tokens with octet-verify 1.14.0 or later.**
- No collector change. Update your edge when convenient.

## [1.12.1]

Nothing changes in how you call Octet: the challenge, the verdict reply and the token are the same as in 1.11.0. Update the collector and your edge when convenient.

- **The collector reads the location over the whole check.** When the user has already allowed your site to use their location, the collector now keeps reading it for as long as the rest of the check runs, instead of once. This adds no time to the check. It still never shows a permission prompt unless you set `ask` or call `requestPermissions()`.
- **Your edge can pass a verdict read on to Octet.** Your backend can call `GET /v1/verdict/:ref` on your own edge, with the same read token, and the edge forwards it to Octet.
- **From 7 January 2027 the transparency log also records licence-list entries.** Verify with octet-verify 1.13.0 or later, because older versions refuse them and a release check will fail.
- The collector file is about 15 KB larger.

## [1.11.0]

Nothing changes in how you call Octet: the challenge, the verdict reply and the token are the same as in 1.10.0. Update the collector and your edge when convenient.

- **The collector uses the location permission your site already has.** When the user has already allowed your site to use their location, the collector reads it. On phones it also reads the motion sensors where the browser allows it without asking. It never shows a permission prompt on its own.
- **New collector option `ask` and function `requestPermissions()`, both optional.** To let the collector show the browser's location prompt, and the motion prompt iPhones need, pass `ask: { location: true, motion: true }` to `start()` or `verify()`. The prompts then appear on the user's next tap or click on your page, and the answer applies to the next check. To prompt from your own button instead, call `octet.requestPermissions()` in its click handler, before `start()`.
- The collector file is about 30 KB larger.

## [1.10.0]

Nothing changes in how you call Octet: the challenge, the verdict reply and the token are the same as in 1.9.1. Update the collector and your edge when convenient.

- The edge now gives up on a slow connection to Octet after a set time, and keeps more connections to Octet open, so one slow request no longer holds up the others. It also closes a browser's idle connection after two minutes. Nothing to configure.
- The collector file is about 3 KB larger.

## [1.9.1]

Nothing changes in how you call Octet: the challenge, the verdict reply and the token are the same as in 1.8.1. The edge you run is unchanged, so only the collector has a new version. Update it when convenient.

- **New collector function `settled()`.** It resolves once the collector has finished sending everything for the latest check, whether that check succeeded or failed. It rejects only if `start()` was never called. If your page starts a check and then navigates away soon after, await `octet.settled()` first. Using it is optional, and `verify()`, `start()` and `ready()` work as before.
- The collector file is about 5 KB larger, and the ES module build about 7 KB.

## [1.8.1]

A maintenance release. The collector and the edge you run are unchanged from 1.8.0, so there's nothing to update or change.

- Octet now accepts the read tokens the licence portal issues from the week of 9 November 2026. The tokens you use today keep working until the portal replaces them; when it does, use the new ones as before.

## [1.8.0]

Nothing changes in how you call Octet: the challenge, the verdict reply and the token are the same as in 1.7.0. Update the collector and your edge when convenient. If your site sets a strict Content Security Policy, read the collector item first.

- **New collector option `cspNonce`.** The collector now runs a short check in a hidden, sandboxed frame with an inline script, removed again within a second. On a page with a nonce-based CSP, pass the page's nonce: `octet.verify({ apiUrl, sessionRef, challenge, cspNonce })` (or `start()`). Without it the collector uses the nonce of a script already on the page. If your page uses Trusted Types and lists its policies in `trusted-types`, add `octet-collector` to the list. With a hash-only CSP, or when the policy is left out, the check is skipped quietly and nothing else changes. The docs' Network and CSP page has the full table.
- The collector file is about 11 KB larger (4.5 KB gzipped).
- The edge includes an updated network library with security fixes. Nothing to configure.

## [1.7.0]

Nothing changes in how you call Octet: the collector's options, the verdict reply and the token are the same as in 1.6.0. Update the collector and your edge when convenient.

- **New: prove you hold your edge's signing key.** The licence portal now asks you to prove each edge signing key you register (**Edge configuration → Signing keys → Prove**). On the edge box, run `octet-edge prove-key --challenge <the challenge from the portal>` with the edge's usual key settings, and paste the one line it prints into the portal. Keys registered before this step can be proven the same way.
- **New: keep the signing key off the edge's disk in plain form.** Instead of `EDGE_SIGNING_KEY`, the edge can read its key from a file encrypted to the host's TPM (`EDGE_SIGNING_KEY_FILE` with a systemd credential), or sign in your cloud key service (`EDGE_SIGNING_KMS`, AWS KMS or Google Cloud KMS, Ed25519). Set only one of the three. The edge README shows the steps.
- **Changed:** if the edge can't sign a forward (for example its cloud key service is unreachable), it now answers the browser with `503` and `edge_signing_failed` and sends nothing to Octet. Before, it sent the forward unsigned, which Octet refused.
- When your edge serves HTTPS itself, it now also sends Octet two numbers about how steady the browser's connection was during the check, with no personal data. Mention it in your privacy notice as needed.
- The challenge your backend gets from `POST /v1/challenge` is about 360 characters longer. Pass it to the collector as before.

## [1.6.0]

Nothing changes in how you call Octet: the collector's options, the challenge, the verdict reply and the token are the same as in 1.5.0. Update the collector and your edge when convenient.

- Your edge now serves HTTP/2 when it serves HTTPS itself. Nothing to configure.
- When your edge serves HTTPS itself, it now also sends Octet a fingerprint of how the browser opens its TCP and HTTP/2 connections, with no personal data, like the TLS fingerprint since 1.5.0. Mention it in your privacy notice as needed.
- Octet's root-signed manifest (`/.well-known/octet-browser-manifest.json.jws`) gets a new edition that also lists Octet's licence keys. Its format (`typ`, `v: 1`) is unchanged, so a verifier that checks 1.5.0's manifest checks this one too.
- Reminder: Octet moves its verdict-token key into a hardware security module shortly after this release, so tokens become `ES256`, as announced in 1.5.0. If you verify tokens, make sure you accept `ES256` by then.

## [1.5.1]

A maintenance release. The collector and the edge you run are unchanged from 1.5.0, so there's nothing to update or change. You can stay on 1.5.0.

## [1.5.0]

**Recommended:** pin Octet's root keys. Octet now signs one manifest that lists every key it uses, with an offline root key that is never on a server. If you verify tokens, check that the token's key is listed in that manifest (`/.well-known/octet-browser-manifest.json.jws`), verified with the root keys from the docs. Then even someone in control of Octet's servers can't make you accept a key Octet didn't sign. The docs show how.

**Action needed:** accept `ES256` verdict tokens. Octet is moving its verdict-token key into a hardware security module, which signs with ECDSA P-256 (`alg: ES256`) instead of Ed25519 (`alg: EdDSA`). The key set lists both while older tokens are still valid. If you verify tokens, take the algorithm from the key the `kid` names: `ES256` for an `EC` key, `EdDSA` for an `OKP` key. The Node and Python examples in the docs show how.

**Action needed:** every report your edge forwards must now carry a valid edge signature. Octet refuses one without it with `401` and `edge_signature_required`. If you set up your edge's signing key with 1.4.0, nothing changes. If not, follow the 1.4.0 steps below before you update.

**Action needed:** your backend must now get a one-time challenge from Octet for each check and pass it to the collector. Without one, Octet refuses the report with `401` and `challenge_required`.

- When your backend creates the `sessionRef` for a page, it calls `POST https://geo.octetproof.com/v1/challenge` with `{"sessionRef": "…"}` and your read token (`Authorization: Bearer octet_read_…`, the same token you read verdicts with). You can also call your edge at `POST /v1/challenge`, which passes the request to Octet unchanged. The answer is `{"challenge": "…", "exp": …}`.
- Pass it to the collector: `octet.verify({ apiUrl, sessionRef, challenge })` (or `start()`). The collector refuses to start without it.
- A challenge works for one report, within 10 minutes, for that `sessionRef` only. A retry, or a page left open longer, needs a new one. Octet answers a reused challenge with `409` and `challenge_spent`, and an expired one with `401` and `challenge_expired`.
- This stops an old report from being replayed, and ties each report to the session your backend created.
- The verdict reply now carries a `deviceKey`: the same browser gets the same value on your license, and a different one on every other license, so it lets you recognise a returning browser and links nothing across Octet customers. It is also signed in the token, whose `typ` is now `octet-browser-verdict+jwt;v=2`; accept `;v=1` too for tokens issued before. The value changes when the browser's own key does (cleared site data, a private window, or Safari's 7-day storage limit). Mention it in your privacy notice as needed.
- When your edge serves HTTPS itself, it now also sends Octet a fingerprint of the browser's TLS connection, with no personal data. Nothing to configure. Mention it in your privacy notice as needed.
- Verdict tokens no longer carry `clientNet`, the hash of the user's network, because it could be reversed to the network. Instead, send the user's IP as your backend saw it with the challenge request (`{"sessionRef": "…", "clientIp": "…"}`). The token then carries `clientNetMatch`: `true` when the report came from that network (the same /24, or /48 for IPv6), `false` when not. Octet keeps only a keyed tag of the network in the challenge. If you checked `clientNet`, check `clientNetMatch` instead.
- Verdict tokens now carry a `chain`: hashes of each signed step of the session, so you (or an auditor) can show that a verdict answers the exact challenge your backend got, and came through your edge. The token's `typ` is now `octet-browser-verdict+jwt;v=3`; accept `;v=2` and `;v=1` too. Keep the challenge token with the verdict to check it later; the challenge keys are at `/.well-known/browser-challenge-jwks.json`. Optional: set `EDGE_CHAIN_LOG=1` on your edge to log the matching hashes for every forward.
- Verdict tokens you store stay verifiable after Octet changes its signing key. `/.well-known/browser-verdict-jwks-archive.json` lists every key Octet has signed with and when it was in use. The regular key set still lists only the current key.

## [1.4.0]

**Action needed:** give your edge a signing key and register it in the Octet Portal when you update the edge. Octet is turning on required edge signatures, and an edge without a registered key then gets `401` with `edge_signature_required`.

- The edge now signs each report it forwards to Octet with its own key, covering the report and what the edge measured. To set it up:
  1. On the edge server, run `openssl rand -base64 32` and put the result in the edge's environment as `EDGE_SIGNING_KEY`. The key never leaves the server.
  2. Start the edge. It logs `S2 signing on: kid=… ed25519 public key=…`.
  3. In the Octet Portal, open your license, then the **Edge certificates** tab, and register the `kid` and public key under **Edge signing key**. You can hold up to 3 keys at once, for a rotation overlap.
- Octet refuses a forward with an invalid signature, or a signature from a key registered for another license, with `401`.
- You can revoke an edge signing key in the portal. Octet refuses it within about a minute, with `401` and `edge_key_unknown`.
- The signing key is separate from the edge's client certificate. Both are needed.
- The edge no longer sends a `User-Agent` of its own when the browser sent none.
- A malformed report now gets `400` with `missing_fields` instead of a server error.
- Fewer wrong countries for some users behind a VPN.

## [1.3.0]

**Breaking:** update the collector and the edge together, from this release. Octet now accepts only sealed reports and only edges with a client certificate for your license.

- Reports from the collector are now encrypted in the browser to an Octet key, so your edge and the network see only ciphertext, and a copy of a report accepted recently is refused.
- Octet accepts only reports from this collector version or later. A 1.2.0 collector gets `400` with `unsealed_bundle`.
- The edge connects to Octet only over mutual TLS, with a client certificate for your license, and refuses to start without one. A 1.2.0 edge gets `401` with `client_cert_required`.
- The collector needs a secure context (https). On a plain http page it now fails at once with a clear error.
- The collector keeps a key for your site in the browser's IndexedDB (database `octet`). Mention it in your privacy notice as needed.
- Get your edge's client certificate yourself in the Octet Portal: open your license, then the **Edge certificates** tab, paste your certificate request and download the certificate. You can hold up to 3 at once, for more hosts or for a renewal overlap.
- You can revoke a single edge certificate in the portal without replacing your license. Octet refuses a revoked certificate within about a minute, with `403 client_cert_revoked`.
- The published collector files are scrambled, which makes them harder to read. The script is about 100 KB, or about 36 KB gzipped, and still needs no `unsafe-eval`.
- The edge now sends `{"t":"hello"}` and `{"t":"done"}` messages on `/v1/ws`. If you run a proxy or your own tooling on that path, let them through.
- Verdicts are harder to influence from the browser.
- Sessions through iCloud Private Relay keep the user's own country, and aren't treated as masked.
- In `full` mode, `ready()` can take up to about 4.5 s on some connections.

## [1.2.0]

First public release.

- The browser collector and the edge service are downloaded from this repository's releases. No package registry or access token is needed.
- Three collection modes: `full`, `lite` and `passive`. No mode asks the user for any permission, and the collector only contacts your edge and Octet's own network hosts.
- Verdicts carry a country, a confidence and an alarm level that works the same way for every country.
- Your backend reads verdicts with read tokens you create in the Octet Portal, and each verdict comes with a signed token your backend can verify offline.
- The edge now reports errors from Octet instead of hiding them.
- Allow `worker-src blob:` in your Content Security Policy. The collector still works without it, but its results are better with it.
