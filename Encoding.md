# Encoding

Every structure of the protocol is a sequence of fields with no padding and no alignment. Integers and floating point numbers are little endian.

| Notation | Size | Meaning |
|---|---|---|
| `u8`, `u16`, `u32`, `u64` | 1, 2, 4, 8 | unsigned integer |
| `i32`, `i64` | 4, 8 | two's complement signed integer |
| `f32` | 4 | IEEE 754 single precision |
| `bool` | 1 | 0 is false; any other value is true (writers write 1) |
| `id` | 16 | a 128-bit identifier, written as its 16 bytes |
| `key` | 32 | a 32-byte key, hash or public key |
| `blob` | 4 + n | `u32` length n, then n bytes |
| `str` | 4 + n | `u32` length n, then n bytes of UTF-8 text, no terminating zero |
| `rest` | n | everything up to the end of the enclosing structure |
| `T[n]` | | n items of type T one after the other, the count n being given by an earlier field |

Some structures begin with a literal tag of ASCII characters (for example `"p2p hello"`): these are written as their bytes, without a length.
They appear only in what is signed or hashed, never on the wire.

## Reading

A reader MUST NOT read past the end of what it was given. A structure that is too short, a `blob` or `str` whose length goes past the end, or a
length larger than the limit of the field makes the whole message malformed, and a malformed message is dropped without an answer. Most limits are
stated with the field (for example `str (at most 32)`); where none is stated, the limit of a `blob` or `str` is 1 MiB.

Unless a structure says that it may be followed by more fields, a reader of the reference implementation ignores bytes after the fields it knows;
the structures that MUST end exactly where their last field ends are marked so.

## Hexadecimal

Where an identifier or key appears in a text (a topic name, a room name), it is written in lower case hexadecimal, two digits per byte, in the order
of the bytes. An `id` is then 32 characters long.

## Identifiers compared

Two `id` values (or `key` values) are compared as byte strings: the first byte that differs decides, as an unsigned number. "Lower identifier"
means lower in this order. The rule appears wherever two servers must make the same choice without asking each other (who offers the direct
link, whose claim of a creature wins, which party identifier is kept).

## Shared structures

Some structures appear in several messages; they are defined once:

* the certificate of a character: [Identity and cryptography](Identity-and-Cryptography#certificate);
* the envelope of an announcement: [Rooms and presence](Rooms-and-Presence#envelope);
* the entity key, the identity token, the item description and the aura record: [Game messages](Game-Messages#shared-structures).
