# Identity and cryptography

Every check in the protocol rests on four primitives, all as defined by their standards:

| Primitive | Use |
|---|---|
| Ed25519 (RFC 8032), 32-byte keys, 64-byte signatures | signing key of an account |
| X25519 (RFC 7748), 32-byte keys | agreement key of an account, ephemeral keys of links |
| HKDF-SHA256 (RFC 5869) | every derived key and name |
| ChaCha20-Poly1305 (RFC 8439), 12-byte nonce, 16-byte tag | encryption of link frames |
| HMAC-SHA256 | room MACs, the link proof of a private shard |
| SHA-256 | identifiers, hashes |
| PBKDF2-HMAC-SHA256 | the key of a private shard |

In the formulas below `||` joins byte strings, `HKDF(secret, salt, info, n)` is HKDF-SHA256 extract-and-expand giving `n` bytes, and `info` is the
ASCII text given in quotes.

## Account

An account (one player's set of characters on one realm) has one Ed25519 key pair, made at random and kept by its server. Its X25519
*agreement key* is derived from the private signing key, so that it never has to be stored apart:

```
agreement private key = HKDF(signing private key (32 bytes), empty salt, "p2p agreement key", 32)
```

The 32 bytes are used as an X25519 private key as they are (X25519 clamps them).

## Character identifier

Each character of an account has a permanent 128-bit network identifier:

```
id = first 16 bytes of SHA-256("p2p character" || account signing public key || nonce)
```

where `nonce` is 16 random bytes chosen once when the character first enters the shared world. Anyone can check that an identifier belongs to an
account; nobody can make an identifier that hashes another account's key. Only identifiers travel on the network: character names are local to
each server (see [Characters](Characters#names)).

## Certificate

The certificate of a character binds its identifier to its account's keys. It is sent in every hello and every envelope.

| Field | Type | Meaning |
|---|---|---|
| id | `id` | the character identifier |
| account key | `key` | the account's Ed25519 public key |
| agreement key | `key` | the account's X25519 public key |
| nonce | `id` | the nonce hashed into the identifier |
| signature | `blob` (at most 64) | Ed25519 signature by the account key over `"p2p certificate" || id || account key || agreement key || nonce` |

A certificate is valid when `id` is the identifier computed from `account key` and `nonce`, and the signature verifies with `account key`. A
certificate given alone (as a `blob`) MUST end where its signature ends.

Two characters of the same account have the same account key. A server ignores the announcements, introductions and hellos of its own account:
two characters of one account never meet.

## Envelope signatures and room MACs

See [Rooms and presence](Rooms-and-Presence#envelope).

## Link keys

See [Links](Links#keys).

## Private shard

Players who want to play only with each other agree on a *shard identifier*, a secret text. All their rooms and links then live apart from the
public world of their realm:

```
shard key   = PBKDF2-HMAC-SHA256(password = shard identifier (UTF-8), salt = "p2p shard " || decimal realm number, 300000 iterations, 32 bytes)
prefix      = "/realm/<realm>/shard/" || hex(HKDF(shard key, salt = "/realm/<realm>", "p2p shard room", 16))
proof key   = HKDF(shard key, salt = "/realm/<realm>", "p2p shard link proof", 32)
```

The prefix replaces `/realm/<realm>` in every topic and room name ([Transport](Transport#topics)), so the relay node learns nothing but that a shard
exists. The shard key also enters the derivation of private room names ([Rooms and presence](Rooms-and-Presence#private-rooms)), and the proof key
authenticates every hello ([Links](Links#hello)): a server without the identifier can neither read the private rooms nor link to the shard's servers,
even if it guesses the prefix. The derivation is deliberately slow (about a second): it runs once per realm and session.
