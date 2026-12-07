# Security

## Reporting a vulnerability

Report a suspected vulnerability privately to **security@octetproof.com**. That
includes a verdict token that verifies when it should not, a collection Octet accepts
twice or under the wrong `sessionRef`, a way to read or change a verdict from the
browser, a read token that reaches another licence's verdicts or device records, a
request that crashes the edge or runs code on it (partners run the edge facing the
internet), and any flaw in how the collector or the edge handles keys, tokens or
certificates. Include the Octet Browser version, the browser and OS for a collector
issue, the `sessionRef` and the time of an affected session if you have them, and the
smallest steps that show the problem. Do not disclose it publicly until it has been
triaged.

## What the release signature covers

The `cosign` check in the README confirms that `SHA256SUMS` was signed by this
repository's `sign-release.yml` workflow for exactly that release tag. The checksum
check then confirms that each release file is the one listed in that signed file, and
the `integrity` attribute makes the browser refuse a collector that differs from it.

The release files are not reproducible builds. The signature and the checksums are
how you check them.

## What a verdict establishes

A verdict's signed `token` shows that Octet issued it, that `country`, `confidence` and
`alarm` are unchanged, and which `sessionRef` and time it belongs to. Fetch the verdict
on your backend and check the token there, as described in
[Verify the Signed Token](https://octetproof.com/docs/browser/integration/verify-token/),
before you act on it. Never act on anything the browser reports.
