# Node messages

The plaintext of every [data frame](Links#data) is a message: a `u16` type followed by its body. Types 1 to 15 belong to the node (the part of a
server that runs rooms and links); types 16 and up are [game messages](Game-Messages). A type that a server does not know is ignored.

| Type | Name | Channel | Body |
|---|---|---|---|
| 1 | ping | 1 | `u32` probe number, `i64` t1 |
| 2 | pong | 1 | `u32` probe number, `i64` t1, `i64` t2, `i64` t3 |
| 3 | bye | 0, outside the reliable channel | none |
| 4 | (reserved) | | |
| 5 | presence | keyed | `blob` (at most 16384): the [presence](Rooms-and-Presence#presence) |
| 6 | reliable | 0 | `u64` sequence, then a whole message (type and body) |
| 7 | acknowledgement | 1 | `u64` cumulative, `u64` early |
| 8 | keyed | 1 | `u64` key, `u64` version, then a whole message (type and body) |
| 9 | keyed acknowledgement | 1 | `u16` count, then count pairs of `u64` key and `u64` version |
| 16 and up | game messages | in a reliable or keyed message | |

A game message MAY also arrive directly in a data frame of channel 1 (unreliable, unordered); the reference implementation sends every game
message either in the reliable or in the keyed channel.

## Ping and pong

Pings measure the routes ([Routes and network time](Routes-and-Network-Time)) and the clock offset. A ping carries a probe number and `t1`, the
sender's network time when it was sent. The receiver answers at once, on the route the ping came by, with a pong that carries the same probe
number and `t1`, and `t2 = t3 =` its own network time when it received the ping. The sender computes, with `t4` its network time when the pong
arrives:

```
round trip = (t4 - t1) - (t3 - t2)
offset     = ((t2 - t1) + (t3 - t4)) / 2        (the peer's network time minus its own)
```

## Presence

A server sends its [presence](Rooms-and-Presence#presence) to every linked peer when the link comes up and whenever it changes, on the keyed
channel with the key `0xFFFF000000000001`. The receiver takes it as the peer's current presence, exactly as if it had come in an announcement.

## The reliable channel

What travels in the reliable channel of a link arrives once and in order, whatever route carried each frame.

**Sender.** Messages are numbered from 1 in the order they are queued. Each one is sent in a *reliable* message (type 6) on channel 0, with its
number. A message that has not been acknowledged is sent again after a timeout:

```
base    = 1000 ms while no round trip is known, else 2 × round trip + 100 ms, held between 300 ms and 8000 ms
timeout = base × 2^min(attempts, 4), at most 8000 ms
```

At most 256 messages or 256 KiB are in flight (sent and not acknowledged); further messages wait in the sender's queue (the reference
implementation drops messages beyond 8192 waiting ones and logs it).

**Receiver.** The receiver delivers messages in order of their numbers: the next expected one at once, followed by any that arrived early and now
follow in order. A number below the expected one, or one already held, is a duplicate and is dropped. A number more than 512 beyond the expected
one, or one that arrives while more than 512 KiB are held early, is dropped too (the sender will send it again). After any reliable message,
duplicates included, the receiver owes an acknowledgement:

| Field | Meaning |
|---|---|
| cumulative | every message up to this number has arrived (the expected number minus one) |
| early | bit i set: message `cumulative + 2 + i` has arrived early |

The acknowledgement (type 7) is sent on channel 1. The sender forgets every message up to `cumulative` and every message the bits name.

Both sides start the channel anew (numbers from 1, nothing held) every time the link's keys are made.

## The keyed channel

The keyed channel carries state: what a newer message makes useless is never waited for. Each message has a *key*, a number the sender chooses
to name one stream of state (the movement of its player, the state of one creature...), and a *version*. Keys are local to the sender and to the
link: the receiver does not interpret them, it only compares versions of the same key.

**Sender.** The version is a counter of the link that grows by one with every keyed message the sender queues, whatever the key. The sender keeps,
for each key, only the newest message that has not been acknowledged: a newer message of the same key replaces the waiting one. It sends each
message in a *keyed* message (type 8) on channel 1, and sends it again after a timeout:

```
base    = 1000 ms while no round trip is known, else 2 × round trip + 100 ms, held between 300 ms and 2000 ms
timeout = base × 2 after the first resend, at most 2000 ms
```

The message of a key is forgotten when a keyed acknowledgement names that key with a version at least as high. The reference implementation
keeps at most 8192 keys waiting.

**Receiver.** A keyed message is delivered when its version is higher than the last delivered version of its key, and dropped otherwise. Every
keyed message, delivered or not, is acknowledged: the receiver collects, for each key, the highest version received, and sends them in keyed
acknowledgements (type 9) on channel 1, at most 100 pairs in one.

Keyed messages are not ordered with each other or with the reliable channel. Both sides start the channel anew every time the link's keys are made.

## Keys in use

The keys are the sender's choice; these are the ones of the reference implementation, listed so that the traffic can be read:

| Key | Stream |
|---|---|
| 1 | the movement of the player ([Characters](Characters#movement)) |
| 2 | the snapshot of the player ([Characters](Characters#snapshot)) |
| 3 | the state of the player as a party member ([Party](Party#member-state)) |
| 4 | the quest log of the player ([Quests](Quests#quest-log)) |
| `0x3FFF000000000001` | the list of creatures the sender decides near the receiver ([Creatures](Creatures#creature-list)) |
| `0x4000000000000000` and up | the state of one creature or summon ([Creatures](Creatures)) |
| `0xFFFF000000000001` | the presence |
