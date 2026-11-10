# Transport

Servers exchange bytes in two ways:

* through one or more **relay nodes**: general purpose MQTT brokers that every server connects to as a client. They carry the announcements of
  the rooms, the introductions, the frames of links that have no direct connection, and the signalling of direct connections;
* through a **direct link**: a WebRTC data channel connection between two servers, used for their frames when it can be opened.

The relay nodes only see what is published on their topics: announcements are signed but readable (their content is public by design, see
[Rooms and presence](Rooms-and-Presence)); everything two servers say to each other is encrypted end to end ([Links](Links)).

## Relay nodes

A server connects to every relay node of its list (the reference implementation allows up to 8 nodes). The list is the player's setting; the
reference client starts with:

```
wss://relay1.is4.site/mqtt
wss://relay2.is4.site/mqtt
wss://broker.hivemq.com:8884/mqtt
wss://broker.emqx.io:8084/mqtt
```

Two servers can meet only through a node they both use. A server SHOULD stay connected to all its nodes at once: an announcement is published on
every node that is up, and a frame to a peer goes through whichever node the [route](Routes-and-Network-Time) to that peer uses.

The connection to a node is MQTT version 3.1.1 (protocol level 4), in the reference client over WebSocket (`ws://` or `wss://`), with these
settings:

| Setting | Value |
|---|---|
| client identifier | `p2p-` followed by the first 16 characters of the server's inbox (below) |
| clean session | yes |
| keep alive | 30 seconds |
| last will | topic: the server's gone topic; payload: the will (below); QoS 1; not retained |
| reconnection | after 3 seconds, doubled after each failure up to 60 seconds, back to 3 seconds once connected |

Nothing is ever published retained.

### Topics

Every topic of a server begins with its *scope prefix*: `/realm/<realm>` for a realm, `/realm/<realm>/shard/<hex>` in a private shard (see
[Identity and cryptography](Identity-and-Cryptography#private-shard)). `<realm>` is the decimal number of the realm the server's player plays on:
players meet only players of the same realm.

| Topic | Subscribed by | Published by | QoS | Content |
|---|---|---|---|---|
| `<prefix>/inbox/<inbox>` | the owner of the inbox | anyone who sends to that server | 0 or 1 (below) | a wrapped message (below) |
| `<prefix>/gone/<inbox>` | every server that knows the owner | the broker (the owner's last will), or the owner before a clean disconnect | 1 | the will envelope |
| room names ([Rooms and presence](Rooms-and-Presence#room-names)) | the servers in the room | the servers in the room | 0 | an envelope |

The **inbox** of a server is a random 128-bit value made when the server starts its session, written as 32 hexadecimal characters. A new session
(a new login of the player) has a new inbox. The server subscribes to its own inbox topic and to its rooms with QoS 0, and to the gone topic of
every peer it knows with QoS 1. After a reconnection it subscribes to all of them again (the reference client then uses QoS 0 for all), and
announces itself again in every room.

### Messages sent to an inbox

What a server publishes on another server's inbox topic is wrapped so that the receiver knows which inbox sent it:

| Field | Type | Meaning |
|---|---|---|
| kind | `u8` | 0: a frame; 1: a signal of the direct link |
| length | `u8` | the length of the next field |
| from | bytes | the sender's inbox, as its 32 ASCII hexadecimal characters |
| data | `rest` | a frame ([Links](Links) and introductions in [Rooms and presence](Rooms-and-Presence#introductions)), or a signal (below) |

A frame of the reliable link channel (channel 0) and every introduction and signal is published with QoS 1; a frame of the unreliable channel
(channel 1) with QoS 0. A wrapped message shorter than 3 bytes, or whose `from` does not fit, is dropped.

### The last will

When a server connects to a node, it gives the node its *will*: an [envelope](Rooms-and-Presence#envelope) signed by the server at the start of
its session, in the room named by its gone topic, whose payload is an announcement of type 3 (gone) with the inbox and the session identifier
([Rooms and presence](Rooms-and-Presence#announcements)) and an empty presence. The broker publishes it when the connection is lost. A server that
stops in order publishes the same bytes on its gone topic itself (QoS 1) on every node before it disconnects, because a broker does not publish
the will of a clean disconnect.

A server that receives a will for a peer checks it like any envelope (except for its age, which is the age of the session) and accepts it only if
its inbox and session match the ones it knows for that peer. A will means "gone from this node": the peer is forgotten only when no other node
carries it and no direct link to it is open.

## Direct links

A direct link is a WebRTC peer connection between two servers, with two data channels:

| Label | Options | Carries |
|---|---|---|
| `r` | ordered, reliable | frames of link channel 0 |
| `u` | unordered, no retransmissions (`maxRetransmits` 0) | frames of link channel 1 |

Each message of a data channel is one frame, as it is, without the wrapping of the inbox (the connection knows the peer). A frame of channel 1
is sent on `r` when `u` is not open. The direct link is usable when `r` is open.

The server with the **lower character identifier** offers the direct link (creates the connection and both channels, and sends the offer). It
offers when a link to the peer is wanted and the direct link is not open, and again after 1, 2 and 5 minutes and then every 10 minutes while
the peer is reached only through relay nodes. A connection that has not opened `r` within 20 seconds is given up. The reference client uses the
STUN server `stun:stun.l.google.com:19302` unless the player configured others, and keeps at most 80 direct connections.

### Signalling

The offer, the answer and the ICE candidates travel as signals: wrapped inbox messages of kind 1 whose data is a UTF-8 JSON object, published on
every node that is up.

| Signal | Object |
|---|---|
| offer | `{"t": "offer", "sdp": <session description>, "id": <text>}` |
| answer | `{"t": "answer", "sdp": <session description>, "id": <text>}` |
| ICE candidate | `{"t": "ice", "c": <candidate>, "id": <text>}` |

`<session description>` is the JSON form of `RTCSessionDescription` (`type` and `sdp`), `<candidate>` the JSON form of `RTCIceCandidate`. `id` is a
random text that identifies the signal: since a signal is published on every node, a receiver ignores an `id` it has seen (the reference client
remembers the last 512).

A server accepts signals only from inboxes of peers it knows (whose gone topic it watches). An offer replaces any connection to that peer that
exists. Candidates that arrive before the remote description is set are kept and added after it.

The signals are not signed: a direct link carries the same encrypted frames as a relay, and its frames are accepted only if they open with the
link's keys, so a forged signal can at most make a direct link fail.
