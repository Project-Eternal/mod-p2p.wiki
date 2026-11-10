# Loot

Type 30, reliable. When a creature killed by a party (or a chest that follows the party's loot rules) has members on several servers, all of them
must see the same loot. One server, the **maker**, makes the loot with the game's own rules and sends every member's server the *loot record*;
every server puts the record into its own copy of the corpse, and its game does the rest for its own player. Rolls run in the maker's game, with
the mirrors of the members voting. Alone, or outside a party, a player's loot is its own server's and nothing travels.

A server handles loot messages only from a peer whose [presence](Rooms-and-Presence#presence) shows the same party as its own.

| Step | Name | Rest of the message |
|---|---|---|
| 1 | record | below |
| 2 | slot state | [entity key](Game-Messages#entity-key), `u8` what, `u8` index, `u8` state bits |
| 3 | packet | `u16` opcode, the packet per its layout (below) |
| 4 | award | `u8` 1 and an [item description](Game-Messages#item-description); or `u8` 2 and `u32` copper |
| 5 | roll | `u64` the maker's item guid, `u32` slot, `u8` roll (the game's roll vote) |
| 6 | cannot | entity key |
| 7 | open | entity key (a game object) |

## The maker

* **A creature.** The maker is the server of the party's leader, when its game made loot for the kill (its player was the tapper, or was entitled
  to the party's loot). Otherwise the server whose player tapped the creature holds its loot back and stands in for the leader: it makes the loot if
  no record came within 3 seconds, or at once when the leader's server says *cannot* (sent to the party when the leader's server knows it cannot make
  it). When the leader's server learned of the death only from a dead [state](Creatures#entity-state), it makes the loot itself from the game's loot
  tables, unless it was made already, or says *cannot* when its player is dead or beyond the game's reward distance.
* **A chest** with the party's rules (a chest of type 3 with `groupLootRules`): the server of the member who opens it is the maker. A member whose
  leader is on another server and linked first asks the leader's server (*open*), after the game's own checks of the opening (lock, key, skill,
  distance) passed, and holds the opening back until the record or *cannot* comes, at most 1.5 seconds. The leader's server makes the loot if its
  world has the chest ready, else answers *cannot*; then the member's own opening goes on. Herbs, ore, fishing and chests without the party's rules
  are each opener's own.

The maker prepares the rolls or the master loot as the game does at the first opening, then sends the record to every linked member, and sends it
again with a new version every 10 seconds while the loot lasts.

## Record

| Field | Type | Meaning |
|---|---|---|
| step | `u8` | 1 |
| key | entity key | the corpse (kind 1 or 3) or the chest (kind 2) |
| version | `u32` | grows with the maker's sends |
| party | `id` | |
| loot method | `u8` | the group's loot method |
| gold | `u32` | copper |
| round robin looter | `id` | the member whose turn it is, or zero |
| group looter | `id` | the group's looter, or zero |
| unlooted | `u32` | the game's count of items not yet looted |
| item count | `u8` | |
| items | count × loot item | |
| quest item count | `u8` | |
| quest items | count × loot item | |

A loot item:

| Field | Type | Meaning |
|---|---|---|
| item | `u32` | the item entry |
| count | `u32` | |
| random suffix | `u32` | |
| random property | `i32` | |
| flags | `u8` | 1 looted, 2 blocked (a roll is going on), 4 free for all, 8 under the threshold, 16 needs a quest, 32 follows the loot rules, 64 counted |
| group | `u8` | the loot group (low 7 bits) |

(see `LootItem` in [LootMgr.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Loot/LootMgr.h)). Items that every player
loots for themselves (free for all) are never in the record: each server makes its own player's from the loot tables and puts them after the shared
ones, so that the indexes of the shared items are the same everywhere. Each server likewise adds its own player's quest items.

A receiver accepts a record for its own party on its own map. The leader's record replaces a stand-in's; of one maker, only a newer version is
taken. A record that comes before the death it belongs to is kept for 30 seconds. What is already taken in the receiver's copy stays taken. A
newer record of the same maker for the same items only applies what changed.

## Slot state

What changes in the shared part of a loot is announced to the party by the server where it changed:

| What | Index | State bits |
|---|---|---|
| 0 an item | its index among the items | 1 looted, 2 blocked, 8 under the threshold |
| 1 a quest item | its index among the quest items | as above |
| 2 the gold was taken | 0 | 0 |
| 3 the round robin looter closed the loot: what remains is free for all | 0 | 0 |

A receiver applies it to its copy (an item taken is removed from the windows that are open on it). Only slots that are the same for every member
are announced: not free for all items, and not quest items that do not follow the loot rules.

## Rolls, master loot and gold

The packets the maker's game sends to a member's mirror about the loot are forwarded to the member's server (*packet*), with their guids rewritten:

| Opcode | Layout |
|---|---|
| `SMSG_LOOT_MONEY_NOTIFY` | `*` |
| `SMSG_LOOT_CLEAR_MONEY` | `*` |
| `SMSG_LOOT_START_ROLL` | `R44444441` |
| `SMSG_LOOT_ROLL` | `R4g444111` |
| `SMSG_LOOT_ROLL_WON` | `R4444g11` |
| `SMSG_LOOT_ALL_PASSED` | `R4444` |
| `SMSG_ITEM_PUSH_RESULT` | `g*` |

`R`: 8 bytes kept as they are (the guid of the item rolled for, which only the maker understands); `4`, `1`: 4 or 1 bytes as they are; `G`, `g`: a
guid written as a token (`u8` 0 none; `u8` 1 and an entity key for a creature; `u8` 2 and an `id` for a character); `*`: the rest as it is.

* The member's server shows the packet to its player. A *start roll* notes which server runs the roll of that item guid; the player's vote goes to
  that server as *roll*, which replays it through the member's mirror.
* An item that the maker's game puts into a mirror's bags (a won roll, the master looter's gift) is taken out again and sent to the member's server
  as an *award*; so is a member's share of the gold. The member's server puts the item into its player's bags (what does not fit goes by mail) and
  adds the gold.

Two members who take one item at the same moment on two servers may both get it.
