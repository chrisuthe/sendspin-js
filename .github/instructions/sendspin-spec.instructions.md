---
applyTo: "**"
---
<!-- sendspin-pack: spec 1.0.0-rc1@671a34d408 · sha256 35f81d489246e520cf9435b8addd6089b88aaf220bf8e1952bc9243b6bf6f789 -->

# Sendspin spec compliance

This repository implements the Sendspin protocol as a client with the `player@v1`, `controller@v1`, `metadata@v1` role(s), checked against the Sendspin specification at `1.0.0-rc1` (commit `671a34d408`). The text of every part of the spec that applies here is in the `sendspin-spec-review` skill (`.claude/skills/sendspin-spec-review/`); read the file it points to before raising or dismissing a spec finding.

## When to raise a spec finding

Only for what this pull request introduces or makes worse in protocol behaviour: anything that changes what the implementation sends, accepts, or does in response to the protocol, including user-visible client behaviour the spec or the implementation guide defines (volume and mute, output delay, availability, pairing flow, device naming), wherever that code lives, UI code included.

Do not raise a spec finding:

- on changes to styling or layout, build, packaging, docs or tests only;
- for a gap that was there before this pull request, or a deviation this repository documents on purpose;
- for a `MAY` or `OPTIONAL` item;
- where the spec is ambiguous or silent: say so instead of guessing.

## How to report one

Name the spec section and its BCP 14 level, quote the requirement, and say what the change does instead. Word a `MUST` or `MUST NOT` violation as must-fix and a `SHOULD` or `SHOULD NOT` one as should-fix. Text from the implementation guide is never a requirement: raise it only as a suggestion and say it is non-normative. The spec outranks the guide; both sit alongside this repository's own conventions and review instructions.

## Duties most often got wrong

- The specification deliberately leaves out things that are better done by the server or that are not ready. Announcements and chimes, lyrics, playlists and native source selection have all been discussed and may arrive as new roles. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/roles.md)
- A player MUST NOT report `available: true` until its time filter has converged enough to begin scheduling playback. A source MUST NOT report `available: true` until its time filter has converged enough to timestamp captured audio. (spec, MUST NOT: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/messaging.md)
- The effective playback speed MUST stay within ±0.5% of normal speed, measured as a sliding average over 150 ms. (spec, MUST: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/roles/player/v1.md)
- The error is the absolute difference between when a sample actually plays in the client's local clock and the local time the time-filter predicts for that sample's server timestamp, minus the configured [`output_delay_ms`](#client--server-clientstate-player-object). Each client is responsible for maintaining its own synchronization with the server's timestamps. - **Accuracy floor:** In steady state, implementations MUST keep this error within ±1 ms. (spec, MUST: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/roles/player/v1.md)
- Clients SHOULD convert volume to a linear amplitude (the gain applied to samples, where 1.0 is full scale and 0 is silent) as `amplitude = (volume / 100)^1.5`. To avoid audible clicks, clients SHOULD apply volume changes over a short ramp. (spec, SHOULD: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/roles/player/v1.md)
- `volume` and `muted` are independent: a volume change (via [`server/command`](../../messaging.md#server--client-servercommand) or a group volume command) MUST NOT clear the mute state. (spec, MUST NOT: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/roles/player/v1.md)
- Clients MUST persist `output_delay_ms` locally across reboots and server reconnections. (spec, MUST: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/roles/player/v1.md)
- A client MUST be able to store at least 5 pairing records; more is allowed. When a pairing completes at capacity, the client MUST evict an existing record so that the new record persists - a pairing never fails for lack of record storage. (spec, MUST: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/pairing.md)
- Clients MUST continue processing `stream/start`, `stream/clear`, and `stream/end` while unavailable, since those messages may have been sent before the server received the availability update. (spec, MUST: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/messaging.md)
- The **X25519 keypair**. The `client_id` is derived from it, so regenerating the key makes the device a stranger to every server that knew it. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/client/index.md)
- On client-initiated setups, after a lost connection reconnect with exponential backoff, starting at one second and doubling to a 30 second cap, with no limit on retries. (implementation guide, non-normative: https://github.com/Sendspin/sendspin-audio.com/blob/8fa421decc22edce7da4beef59607b4d43d6a935/src/build/guide/client/index.md)
- Use `output_delay_ms`. `static_delay_ms` is its old name, from before the spec renamed it. (spec: https://github.com/Sendspin/spec/blob/671a34d408581fc25ea56b3528a4a3f13e3be901/roles/player/v1.md)
