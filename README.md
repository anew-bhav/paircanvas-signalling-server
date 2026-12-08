# PairCanvas signalling server

WebSocket signalling server for PairCanvas, which pairs two devices into a shared room and
connects them peer-to-peer over WebRTC. The server only brokers the connection: it admits
members to a room and relays SDP offers, answers and ICE candidates between them. Canvas
data never passes through it.

Kotlin, Ktor (Netty), kotlinx.serialization. Deployed on Render.

Android app: [paircanvas](https://github.com/anew-bhav/paircanvas).

## Design

The server is built around one idea: **losing a socket is not the same as leaving.** Mobile
networks drop connections constantly, so the server separates noticing a dropped socket from
giving the member's slot away.

- **Membership is keyed by device, not by socket.** A device that reconnects reclaims its slot,
  so it is never told the room is full by its own stale session.
- **Resume tokens prove ownership.** Device IDs are visible to both peers, so reclaiming a slot
  needs a token that only its owner received (in `welcome`, never in the broadcast state).
- **Fast detection, slow eviction.** WebSocket pings detect a dead connection within seconds
  and mark the member `away`. The slot is held for a two-minute grace period before a reaper
  releases it. A false "away" is cheap; a false eviction forces a re-pair.
- **Full snapshots, not events.** Every membership change broadcasts the whole `roomState`, so
  a lost message is repaired by the next one.
- **Epochs fence stale negotiation.** The server bumps an epoch on every membership change and
  drops offers, answers and ICE candidates from earlier epochs instead of relaying them.
- **Versioned protocol.** Clients send `protocolVersion` on join; a mismatch is rejected
  explicitly instead of failing silently on undecodable messages.

## Protocol

All messages are JSON over `/ws`, tagged by `type`.

| Direction | Message | Purpose |
| --- | --- | --- |
| client → server | `join` | Join or rejoin a room (`roomId`, `deviceId`, `resumeToken`, `protocolVersion`) |
| client → server | `leave` | Leave on purpose; frees the slot immediately |
| server → client | `welcome` | Private join acknowledgement with the resume token |
| server → client | `roomState` | Full membership snapshot with presence and epoch |
| server → client | `rejected` | Terminal: `roomFull`, `badResumeToken` or `protocolMismatch` |
| peer ↔ peer | `offer`, `answer`, `ice` | WebRTC negotiation, relayed within the current epoch |

The wire types live in [`SignalingMessage.kt`](src/main/kotlin/SignalingMessage.kt), which is
shared verbatim with the [Android client](https://github.com/anew-bhav/paircanvas).

## HTTP endpoints

- `GET /health`: liveness check
- `GET /rooms/{roomId}`: whether a room exists and how many members it has
- `GET /join/{roomId}`: invite link that opens the app via `paircanvas://join/{roomId}`

## Running

```bash
./gradlew shadowJar
PORT=8080 java -jar build/libs/*.jar
```

Requires JDK 21. Pushes to `main` deploy to Render through `.github/workflows/deploy.yml`.
