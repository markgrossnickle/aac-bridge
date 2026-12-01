# aac-bridge protocol, version 1

A tiny, transport-neutral way for an AAC (Augmentative and Alternative
Communication) app to tell other software what its user selects and says.
Status: draft. Breaking changes bump `v`; listeners ignore versions they do
not know.

## Envelope

Every message is one JSON object:

```json
{
  "protocol": "aac-bridge",
  "v": 1,
  "type": "symbol.select",
  "id": "4f0c2b9e-...",
  "session": "9a1d...",
  "seq": 7,
  "ts": 1761234567890,
  "source": { "app": "cboard", "version": "1.40.0", "lang": "en-US" }
}
```

| Field | Type | Meaning |
|---|---|---|
| `protocol` | `"aac-bridge"` | Lets listeners ignore every other message on a shared channel. |
| `v` | integer | Major version. This document is `1`. |
| `type` | string | One of the event types below. |
| `id` | string, 1 to 64 | Unique per message. Listeners drop repeats. |
| `session` | string, 1 to 64 | New random value each time the user turns sharing on. |
| `seq` | integer, 0 and up | Counts up by one per message within a session. A jump tells a listener it missed something. |
| `ts` | number | Sender clock, milliseconds since the epoch. |
| `source.app` | string | Sending app, lowercase, e.g. `cboard`. |
| `source.version` | string, optional | Sending app version. |
| `source.lang` | string, optional | BCP 47 tag of the language the user is communicating in. |

Unknown fields are ignored and dropped by conforming listeners.

## Symbol

A selectable item on a board (Cboard calls it a tile).

| Field | Type | Meaning |
|---|---|---|
| `text` | string, 1 to 500, **required** | The word or phrase **as the user sees it, in their language**. Never a translation key. |
| `key` | string, optional | A stable, language-independent identifier, e.g. `cboard.symbol.yes`. Lets games match across languages. |
| `id` | string, optional | The app's own id for this symbol. |
| `vocalization` | string, optional | What is spoken, when it differs from `text`. |
| `image` | absolute `http(s)` URL, optional | The symbol picture. Relative paths are invalid: the listener is on another origin. |

## Events

| `type` | Payload | When |
|---|---|---|
| `session.hello` | `capabilities: string[]` (see below) | Sharing was turned on. Always the first message of a session; repeated while sharing when the app advertises `session.heartbeat`. |
| `symbol.select` | `symbol`, `boardId?` | The user selected a symbol that adds to their message or speaks. |
| `board.change` | `boardId`, `fromBoardId?`, `symbol?` (the folder symbol) | The user opened another board. |
| `phrase.speak` | `text`, `symbols: Symbol[]` | The user spoke their composed message. |
| `session.bye` | none | Sharing was turned off. |

Limits: `symbols` holds at most 100 entries, ids and keys at most 128
characters, a whole message at most 64 KB.

Capabilities in `session.hello`:

| Capability | Meaning |
|---|---|
| `symbol.select`, `phrase.speak`, `board.change` | Event types the app may send. |
| `session.heartbeat` | The app repeats `session.hello` (same session, next `seq`) about every 10 seconds while sharing. A listener that hears nothing from it for about 35 seconds may treat it as gone, even without a `session.bye`. |
| `sharing.limited` | The user chose to share only the game's words (see Limited sharing). |

## Presence and joining late

"The channel is open" and "someone is sharing" are different facts. A game
must show "AAC connected" only for the second.

- **A listener that starts after sharing began** (a player moves from a hub
  into a game, opens a second game, reloads) must still learn that sharing is
  on. Senders with `session.heartbeat` repeat their hello, so any transport
  catches up within one interval. The relay also does it at once: when a
  listener authenticates while the paired sender is connected, the relay sends
  `{ "relay": "replay", "event": <the sender's latest session.hello> }`.
  Only the hello is kept and replayed, never a symbol, phrase or board.
  Listeners skip the stale check and gap detection for a replayed hello.
- **Relay presence.** On authentication, and whenever the sender connects or
  disconnects, the relay tells listeners
  `{ "relay": "presence", "sender": true | false }`. A sender that closes
  without `session.bye` (closed app, lost network) shows up here.
- **Pairing requests** (tap to allow) reach the game's listeners as
  `request` and `request-done` control messages; see Relay pairing.
- **Product states** a game can derive: *paired* (it holds a token), *reachable*
  (its relay connection is open), *sharing* (it has a hello for a live session
  and the sender is present), *ended* (`session.bye`, lost, or no longer
  present), *revoked* (the pairing is gone). The reference listener reports a
  transport's own state with `statusOf(name)` and presence with `presenceOf(name)`,
  separately from the overall channel status.

## Limited sharing

An AAC app may offer "share only the game's words". The game sends its word
list when it creates a pairing (`POST /pairings` with
`{ "vocabulary": ["go", "pop", ...] }`, up to 300 words of up to 64
characters), plus any stable symbol keys it knows (`"keys":
["cboard.symbol.go", ...]`, up to 300 keys of up to 128 characters). The
AAC app receives both with the claim. A symbol counts as one of the game's
words when its text or vocalization matches a word, or its key is in `keys`.
While limited, the sender:

- sends a `symbol.select` only if the symbol matches a word (by `text`,
  `vocalization` or the last segment of `key`, ignoring case and punctuation);
- sends no `board.change`;
- sends a `phrase.speak` with only its matching symbols, and `text` rebuilt
  from them;
- advertises `sharing.limited` in its hello.

The filtering happens on the AAC device, so unrelated speech never leaves it.
The user chooses; limited is the recommended default when a game supplied a
list.

## Transports

The envelope is the same on every transport.

| Transport | Use | Rules |
|---|---|---|
| `window.postMessage` | AAC app and game in one page (one embeds the other in an iframe). | Sender passes the game's exact origin, never `"*"`. Listener checks `event.origin` against an allow list. |
| WebSocket relay | AAC app and game on different devices, or in different native apps. | Paired first (below). The relay forwards sender to listeners only. Use `wss://` outside a LAN. |
| `BroadcastChannel` (`aac-bridge`) | Same origin only: development, or app and game served by one site. | None beyond same-origin. |

Native wrappers (for example an Android broadcast intent) may carry the same
JSON string unchanged.

### Local play without internet

A relay does not have to be on the internet. `node relay/server.js --serve
<built site>` runs the relay on a computer and also serves a built game site
and an example AAC page from it, so a game on that computer and an AAC device
on the same Wi-Fi pair and play with no internet. See `docs/local-play.md`.

### Planned transports

The envelope, pairing, consent and presence rules above stay the same; only
the carrier changes.

| Transport | Fits | Notes |
|---|---|---|
| Local relay in a native app | A tablet or TV app that should be the receiver with no laptop | The app runs the relay and advertises it on the network (DNS-SD). Needs native code on the receiving side. |
| WebRTC data channel | Two browsers on one network | Needs a signaling step (QR codes or a relay) before the direct link; a direct path is not guaranteed. |
| Bluetooth LE (custom GATT service) | Two native apps, or a native receiver and Chrome (Web Bluetooth) | Needs device roles, framing for messages larger than one packet, and the same pairing and revocation. |
| Controller adapter (Bluetooth HID) | Existing games that only know keys or gamepads | Not an aac-bridge transport: a separate mapper turns chosen words into controller input. Validate each platform before claiming support. |

## Relay pairing

Knowing a room name, or being on the same Wi-Fi, is not authorization, so the
relay has no rooms and nothing pairs by itself. Every pairing is chosen by a
person on the AAC side and confirmed on the game side.

1. The game calls `POST /pairings` and gets a one-time 6-digit `code` (valid
   10 minutes) and a secret `listenerToken`. Optional body fields:
   `vocabulary` (see Limited sharing), `name` (shown to AAC apps),
   `discoverable` (offer tap-to-allow, below), `remember` (see Remembered
   pairings). The game shows the code, ideally with a QR code of a pairing
   link, and keeps its dialog open.
2. The AAC app gets a secret `senderToken` (plus the game's `vocabulary`,
   `keys` and `name`) in one of two ways:
   - **Code.** The user types the code, or scans the QR, and the AAC app
     calls `POST /pairings/claim` with `{ "code" }`. A code can be claimed
     once; claims are rate limited.
   - **Tap to allow** (local relays only). The AAC app lists
     `GET /games` (games waiting in a discoverable pairing with their dialog
     open), the user taps one, and the AAC app calls
     `POST /pairings/request` with `{ "game", "app", "device" }`. The game
     hears `{ "relay": "request", "request": { "id", "app", "device" } }`
     on its socket and asks its user; it answers
     `{ "relay": "approve" | "deny", "request": "<id>" }`. The AAC app polls
     `GET /pairings/request/<id>` with `Authorization: Bearer <pollToken>`
     until it gets `{ "status": "approved", "senderToken", ... }` (handed out
     once) or `{ "status": "denied" }`. Requests expire after 2 minutes, a
     game has at most 3 pending, and `app` and `device` are self-reported:
     the game shows them, its user decides. Once a sender exists the pairing is
     no longer listed and its code stops working.
3. Each side opens a WebSocket to the relay and sends
   `{ "relay": "auth", "token": "..." }` as its first message. Tokens never
   appear in URLs. The relay answers `{ "relay": "ok", "role": "sender" | "listener" }`.
   Only the sender token may send; messages go to the listeners of that
   pairing only. The relay also sends listeners `presence` and `replay`
   control messages (see Presence and joining late).
4. Either side ends it with `DELETE /pairings` and `Authorization: Bearer <token>`.
   Both are disconnected (close code 4403) and both tokens stop working.
   Ordinary pairings expire (idle 30 minutes, at most 12 hours).

**Remembered pairings.** With `remember: true` a pairing lasts until someone
revokes it, or 90 days after it was last used. Both sides keep their tokens,
so after day one they reconnect with no pairing step at all. A relay with a
state file (local play keeps one by default) saves remembered pairings across
restarts, as token hashes only.

**Pairing links (QR codes).** `pairingLink({ relay, code })` makes
`<AAC page>#aac-pair=<code>&relay=<relay>`; `parsePairingLink()` reads it
back. Opening or scanning a link only fills in the code: the user still
confirms the connection and turns sharing on, and an AAC app should show which
relay it is about to use.

Close codes: 4401 bad or expired token, 4403 revoked, 4408 no authentication
in time, 4409 replaced by a newer sender connection.

## Delivery guarantees

Senders must not deliver anything after sharing is turned off: stopping
sharing discards anything not yet sent. Messages waiting on a slow connection
are dropped after a few seconds rather than delivered late, and listeners drop
selections more than a few seconds old (measured against the sender's clock
with the session's offset removed). Late commands act on a game state the
player no longer sees.

## Consent

Sharing is off by default, turned on by the user or their caregiver through a
visible control, shown while active, and turned off with one action. A link or
URL parameter alone must never turn sharing on or choose where it goes. See
`PRIVACY.md`.

## Not in version 1, planned

- Game to AAC app messages during play, for example offering the game's
  vocabulary as an Open Board Format board, or asking the app to show a
  board. (The word list sent at pairing covers limited sharing today.)
- Signed or encrypted messages for untrusted relays.
