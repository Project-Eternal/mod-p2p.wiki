# Spells and packets

What a player, a creature or an object shows to those around it (casts, missiles, visuals, attacks, emotes, sounds) is the game packets its server
sends to the clients nearby. The protocol forwards a fixed list of these packets: the sender rewrites every object identifier (guid) in them as a
network identity, and the receiver makes the packet again with the guids of its own world and sends it to its players around the mirror or the
puppet. Effects (damage, healing, auras) never travel this way: they are applied by the owner of what they reach (see
[Creatures](Creatures#world-events) and [Characters](Characters#auras-on-another-servers-character)), with the exceptions below.

## Forwarded packets

Each forwarded opcode has a *layout*, a string of field codes that says how its body is written on the wire:

| Code | In the game packet | On the wire |
|---|---|---|
| `i` | the packed guid of the cast item or caster | a token; the sender always writes *self* |
| `p` | a packed guid | a token |
| `g` | a full (8-byte) guid | a token |
| `u` | 4 bytes | the same 4 bytes |
| `h` | 2 bytes | the same 2 bytes |
| `b` | 1 byte | the same byte |
| `f` | a float | the same 4 bytes |
| `s` | a zero-terminated string | `str` (at most 512) |
| `T` | the spell targets | below |
| `H` | the list of targets hit | `u8` count, then count tokens |
| `M` | the list of targets missed | `u8` count, then count × (token, `u8` miss reason, and when the reason is 11 (reflect) a `u8` reflect result) |
| `*` | the rest of the packet | `blob` (at most 16384) |

| Opcode | Layout |
|---|---|
| `SMSG_SPELL_START` | `ipbuuuT*` |
| `SMSG_SPELL_GO` | `ipbuuuHMT*` |
| `SMSG_PLAY_SPELL_VISUAL` | `gu` |
| `SMSG_PLAY_SPELL_IMPACT` | `gu` |
| `SMSG_SPELLHEALLOG` | `ppuuuubb` |
| `SMSG_SPELLENERGIZELOG` | `ppuuu` |
| `SMSG_ATTACKSTART` | `gg` |
| `SMSG_ATTACKSTOP` | `ppu` |
| `SMSG_ATTACKERSTATEUPDATE` | `upp*` |
| `SMSG_EMOTE` | `ug` |
| `SMSG_TEXT_EMOTE` | `guu*` |
| `SMSG_PLAY_SOUND` | `u` |
| `SMSG_PLAY_OBJECT_SOUND` | `ug` |
| `SMSG_PLAY_MUSIC` | `u` |
| `SMSG_GAMEOBJECT_CUSTOM_ANIM` | `gu` |
| `SMSG_SPELLNONMELEEDAMAGELOG` | `ppu*` |

The packet formats are those of the 3.3.5a client protocol as EternalCore writes them (for example `Spell::SendSpellStart` and `Spell::SendSpellGo`
in [Spell.cpp](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Spells/Spell.cpp); opcodes in
[Opcodes.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Server/Protocol/Opcodes.h)). The last five opcodes are forwarded
only for creatures and objects: a player's sounds are its own client's, and the damage of its spells arrives as events.

### Tokens

| Token | Meaning |
|---|---|
| `u8` 0 | no object (an empty guid) |
| `u8` 1 | *self*: the subject of the packet (the sender's player for a player's packet, the creature or object for a creature packet) |
| `u8` 2, `id` | a character (the receiver's own player or the mirror of another) |
| `u8` 3, [entity key](Game-Messages#entity-key) | a creature (of the world database, or a shared summon) |

A sender that cannot name a guid of the packet as a token does not send the packet; in a list of targets it leaves the entry out. A receiver that
does not have the named unit drops the packet; in a list it leaves the entry out.

### Spell targets

`T` is the targets block of a spell packet:

| On the wire | Present when the mask has | Receiver writes |
|---|---|---|
| `u32` mask | always | the mask |
| a token | unit 0x2, corpse 0x200 or 0x8000, game object 0x800, minipet 0x10000 | its packed guid (empty when the receiver does not have it, or when the sender could not name it and wrote token 0) |
| nothing | item 0x10, trade item 0x1000 | an empty packed guid (items are the player's own) |
| `f32` × 3 | source location 0x20 | an empty packed guid and the three coordinates |
| `f32` × 3 | destination location 0x40 | an empty packed guid and the three coordinates |
| `str` (at most 512) | string 0x2000 | the string |

A location on a transport (a non-empty transport guid) cannot be forwarded: the sender does not send the packet. Flags are those of
`SpellCastTargetFlags` in [SpellInfo.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Spells/SpellInfo.h).

## Packets of a player

Type 32, reliable, to the peers whose players are within 260 yards (same map, instance key and a common phase bit).

| Field | Type | Meaning |
|---|---|---|
| opcode | `u16` | one of the opcodes above that is not only for creatures |
| body | per the layout | |
| act number | `u32` | only for `SMSG_SPELL_GO`: the [act](Acts) number of the cast |
| launch time | `i64` | only for `SMSG_SPELL_GO`: the network time when the spell left |

The sender forwards the packets its player's game sends about the player to those around. The receiver decodes the packet with *self* = the
sender's mirror and sends it to its players around the mirror. Then:

* `SMSG_SPELLHEALLOG` and `SMSG_SPELLENERGIZELOG` whose victim is the receiver's player and whose caster is the mirror: the receiver applies the
  heal (the first number after the spell) or the power (the power type and the amount that follow the spell) to its player, through its game's own healing, if its player lives, the mirror may
  assist it, and the mirror is within the spell's maximum range plus 15 yards. A heal of more than twice the maximum health is ignored.
* `SMSG_SPELL_GO`: the receiver gives its player the *kill credit* effects of the spell (`SPELL_EFFECT_KILL_CREDIT2`) as the game shares them (the
  caster's own credit to the caster's group around it; a party credit to its player if it is in the caster's group, alive, and within 100 yards), and
  replays the answers of the creatures hit ([Acts](Acts#spells)). An act number of 0, or a launch time more than 5 seconds ahead or 60 seconds
  behind, is replaced by the time of arrival.

## Channelled spells

Type 25, reliable, to every linked peer. A channel is told apart from the packets (it is also in the [snapshot](Characters#snapshot), for a player
who comes into sight during it):

| Event | Fields |
|---|---|
| `u8` 3: channel start | `u32` spell, `u32` length (ms), `id` target (zero: none) |
| `u8` 4: channel end | `u32` spell, `u8` how: 1 completed, 2 cancelled by the caster, 3 interrupted |

When a link comes up during a channel with more than 300 ms left, the new peer gets a channel start with the time left and no target. The receiver
shows the channel on the mirror (lengths above 10 minutes are ignored) and ends it at the end event, or at its length.

## Packets of creatures and objects

Type 35, reliable.

| Field | Type | Meaning |
|---|---|---|
| key | [entity key](Game-Messages#entity-key) | the creature (kind 1 or 3) or the game object (kind 2) |
| opcode | `u16` | the opcode; bit 0x8000 set: the packet is for the players within a radius |
| radius | `f32` | only with bit 0x8000: the radius, 0 to 1000 yards |
| body | per the layout | with *self* = the creature or object |

* **Creatures.** The decider of a creature forwards what the creature shows to the peers within 260 yards of it. A puppet shows nothing of its own;
  the receiver shows the packet only on a copy that is a puppet.
* **Radius packets** (sounds and music that a script plays for the players within a radius) go to the peers within the radius plus 100 yards; the
  receiver sends them to its players within the radius of its copy.
* **Objects** are the same spawn on every server. Their sounds, music and animations are shown by every server for its own players, except when
  the script of a creature makes them: then the creature's decider forwards them (only the last five opcodes, without the damage log) and the
  servers where the creature is a puppet do not show their own.

## Creature texts

Type 36, reliable. What a creature says from the game's creature texts (`creature_text` of the world database) is said by its decider and
forwarded; a puppet says nothing of its own.

| Field | Type | Meaning |
|---|---|---|
| key | entity key | the creature |
| group | `u8` | the text group |
| text | `u32` | the text identifier within the group |
| chat type | `u8` | `ChatMsg` of [SharedDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/shared/SharedDefines.h) |
| language | `u32` | |
| range | `u8` | `CreatureTextRange` of [CreatureTextMgr.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Texts/CreatureTextMgr.h): 0 normal, 1 area, 2 zone, 3 map, 4 world |
| team | `u8` | the team the text is for |
| GM only | `u8` | 1: only for game masters |
| target | token | as in [Tokens](#tokens), *self* being the creature |

A whisper to one player (chat type monster whisper or raid boss whisper, normal range) goes to that player's server only. Otherwise the text goes to
the peers on the map and instance of the creature: within the range of the text plus 60 yards for the normal range (100 yards for a say, 300 for a
yell), in the same area or zone for those ranges, all of them for the map range, and every linked peer for the world range. The receiver says the
same text through its puppet with the same parameters; a target it does not have is left out, except for a whisper, which is then dropped.

## Effects on another server's character

Type 39, reliable, from the decider of a creature to the server whose character the creature's spell reached. A knockback, a jump or pull, a near
teleport or a change of power by a creature's spell is not applied to the mirror: it is sent to the character's owner.

| Field | Type | Meaning |
|---|---|---|
| key | entity key | the creature that cast the spell |
| kind | `u8` | 1 knockback, 2 jump, 3 teleport, 4 power |
| spell | `u32` | |
| a, b, c, d, e | `f32` × 5 | below |

| Kind | a | b | c | d | e |
|---|---|---|---|---|---|
| 1 knockback | origin x | origin y | horizontal speed (0 to 100) | vertical speed (-100 to 100) | |
| 2 jump | x | y | z | horizontal speed (0 to 100) | vertical speed (-100 to 100) |
| 3 teleport | x | y | z | orientation | |
| 4 power | power type | amount (at most the maximum of that power, or 5000) | | | |

The receiver applies the effect to its player only if its player lives, the sender decides the creature (as the receiver knows), the creature is
within 80 yards, and the game allows the spell on the player at this moment (assist for a beneficial spell, attack for a harmful one). A jump's
destination MUST be within 100 yards; a teleport's within 60 yards, on the ground (within 10 yards of the map's height there) and in line of sight.
