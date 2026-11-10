# Rooms and presence

A *room* is a topic of the relay nodes under which servers that may want to see each other meet: the servers whose players stand on the same piece
of a map, play in the same instance, are in the same party or chat channel. A server joins the rooms its player's situation calls for, announces
its player in each of them, and learns of the other servers from their announcements. Rooms only bring servers together; everything else goes over
[links](Links).

## Room names

Every room name begins with the scope prefix (`/realm/<realm>`, or the prefix of a [private shard](Identity-and-Cryptography#private-shard)).

| Room | Name | Joined while |
|---|---|---|
| world tile | `<prefix>/world/<map>/<x>_<y>` | the player is on an open map (below) |
| instance | `<prefix>/world/<map>/i<hex of 16 bytes>` | the player is inside an instance |
| zone channel | `<prefix>/zone/<map>/<zone>/<name>` | the player is in a zone chat channel (General, Trade, ...) |
| party | `<prefix>/party/<hex>` (private) | the player is in a party |
| custom channel | `<prefix>/chan/<hex>` (private) | the player is in a custom chat channel without a password |
| pair | `<prefix>/pair/<hex>` (private) | the two characters are friends, one follows the other, a transfer between them is open, or they met in this session |

Numbers are written in decimal. A server is in at most 600 rooms.

**World tiles.** On a map that is not an instance, the server joins the rooms of the tiles that the four points `(x ± r, y ± r)` around its player
fall into, where `r` is the map's visibility distance (at least 100 yards); that is one to four tiles. The tile of a point is

```
tile x = max(0, trunc(32 - x / 533.3333))
tile y = max(0, trunc(32 - y / 533.3333))
```

(the grid of the game, see `ComputeGridCoord` in
[GridDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Grids/GridDefines.h)). The tile room names its `x` first.

**Instances.** Inside an instance the server joins only the room of the instance: its hexadecimal part is the instance key of the
[presence](#presence) as 8 little endian bytes followed by 8 zero bytes.

**Zone channels.** `<name>` is the channel's base name (the part before `" - "`, as in `General - Elwynn Forest`) in lower case, with `/`, `#`, `+`
and space replaced by `_`. `<zone>` is the zone the player is in.

### Private rooms

A private room is named and authenticated from a secret that only its members know:

```
salt        = scope prefix (ASCII), followed by the shard key in a private shard
name        = "<prefix>/<kind>/" || hex(HKDF(secret, salt, "p2p room name " || kind, 16))
room key    = HKDF(secret, salt, "p2p room proof " || kind, 32)
```

| Kind | Secret |
|---|---|
| `party` | the 16 bytes of the party identifier ([Party](Party)) |
| `chan` | `"channel:"` followed by the channel's name in lower case |
| `pair` | the X25519 agreement of the two accounts' agreement keys (32 bytes), then the lower of the two character identifiers, then the higher one |

Knowing a room's name gives no power over it: every envelope in a private room carries a MAC with the room key, and envelopes without the right MAC
are dropped.

## Envelope

What is published in a room, sent as an introduction, or left as a last will is an envelope:

| Field | Type | Meaning |
|---|---|---|
| format | `u8` | 1 |
| room | `str` (at most 512) | the room (or the inbox topic, or the gone topic) it is said in |
| time | `i64` | network time of the saying |
| sender | certificate | the sender's character ([certificate](Identity-and-Cryptography#certificate)) |
| payload | `blob` (at most 65536) | an announcement (below) |
| signature | `blob` (at most 64) | Ed25519 signature by the sender's account key |
| mac | `key` | in a private room: HMAC-SHA256 with the room key; elsewhere 32 zero bytes |

The envelope MUST end where its MAC ends. The signature and the MAC are computed over the same bytes:

```
signed = "p2p envelope" || str(room) || i64(time) || sender id || blob(payload)
```

A receiver accepts an envelope only if: it decodes; its `room` is the topic it arrived on (for an introduction, the receiver's own inbox topic);
the certificate is valid; the signature verifies; in a private room the MAC is right; the sender is not of the receiver's own account; its time is
within 120 seconds of the receiver's network time (the will excepted); and it has not been seen before. An envelope is identified by
`SHA-256(sender id || i64(time) || signature)`; the receiver remembers those of the last four minutes. A copy that arrives through another relay
node is not processed again, but tells the receiver that this node carries the sender too.

## Announcements

The payload of an envelope is an announcement:

| Field | Type | Meaning |
|---|---|---|
| type | `u8` | 1: here; 2: leaving; 3: gone |
| inbox | `str` (at most 128) | the sender's inbox |
| session | `id` | a random value made with the inbox, the same for the whole session |
| room | `str` (at most 512) | the room the announcement is about |
| presence | `blob` (at most 16384) | the sender's [presence](#presence); empty in a "gone" |

* **Here** is published when a server joins a room, again in every room every 30 seconds, and in all rooms of a node when the connection to it is
  made again.
* **Leaving** is published in a room the server leaves, and in every room when it stops.
* **Gone** is only the content of the last will ([Transport](Transport#the-last-will)).

An announcement with an empty inbox is dropped. A "here" about a room the receiver is not in is ignored.

### Introductions

A server that hears a "here" from a server that is new to it (a new character, or a new inbox or session of a known one), or that it did not yet
know in that room, answers it directly: it sends an *introduction* to the sender's inbox. An introduction is a frame whose first byte is the
ASCII letter `E` (0x45), followed by an envelope whose `room` is the receiver's inbox topic and whose payload is a "here" about the same room. The
introduction goes by the relay node that brought the announcement.

The receiver of an introduction treats it as an announcement that answers it. The first time a server receives such an answer from a peer, it
answers it once more with an introduction of its own, so that both sides know the other answered. A server that ignores a player (its ignore list)
neither answers nor processes its announcements.

### In touch

A server considers a peer *in touch* when a link to it is up, or when they share a room and the peer has answered one of its announcements. "In
touch" is the one meaning of "online" for everything the player sees: the friends list, the party frames, the members of a chat channel.

### Forgetting a peer

A peer that has no link up and has not announced itself for 90 seconds is forgotten when it shares no room with the server any more, or when no
relay node and no direct link carries it. A peer whose will arrives is forgotten as described in [Transport](Transport#the-last-will).

## Presence

The presence is what a server tells about its player to everyone in its rooms and to every linked peer: enough for others to decide whether they
want a link, without anything private. It is the payload's `presence` field and the body of the node message *presence*
([Node messages](Node-Messages#presence)).

| Field | Type | Meaning |
|---|---|---|
| version | `u8` | the protocol version: 4 |
| map | `u32` | the map the player is on |
| instance key | `u64` | 0 on an open map; else the key of the instance |
| phase mask | `u32` | the player's phase mask |
| zone, area | `u32`, `u32` | the zone and area the player is in |
| x, y, z | `f32` × 3 | the player's position |
| party | `id` | the party identifier, or zero |
| level | `u8` | the player's level |
| status | `u8` | bit 0: away, bit 1: busy |

A server SHOULD send a new presence when any field changes (the reference implementation looks twice a second). A peer whose presence has another
version is listed but never linked to.

### Instance key

The instance key names the copy of an instance a player is in, so that the members of a party meet in the same copy:

```
in a party: h = SHA-256(party id || u32(map))
alone:      h = SHA-256(character id || u32(local instance number) || u32(map))
key         = (first 8 bytes of h, as a little endian u64) | 1
```

The key is computed when the player enters the instance and kept for as long as that copy exists on the server: a player who joins a party while
inside keeps the key of the copy it is in until it enters again.

## Who links to whom

A server wants a link to a peer (and opens one, see [Links](Links)) when the peer's presence is of its own version and any of these holds:

* a link to the peer is *needed* for a moment: a whisper, a mail, a trade or another transfer is addressed to it, or a friend list change is to be
  told to it;
* they share a party room, a custom channel room or a zone channel room;
* they share a world or instance room, their phase masks have a common bit, and their instance keys are equal.

Before the peer's presence has arrived, sharing any room is enough to want a link. A link that is not wanted any more is closed after 5 seconds.
A server never links to a player its player ignores, and ignores everything from it.
