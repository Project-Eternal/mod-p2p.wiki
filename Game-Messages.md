# Game messages

Game messages are the [node messages](Node-Messages) of type 16 and up. Each is sent to one linked peer or to several, in the reliable channel or
in the keyed channel as the table says. Each server applies what it receives to its own copy of the world, with its own game rules: a message
never makes a server do what its game would not allow at that moment (every page says which checks a receiver makes).

| Type | Name | Channel | Page |
|---|---|---|---|
| 16 | snapshot | keyed (key 2) | [Characters](Characters#snapshot) |
| 17 | movement | keyed (key 1) | [Characters](Characters#movement) |
| 18 | chat | reliable | [Chat](Chat) |
| 19 | entity state | keyed (one key per creature) | [Creatures](Creatures#entity-state) |
| 20 | world event | reliable | [Creatures](Creatures#world-events) |
| 21 | party | reliable; member state keyed (key 3) | [Party](Party) |
| 22 | friend | reliable | [Friends](Friends) |
| 23 | transfer | reliable | [Transfers](Transfers) |
| 24 | instance | reliable | [Instances](Instances) |
| 25 | spell | reliable | [Spells and packets](Spells-and-Packets#channelled-spells) |
| 26 | trade | reliable | [Trade](Trade) |
| 27 | aura | reliable | [Characters](Characters#auras-on-another-servers-character) |
| 28 | duel | reliable | [Duels](Duels) |
| 29 | quest | reliable; quest log keyed (key 4) | [Quests](Quests) |
| 30 | loot | reliable | [Loot](Loot) |
| 31 | world change | reliable | [World changes](World-Changes) |
| 32 | packet | reliable | [Spells and packets](Spells-and-Packets#packets-of-a-player) |
| 33 | (not used) | | |
| 34 | creature list | keyed (key `0x3FFF000000000001`) | [Creatures](Creatures#creature-list) |
| 35 | creature packet | reliable | [Spells and packets](Spells-and-Packets#packets-of-creatures-and-objects) |
| 36 | creature text | reliable | [Spells and packets](Spells-and-Packets#creature-texts) |
| 37 | act | reliable | [Acts](Acts) |
| 38 | summon state | keyed (one key per summon) | [Creatures](Creatures#summons) |
| 39 | effect | reliable | [Spells and packets](Spells-and-Packets#effects-on-another-servers-character) |

Many messages are only of interest to the servers whose players are *around* a place: the peers whose presence has the same map and instance key,
a phase mask with a bit in common, and a position within 260 yards (the distance differs where a page says so). A sender SHOULD address such
messages only to those peers; a receiver checks again what concerns it.

## Mirrors and puppets

Two words appear on most pages:

* a **mirror** is the copy of another server's player in a server's world. Its owner's server decides everything about it; the copy shows what its
  owner sends ([Characters](Characters)) and never dies, casts or moves by itself. Effects that reach a mirror on one server are sent to the owner,
  which applies them to the real character if its rules allow.
* a **puppet** is the copy of a creature that another server decides ([Creatures](Creatures)). It has no behavior of its own: it shows the states
  and events its decider sends.

## Shared structures

### Entity key

A creature or object of the world, or a summon, is named the same way on every server:

| Field | Type | Meaning |
|---|---|---|
| kind | `u8` | 1: a creature of the world database; 2: a game object of the world database; 3: a summon |
| map | `u32` | the map |
| instance | `u64` | the instance key of the [presence](Rooms-and-Presence#instance-key), 0 on an open map |
| spawn | `u32` | kinds 1 and 2: the spawn number (the `guid` of the `creature` or `gameobject` table of the world database); kind 3: the owner's number of the summon |
| owner | `id` | kind 3: the character whose server made the summon; else zero |

Two keys are equal when all fields are equal. Kinds 1 and 2 rely on all servers of a realm having the same world database (the changes game
masters make travel with [World changes](World-Changes)).

### Aura record

An aura as others see it:

| Field | Type | Meaning |
|---|---|---|
| spell | `u32` | the spell of the aura |
| expiry | `i64` | network time at which the aura ends; 0: it does not end |
| max duration | `i32` | the full duration in milliseconds (the client draws the timer from it) |
| stacks | `u8` | the stack count |
| flags | `u8` | bit 0: beneficial |
| caster | `id` | the character that cast it; zero when it is the bearer itself or not a character known to the other side |

Passive auras and auras the game does not show are never listed. The expiry is noted once when the aura gets its duration and kept, so that the
same aura gives the same expiry in every message.

### Item description

Goods travel as descriptions from which the receiver makes an equal item:

| Field | Type | Meaning |
|---|---|---|
| entry | `u32` | the item template |
| count | `u32` | the stack size |
| durability | `u32` | the current durability (0: as made) |
| flags | `u32` | the item flags |
| random property | `i32` | the random property (positive) or suffix (negative) |
| charges | `str` (at most 100) | the charges of the item's five spells, as decimal numbers separated by spaces |
| enchantments | `str` (at most 400) | for each of the 12 enchantment slots: id, duration and charges, as decimal numbers separated by spaces |

These are the fields of the `item_instance` table that give an item its identity for the player (see
[Item.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Entities/Item/Item.h) for the enchantment slots). A receiver
accepts a description only if the entry exists and the count is between 1 and the item's maximum stack size. Two descriptions are *the same item*
for a trade when entry, count, random property and the enchantment ids are equal.

### Identity tokens

Where a message names a unit that both servers have, it names it by a token, since the object identifiers (guids) of the game are local to each
server: a character by its network identifier, a creature or object by its entity key. Each message family defines its own small token (its
values are given on its page).

## Game data

The game messages assume that all servers run the 3.3.5a game with the same data: the same client data files (maps, spells, items...) and the same
world database. Numbers that come from the game (spell, item, quest, map, zone, emote, sound identifiers; enumerations such as chat types,
languages, loot methods) are the game's own. Their definitions are linked from the pages, in the
[EternalCore](https://github.com/Project-Eternal/EternalCore) sources.
