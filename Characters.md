# Characters

Every server shows the players of its linked peers as *mirrors*: characters in its own world whose looks come from snapshots and whose movement
comes from the owner's own movement packets.

## Names

A character's name is part of its snapshot, but names are not unique across servers: each server keeps its own names for the characters it meets.
The first character met with a name keeps it; a later one with the same name gets a number (`Arthas`, `Arthas2`, ...). Messages therefore never
name a character by its name, only by its [network identifier](Identity-and-Cryptography#character-identifier). A name in a snapshot is accepted
only if it has 2 to 12 letters (A to Z, either case); a snapshot with another name is dropped.

## Snapshot

Type 16, keyed channel, key 2, to every linked peer.

The snapshot is the complete record of what other servers show of a player. The receiver sets its mirror to it, so that a movement or an aura that
was lost or came late is repaired by the next snapshot. A server sends it when the link comes up, whenever anything in it other than the position
changes (the reference implementation looks every second), when the player moved more than 8 yards while standing (a teleport), and at least every
5 seconds.

| Field | Type | Meaning |
|---|---|---|
| version | `u8` | 2 |
| sequence | `u32` | grows by one with every snapshot sent because of a change or a period |
| name | `str` (at most 32) | the character's own name |
| race, class, gender, level | `u8` × 4 | |
| bytes, bytes 2, bytes 3 | `u32` × 3 | the values of `PLAYER_BYTES`, `PLAYER_BYTES_2`, `PLAYER_BYTES_3` (skin, face, hair, facial hair...) |
| display, native display, mount display | `u32` × 3 | the model shown, the character's own model, the mount's model (0: none) |
| faction | `u32` | the faction template |
| unit flags | `u32` | the value of `UNIT_FIELD_FLAGS` |
| player flags | `u32` | the value of `PLAYER_FLAGS` |
| unit bytes 2 | `u32` | the value of `UNIT_FIELD_BYTES_2` (sheath, PvP flags, shapeshift) |
| scale | `f32` | the model scale |
| health, max health, power, max power | `u32` × 4 | power is the one of the power type |
| power type | `u8` | see `Powers` in [SharedDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/shared/SharedDefines.h) |
| stand state | `u8` | sitting, kneeling, ... |
| shapeshift | `u8` | the shapeshift form |
| equipment | 19 × (`u32`, `u32`, `u32`) | for each visible equipment slot: the item entry, the permanent enchantment, the temporary enchantment |
| aura count | `u32` | at most 80 (the sender lists at most 64) |
| auras | [aura record](Game-Messages#aura-record) × count | the auras that show |
| title | `u32` | the chosen title |
| x, y, z, orientation | `f32` × 4 | the position |
| map | `u32` | |
| instance key | `u64` | as in the [presence](Rooms-and-Presence#presence) |
| phase mask | `u32` | |
| zone, area | `u32` × 2 | what the sender's game says of the place |
| ground | `f32` | the height of the ground under the character in the sender's game |
| movement flags | `u32` | the movement flags of the character (see `MovementFlags` in [UnitDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Entities/Unit/UnitDefines.h)) |
| run speed | `f32` | yards per second |
| flags | `u8` | bit 0: dead; bit 1: in combat |
| cast spell | `u32` | the spell being cast (with a cast time, not triggered), 0: none |
| cast end | `i64` | network time at which the cast ends |
| channel spell | `u32` | the spell being channelled (not triggered), 0: none |
| channel end | `i64` | network time at which the channel ends |
| channel target | `id` | the character the channel aims at, or zero |

The snapshot MUST end where its last field ends. The update fields named here are those of
[UpdateFields.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Entities/Object/Updates/UpdateFields.h).

### What the receiver does

* It **learns** the character (its identifier, its name and class) from the first snapshot.
* It **makes a mirror** when the snapshot is on its player's map, with the same instance key and a common phase bit, within 150 yards of its player,
  and *plausible*: when its game knows the place, the zone of the position MUST be the zone of the snapshot, and the ground height MUST be within 12
  yards of the snapshot's ground; a player who is not where its record says (a modified map, a cheat) is not shown. The reference implementation
  shows at most 80 mirrors and removes a mirror beyond 200 yards.
* It **applies** the snapshot to the mirror: looks, flags (the in-combat flag from bit 1 of `flags`; away is never shown), equipment, health and
  power, stand state, phase; a mirror more than 25 yards from the snapshot's position is put there.
* It **repairs auras**: the auras of the record are put on the mirror with their remaining time (by `expiry`), those the mirror has and the record
  does not list are removed (an aura a local caster has just put on the mirror is spared for 5 seconds, until its owner tells it).
* It **repairs movement**: a mirror whose moving, swimming, flying or falling flags differ from the record is stopped or set moving at the
  snapshot's position.
* It **repairs the channel**: a channel in the record with more than 300 ms left is shown if the mirror does not show one; a channel shown from a
  record ends when the record has none.

## Movement

Type 17, keyed channel, key 1, to the peers whose presence has the same map, the same instance key and a common phase bit.

A server forwards every movement packet of its player's own game client, as its own game handles it:

| Field | Type | Meaning |
|---|---|---|
| opcode | `u16` | the movement opcode of the 3.3.5a client protocol |
| payload | `blob` (at most 256) | the movement block of the packet, without the mover's packed guid |

The movement block is the one `WorldSession::WriteMovementInfo` writes after the packed guid (flags, extra flags, time, position, the transport
part, pitch, fall time, jump and spline elevation, as the flags say), see
[WorldSession.cpp](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Server/WorldSession.cpp). A transport guid inside it is
the sender's and is not translated. The opcodes accepted are:

```
MSG_MOVE_START_FORWARD     MSG_MOVE_START_BACKWARD    MSG_MOVE_STOP              MSG_MOVE_START_STRAFE_LEFT
MSG_MOVE_START_STRAFE_RIGHT MSG_MOVE_STOP_STRAFE      MSG_MOVE_JUMP              MSG_MOVE_START_TURN_LEFT
MSG_MOVE_START_TURN_RIGHT  MSG_MOVE_STOP_TURN         MSG_MOVE_START_PITCH_UP    MSG_MOVE_START_PITCH_DOWN
MSG_MOVE_STOP_PITCH        MSG_MOVE_SET_RUN_MODE      MSG_MOVE_SET_WALK_MODE     MSG_MOVE_FALL_LAND
MSG_MOVE_START_SWIM        MSG_MOVE_STOP_SWIM         MSG_MOVE_SET_FACING        MSG_MOVE_SET_PITCH
MSG_MOVE_HEARTBEAT         CMSG_MOVE_FALL_RESET       CMSG_MOVE_SET_FLY          MSG_MOVE_START_ASCEND
MSG_MOVE_STOP_ASCEND       MSG_MOVE_START_DESCEND     CMSG_MOVE_NOT_ACTIVE_MOVER MSG_MOVE_UPDATE_CAN_FLY
```

(values in [Opcodes.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Server/Protocol/Opcodes.h)). Any other opcode is
dropped: no acknowledgements, no teleports. The receiver puts its mirror's packed guid in front of the block and handles the packet as its own game
would handle it from a client, with its own movement checks.

Since every movement packet uses the same key, a newer one replaces one still waiting; the snapshot repairs a stop that was lost.

## Auras on another server's character

Type 27, reliable, to the owner of the mirror.

When the player of a server, its pet, or a creature it decides puts an aura on a mirror (not a passive or hidden one), the mirror's owner is told,
since the aura belongs on the real character:

| Field | Type | Meaning |
|---|---|---|
| spell | `u32` | |
| duration | `i32` | the remaining duration in milliseconds (-1 or 0: none) |
| max duration | `i32` | the full duration |
| stacks | `u8` | |
| beneficial | `u8` | 1: beneficial, 0: harmful |
| by creature | `u8`, optional | 1 when a creature cast it; then: |
| creature | [entity key](Game-Messages#entity-key) | the creature (the sender decides it) |

Without the optional part, the caster is the sender's player. The receiver applies the aura to its player with the caster's copy (the mirror, or
its copy of the creature) as caster, only if: the caster is known and within 120 yards, the player lives, the spell exists and is not passive,
neither duration exceeds one hour, and the game allows it at this moment (a beneficial aura only from one who may assist the player, a harmful one
only from one who may attack it). The aura then comes back to the others in the player's snapshot.
