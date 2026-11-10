# Acts

Some things a player does set off the game's scripts: entering an area trigger, talking to a creature, choosing a dialog option, using an object,
clicking a creature, accepting or handing in a quest, an emote at a creature, a spell that hits a creature. The scripts' reactions (a creature that
answers, a quest credit, a door that opens, a creature summoned) must happen once in the shared world, and the same everywhere. The protocol sends
the **act** to the servers near; each of them runs the game's own reaction to it with the actor's mirror as the actor, inside rules that decide
which server carries out which part of the reaction. The acting server runs the same reaction for its own player.

## Act

Type 37, reliable, to the peers whose players are within 260 yards (same map, instance key and a common phase bit).

| Field | Type | Meaning |
|---|---|---|
| act number | `u32` | a counter of the acting server's session, shared with the spells it casts (below) |
| time | `i64` | network time of the act |
| kind | `u8` | below |
| rest | | per kind |

Targets are named by a token:

| Token | Meaning |
|---|---|
| `u8` 0 | none |
| `u8` 1, [entity key](Game-Messages#entity-key) | a creature |
| `u8` 2, entity key | a game object (kind 2) |

| Kind | Act | Rest | The receiver runs, with the mirror as actor |
|---|---|---|---|
| 1 | area trigger | `u32` trigger | the trigger's script, if the trigger exists and the mirror is inside its radius, not in flight and not a game master |
| 2 | dialog opened | target | the gossip hello scripts of the creature or object (`CMSG_GOSSIP_HELLO` or `CMSG_QUESTGIVER_HELLO`) |
| 3 | dialog option | target, `u32` menu, `u32` option, `str` code, `u32` sender, `u32` action | the gossip select scripts (with the code, if not empty); sender and action are those of the option in the acting server's menu |
| 4 | object used | target (an object, not a chest) | the object's gossip hello scripts; for a goober, its event script |
| 5 | spell click | target (a creature), `u8` 1 if a click spell fits the clicker, else 0 | the creature's click script; if the receiver decides the creature, the click spells that the creature itself casts |
| 6 | quest accepted | target, `u32` quest | the giver's quest accept scripts |
| 7 | quest handed in | target, `u32` quest, `u32` reward choice | the giver's quest reward scripts |
| 8 | emote at a creature | `u32` text emote, `u32` emote, target | the creature's emote script |

These are the client requests of the same names in the 3.3.5a protocol (`CMSG_AREATRIGGER`, `CMSG_GOSSIP_SELECT_OPTION`, `CMSG_GAMEOBJ_USE`,
`CMSG_SPELLCLICK`, `CMSG_QUESTGIVER_ACCEPT_QUEST`, `CMSG_QUESTGIVER_CHOOSE_REWARD`, `CMSG_TEXT_EMOTE`). An emote at nobody, a target without a
network identity and the opening of a chest (see [Loot](Loot)) are not sent.

A receiver replays an act only when it has the mirror of the actor, alive and on its player's map, and has the target: alive (a creature), in the
world and within 15 yards of the mirror (kinds 2 to 5); for quests, a giver of that quest with which the mirror may interact. Only the scripts run:
what the game's own handler of the request does besides (a flight, a binding, a cost, a despawn, the quest log itself) is the acting server's.

### Order and time

An act time more than 5 seconds ahead of the receiver's network time, or more than 60 seconds behind it, is replaced by the arrival time. It
runs each act 300 ms after its time, and runs the acts that are due in the order of their times, so that every server sees the acts of different
players in the same order.

## Spells

A spell that the player casts is an act too: when the spell leaves (`SMSG_SPELL_GO`), it takes the next act number, and the launch time is the
network time then; both travel with the forwarded packet ([Spells and packets](Spells-and-Packets#packets-of-a-player)). A receiver replays the
answer of each creature the spell hit (its AI's reaction to being hit by the spell, with the mirror as caster) for every listed creature that is alive
and within 100 yards of the mirror, at the later of the spell's travel time (distance divided by the spell's speed, at most 5 seconds) and 300 ms after
the launch, in the order of the launch times.

## The same reaction everywhere

The servers that run the reaction to one act make the same choices:

* **Random numbers.** While a reaction runs, the server's game draws its random numbers from a generator seeded by the act:

  ```
  seed(id, a, b):  h = 0xCBF29CE484222325
                   for each byte of id: h = (h xor byte) * 0x100000001B3
                   h = h xor (a * 0x9E3779B97F4A7C15)
                   h = (h xor (h >> 29)) * 0xBF58476D1CE4E5B9
                   h = h xor (b * 0xD6E8FEB86659FD93)
                   return h xor (h >> 32)                       (all modulo 2^64)
  next 32-bit value: state = state + 0x9E3779B97F4A7C15
                   z = (state xor (state >> 30)) * 0xBF58476D1CE4E5B9
                   z = (z xor (z >> 27)) * 0x94D049BB133111EB
                   return the low 32 bits of ((z xor (z >> 31)) >> 16)
  ```

  An act is seeded with `seed(actor id, act number, 0)`; the answer of a creature to a spell with `seed(caster id, act number, spawn number of the
  creature)` (the spell identifier stands for the act number when the caster sent none). The acting server seeds its own reaction the same way.
  Every random number of the game comes from this generator while the seed is set (see `rand32` in
  [Random.cpp](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/common/Utilities/Random.cpp)); servers draw the same choices when they
  also turn the 32-bit values into numbers the same way (the reference implementation uses the C++ standard library's distributions over this
  generator).
* **Cooldowns of script events.** A script event that has a cooldown (a creature that answers a hit once every 15 seconds) fires for an act when the
  act's time is at least the cooldown after the time of the act it last fired for: every server counts it in the times of the acts, not in its own
  clock.
* **Who carries out what.** A reaction runs everywhere, but each of its effects is carried out by one server:
  * an effect on a character is carried out only by the character's own server, an effect on a creature only by its decider: on other servers
    effects on mirrors and puppets are ignored (their owners run the same reaction and send the result);
  * the script of a puppet runs only what steers the script itself (phases, timers, counters, stored data, timed action lists) and quest credit; what
    it says, casts, summons or sets is its decider's;
  * what acts on the actor (gives it an item, a quest, a teleport, makes it cast) runs only on the actor's own server;
  * what changes the world (summons, spawned objects, the data of an instance, the state of a door or button) is carried out by the authority of the
    reaction: for a script of a creature its decider, for the script of an object, an area trigger or a spell the acting server.

  The reference implementation classifies the actions of the game's script system (`SMART_ACTION_*` of
  [SmartScriptMgr.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/AI/SmartScripts/SmartScriptMgr.h)) as follows:

  | Class | Actions |
  |---|---|
  | kept on a puppet | 15, 22, 23, 26, 30, 31, 33, 45, 63, 64, 67, 73, 74, 76, 77, 78, 80, 87, 88, 100, 125, 211, 223, 225, 242 |
  | only on the actor's server | 6, 7, 56, 57, 68, 72, 98, 134, 135, 220, 240 |
  | only by the authority | 9, 12, 32, 34, 35, 41, 50, 58, 70, 99, 104, 105, 106, 107, 111, 112, 118, 126, 131, 132, 133, 202, 214, 215, 219, 221, 226, 228, 237, 241 |

  Any action that is not kept on a puppet is not run by a puppet's script.
