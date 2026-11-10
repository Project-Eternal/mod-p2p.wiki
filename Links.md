# Links

A link is one encrypted, authenticated channel between two servers. Its frames travel through any relay node or the direct link
([Transport](Transport)); the link itself does not depend on the route, and a frame that arrives twice by two routes is recognized.

Every frame of a link begins with the ASCII letter `L` (0x4C) and a type byte:

| Frame | Bytes 0-1 | Purpose |
|---|---|---|
| hello | `L` 1 | the handshake: each side sends one |
| data | `L` 2 | an encrypted message |
| reset | `L` 3 | "I cannot open your frames": asks the other side to start the handshake again |

A frame whose first byte is `E` is an [introduction](Rooms-and-Presence#introductions), not a link frame. Anything else is dropped.

## Hello

| Field | Type | Meaning |
|---|---|---|
| tag | `u8`, `u8` | `L`, 1 |
| certificate | `blob` (at most 1024) | the sender's [certificate](Identity-and-Cryptography#certificate) |
| ephemeral key | `key` | a fresh X25519 public key of this handshake |
| nonce | `id` | 16 random bytes of this handshake |
| from | `str` (at most 512) | the sender's inbox |
| to | `str` (at most 512) | the receiver's inbox |
| time | `i64` | network time when the hello was made |
| signature | `blob` (at most 64) | Ed25519 signature by the sender's account key |
| proof | `blob` (at most 32) | in a private shard: 32-byte HMAC-SHA256 with the shard's proof key; elsewhere empty |

The hello MUST end where its proof ends. Signature and proof are computed over:

```
signed = "p2p hello" || sender id || ephemeral key || nonce || str(from) || str(to) || i64(time)
```

A server accepts a hello when the certificate is valid, `to` is its own inbox, `time` is within 120 seconds of its network time, the signature
verifies, the proof is right (in a private shard) or empty (in the public world), and the sender is not the server's own character. Because the
hello names the receiver's inbox and is signed together with the ephemeral key, it cannot be replayed to another server or another session, and
in a private shard it cannot be made without the shard identifier.

A server keeps sending the same hello bytes (the same ephemeral key and nonce) until the handshake is restarted. It sends its hello when it wants
a link to a peer, and in answer to a hello of a peer it wants (or has already sent a hello to). A hello from a server it has not heard announce is
checked first and then makes that server a known peer. A hello is sent again every 3 seconds until a data frame of the link has opened, each time
through another of the routes that exist to the peer, so that one dead route cannot hold the link back.

If a peer that already completed a handshake sends a hello with another ephemeral key, it has started again: the server forgets its keys, makes a
new ephemeral key and nonce, and answers with a new hello. A hello that repeats the one already received changes nothing.

## Keys

Once a server has made its own hello and accepted the peer's, both compute the same keys:

```
shared   = X25519(own ephemeral private key, peer ephemeral public key)
salt     = the lower of the two hello nonces || the higher one
material = HKDF(shared, salt, "p2p link keys", 64)
first    = bytes 0..31 of material, second = bytes 32..63
```

The server whose character identifier is lower sends with `first` and receives with `second`; the other the reverse. An X25519 result that is
rejected (a low order peer key) leaves the link down.

## Data

| Field | Type | Meaning |
|---|---|---|
| tag | `u8`, `u8` | `L`, 2 |
| channel | `u8` | 0 or 1 |
| sequence | `u64` | 1 for the first frame of the channel, then one more for each frame |
| sealed | `rest` | ChaCha20-Poly1305 ciphertext of the message, followed by the 16-byte tag |

Each channel has its own sequence numbers in each direction, starting at 1 when the keys are made. The nonce and the associated data are:

```
nonce = u8(channel) || 3 zero bytes || u64(sequence)                      (12 bytes)
aad   = "L" || u8(2) || u8(channel) || sender id || receiver id
```

The plaintext is a node message ([Node messages](Node-Messages)): a `u16` type followed by its body. It is never empty.

Channel 0 is the *reliable* channel, channel 1 the *unreliable* one; the channel decides the transport (QoS 1 and the `r` data channel for 0, QoS 0
and the `u` data channel for 1, see [Transport](Transport)). Whether a message is delivered reliably is decided above, by the
[reliable and keyed channels](Node-Messages).

The receiver keeps, for each channel, the highest sequence it accepted and which of the 64 sequences below it were accepted. A frame whose sequence
is 0, whose channel is above 1, that does not authenticate, that is older than that window or that was accepted before, is not delivered. A frame
accepted before is a normal event (the same frame sent again by another route): it is dropped silently, and only tells that the route works.

The first data frame that opens proves that the other side holds the keys: a server that has made its keys considers the link up then at the
latest.

## Link up

A server considers a link up as soon as it has made its keys. It then:

* resets its [reliable and keyed channels](Node-Messages) for that peer (both sides start them anew with every handshake);
* sends a ping on the route in use ([Routes and network time](Routes-and-Network-Time));
* sends its presence on the keyed channel ([Node messages](Node-Messages#presence)).

## Reset

| Field | Type | Meaning |
|---|---|---|
| tag | `u8`, `u8` | `L`, 3 |
| certificate | `blob` (at most 1024) | the sender's certificate |
| from | `str` (at most 512) | the sender's inbox |
| to | `str` (at most 512) | the receiver's inbox |
| time | `i64` | network time |
| signature | `blob` (at most 64) | Ed25519 signature by the sender's account key over `"p2p reset" || sender id || str(from) || str(to) || i64(time)` |

The reset MUST end where its signature ends. A server sends a reset to an inbox from which it received a data frame that it cannot open (it has
no keys for that peer, or the frame does not authenticate) when nothing of that peer has opened for 3 seconds; it sends at most one reset to an
inbox every 3 seconds.

A server accepts a reset when it is valid, `to` is its inbox, `from` is the inbox the reset came from, the certificate is the one of the peer it
knows at that inbox, `time` is within 120 seconds, and no reset of that peer was accepted in the last 3 seconds. If it has a link (up or being
made) with that peer, it restarts the handshake: new ephemeral key and nonce, a new hello.

## Closing

A link ends:

* when one side closes it on purpose: it sends a data frame on channel 0 whose message is *bye* (type 3, no body), outside the reliable channel,
  once, on the route in use, and forgets the keys. The receiver of a bye closes its side without answering. A link that has not been wanted for 5
  seconds is closed this way ([Rooms and presence](Rooms-and-Presence#who-links-to-whom)), and so is every link when the server stops;
* when nothing has opened from the peer for 60 seconds (the pings keep a working link from being silent);
* when the peer starts a new handshake, or a new session (another inbox) of the same character announces itself.

After a link ends, a new one is made with a new handshake when it is wanted again.
