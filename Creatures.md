# Creatures

The creatures and objects of the world database exist on every server of a realm. Each creature is **decided** by one server at a time: that
server runs it as the game does (its behavior, movement, fights, spells) and tells the others what it does; on every other server it is a
**puppet**, which shows the states and events of its decider and has no behavior of its own (no AI, no movement, no regeneration, no respawn of its
own). Outcomes (damage, healing, auras, death, respawn) travel as events.

Shared creatures are the spawns of the world database, except summons, pets, totems, triggers, vehicles and creatures with an owner or charmer.
Summons are shared separately ([Summons](#summons)). A creature is named by its [entity key](Game-Messages#entity-key) (kind 1).

A server looks after the creatures within 160 yards of its player, and tells their states to the peers whose players are within 260 yards of the
creature (the peers *near* the creature: linked, same map and instance key, a common phase bit).

## Who decides

### Claims

A server that decides a creature *claims* it: the claim is the pair (server, time), where *server* is the identifier of the server's character and
*time* the network time of the claim, and it is part of every state the decider sends. The **authority situation** of a creature is one of:

| Value | Situation | Meaning |
|---|---|---|
| 0 | untouched | nobody fights it: the server whose player is closest decides it |
| 1 | negotiated | players fight it: the server that decided it keeps deciding it; the others are participants |
| 2 | owned | one server decides it for good (reserved) |

When two claims meet, **the earlier claim wins**, and at equal times the lower server identifier. Every server applies the rule alike.

### The first claim

* When no peer is near a creature, the server decides it alone and claims nothing; a puppet whose decider is not linked any more becomes the
  server's own again.
* When peers are near and the server has heard no claim for the creature, it makes it a puppet and asks those around (event *ask*, below). If
  nobody answers within one second and its player is the closest, it claims the creature as untouched.
* **The closest player**: the distance on the plane from the player to the creature, or to the leader of the creature's formation when it is in
  one (a formation has one decider). A peer's player is taken at its mirror's position, or at its presence's position when there is no mirror. A
  peer counts only if it is linked, on the same map and instance, with a common phase bit, and responding (something came from it in the last 5
  seconds). At equal distances the lower server identifier is closer.
* Inside an instance, the closest player is replaced by the party's decider ([Instances](Instances#the-decider)): it claims every creature of the
  instance.

### Hand-over

* **Release.** The decider of an untouched creature, outside instances, releases it to a peer whose player is at least 30 yards closer than its
  own: it sends that peer alone a state with the *release* flag. A creature in a fight is released in the same way when the closer player has stayed
  closer by that margin for 4 seconds; the release then carries the threat list and the spell being cast. A creature is released at most once
  every 5 seconds.
* **Taking a released creature.** The peer that receives a release from the creature's decider claims it (new claim, its own time), goes on from
  the released state (position, health, movement; in a fight its threat list, target and interrupted spell), and sends a state with the *takeover*
  flag naming the releaser.
* **Silent decider.** When the decider has not responded for 5 seconds, no state of the creature has come for 5 seconds, the creature lives, and
  the server's player is the closest, the server takes the creature over: it claims it and sends a state with the *takeover* and *silent* flags
  naming the previous decider. A creature in a fight keeps fighting the attackers known from the last threat list and the participants.
* **Decider gone.** When the link to the decider ends, its claims pass on: a negotiated creature to the next participant in the order of engaging,
  an untouched or owned one to nobody (the next server that needs it claims it).
* **Stopping.** A server that stops in order releases every creature it decides to the closest responding peer.

### Fights

A server whose player (or the player's pet) hits a creature:

* engages it: if nobody claimed it, or it was untouched and the server's own, or its decider is not linked, the server becomes its decider in the
  negotiated situation; otherwise it becomes a participant. On the first hit of an untouched creature it sends *engage* to the servers on the map;
* sends the damage to the servers on the map as an event (*damage*), which every server applies to its copy and the decider also adds to the
  creature's threat list;
* lets the game's own fight run: a puppet that its game wants to start attacking the player (aggro range, a call for help) is not engaged
  locally; the server asks the decider with *engage request* (at most every 3 seconds per creature), unless its player hit the creature in the
  last 5 seconds.

When the decider's creature leaves combat, the situation returns to untouched and the decider sends *disengage*.

## Entity state

Type 19, keyed channel, one key per creature (the reference implementation uses `0x4000000000000000 | (mix64((map << 32) ^ spawn ^ instance) >> 2)`,
where `mix64` is the function of [Movement by the clock](#movement-by-the-clock)).

The decider of a creature sends its state to the peers near it every second; a creature on the clock (below) only when its health or its look
changed, once more when it is whole again, and once when it rejoins the clock. The decider also sends the states of all the creatures it decides
near a peer to that peer when their link comes up or the peer responds again after a silence, so that two servers that hold two states of one
creature find out at once.

| Field | Type | Meaning |
|---|---|---|
| key | [entity key](Game-Messages#entity-key) | the creature |
| claim server | `id` | the decider |
| claim time | `i64` | the network time of its claim |
| situation | `u8` | 0, 1 or 2 (above) |
| flags | `u8` | below |
| generation | `u64` | the life of the creature (below) |
| health, max health | `u32` × 2 | |
| x, y, z, orientation | `f32` × 4 | the position; with the *on transport* flag, the offset on the transport |
| destination x, y, z, speed | `f32` × 4 | only with the *moving* flag: the end of the current straight movement and its speed |
| phase mask | `u32` | |
| released by | `id` | with *takeover*: the previous decider; else zero |
| entry | `u32` | the creature template |
| transport | `u32` | only with *on transport*: the entry of the transport |
| faction | `u32` | the faction template |
| target | `id` | the character it attacks, or zero |
| attacking | `u8` | 1 when it attacks |
| threat count | `u8` | at most 8 |
| threat | count × (`id` character, `f32` threat) | the top of its threat list |
| casting | `u32` | the spell it is casting, or 0 |
| look | look (below) | what it shows |

Flags:

| Bit | Name | Meaning |
|---|---|---|
| 0x01 | dead | |
| 0x02 | moving | the destination follows the position |
| 0x04 | walking | moving at (nearer to) the walk speed than the run speed |
| 0x08 | takeover | the claim takes the creature over from *released by* |
| 0x10 | silent | the takeover is because *released by* is silent |
| 0x20 | release | the decider hands the creature to the receiver |
| 0x40 | on transport | the position is an offset on a transport (a boat, a zeppelin, an elevator) |
| 0x80 | on clock | the creature is untouched and moves by the clock |

### Look

| Field | Type | Meaning |
|---|---|---|
| display, native display, mount display | `u32` × 3 | |
| unit flags | `u32` | `UNIT_FIELD_FLAGS` without in-combat (0x00080000) and skinnable (0x04000000), which are each server's own |
| npc flags | `u32` | `UNIT_NPC_FLAGS` |
| dynamic flags | `u32` | `UNIT_DYNAMIC_FLAGS` without lootable and the tapped flags (0x01, 0x04, 0x08, 0x80) |
| bytes 1 | `u32` | `UNIT_FIELD_BYTES_1` (stand state...) |
| emote state | `u32` | `UNIT_NPC_EMOTESTATE` |
| sheath | `u8` | the first byte of `UNIT_FIELD_BYTES_2` |
| scale | `f32` | |
| aura count | `u8` | at most 64 |
| auras | [aura record](Game-Messages#aura-record) × count | |

(Update fields of [UpdateFields.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Entities/Object/Updates/UpdateFields.h),
unit flags of [UnitDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Entities/Unit/UnitDefines.h), dynamic flags
of [SharedDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/shared/SharedDefines.h).)

### Generation

The *generation* names a life of the creature. 0 is the original life; each respawn makes a new one:

```
h          = SHA-256(id of the respawning server || i64(network time of the respawn))
generation = (time << 12) | (first 8 bytes of h, as a little endian u64, & 0xFFE) | 1
```

so that a later respawn has a higher generation, and two servers that respawn a creature in the same millisecond still differ.

### What the receiver does

A state is accepted only from the server it names as decider, for a shared creature the receiver has (and, *on transport*, on a transport of the
same entry), within 600 yards of the sender's player. Then:

1. **Release** (only from the creature's decider as the receiver knows it): see [Hand-over](#hand-over).
2. **Lives.** Unless it is a takeover: a state of an older generation is answered with the receiver's own state if it decides the creature, and
   otherwise ignored. In the same generation, a dead state kills the receiver's living copy (without loot or rewards: those stay with the side
   that killed it), and a living state against a dead copy is answered with the receiver's state if it decides the creature (death wins).
3. **Takeover** is accepted only when it names the decider the receiver knows, is not dead, and (if *silent*) that decider is silent for the
   receiver too. Otherwise a receiver that decides the creature answers with its own state.
4. **Claims.** A newer generation takes the creature over with its claim. Otherwise the claim rule decides; a more engaged situation (untouched,
   negotiated, owned in that order) is not replaced by a less engaged one of another server. A receiver whose claim wins keeps the lower health of
   the two and answers with its state.
5. **A lost claim.** A server that loses its claim sends the winner its threat list (*yield*). In a fight it keeps the lower of the two healths
   (damage done on either side is not undone).
6. **Puppet.** For a creature decided by another server, the receiver makes it a puppet and sets it to the state: a newer life respawns it; the
   faction, the target, the look, the maximum health; the health (in a negotiated fight only when it differs by more than a tenth); a dead state
   kills it after waiting 2.5 seconds for the death event; a moving state moves it to the destination at the given speed, walking or running as
   the flag says; a standing state puts it at the position and orientation. A copy more than 12 yards away from the state's position is put there
   at once. A creature on the clock for both is moved by the clock and not by the state.

## World events

Type 20, reliable. Every event begins with the same two fields:

| Field | Type |
|---|---|
| kind | `u8` |
| key | [entity key](Game-Messages#entity-key) |

| Kind | Name | Sent by, to | Rest of the message |
|---|---|---|---|
| 1 | death | the decider, to the servers on the map | `id` tapper, `u64` generation, `id` the tapper's party (zero: none) |
| 2 | respawn | the server that respawned it, to the servers on the map | `u64` new generation |
| 3 | damage | the attacker's server, to the servers on the map (a summon: to its owner only) | `id` attacker, `u32` amount |
| 4 | healing | (defined: `id` healer, `u32` amount) | |
| 5 | engage | the first attacker's server, to the servers on the map | none |
| 6 | disengage | the decider, to the servers on the map | none |
| 7 | player hit | the attacker's server, to the victim's server | below |
| 8 | object down | the server whose object was used up, to the servers on the map | `u32` seconds until it comes back |
| 9 | object up | the server whose object came back, to the servers on the map | `u32` seconds (0) |
| 10 | ask | a server that heard no claim, to the servers on the map; or to one peer | none |
| 11 | face | a server whose player talks to the creature, to its decider | none |
| 12 | engage request | a server whose player a puppet wants to attack, to its decider | none |
| 13 | yield | the loser of a double claim, to the winner | `u8` count (at most 8), count × (`id` character, `f32` threat) |
| 14 | aura | a server whose player put an aura on a puppet, to its decider | `id` caster, `u32` spell, `i32` duration, `i32` max duration, `u8` stacks, `u8` beneficial |
| 15 | summon gone | the owner of a summon, to the servers on the map | none |

* **Death.** The tapper is the first character that damaged the creature. A receiver whose player is the tapper takes the kill as its own player's
  (rewards, and the corpse's loot follows the party rules of [Loot](Loot)). A receiver whose player is in the tapper's party, alive and within the
  game's reward distance of the corpse, gives its player the party's share of the kill (credit, experience, reputation) by its game's rules, as if
  the party's kill were its own. Any other receiver shows the creature dead, without loot. A receiver that already showed it dead (a state came
  first) still gives the party's rewards once.
* **Respawn.** The receiver takes the new generation and brings its copy back if it is dead. The decider respawns its creatures by the game's own
  respawn time; a puppet that is dead past its respawn time MAY be respawned by any server that sees it so: that server claims it as untouched.
* **Damage.** Every receiver lowers its copy's health (and kills a copy that reaches zero; the death is announced by the decider only); the
  decider also adds the threat. An amount above twice the maximum health is ignored.
* **Engage** makes the sender a participant; **disengage** makes the creature untouched and removes the sender from the participants.
* **Ask.** The decider answers with its state, to the asker only.
* **Face.** The decider turns the creature to face the talker's mirror, if it is not in a fight.
* **Engage request.** The decider engages the creature against the requester's mirror (if the creature lives, is not in a fight, and the mirror
  lives), and adds the requester to the participants.
* **Yield.** The decider keeps, for each listed attacker, the higher of its own and the given threat.
* **Aura.** The decider puts the aura on the creature with the caster's mirror as caster, if the caster is within 120 yards, the creature lives,
  the spell is not passive, no duration exceeds one hour and the game allows it (assist or attack); a harmful aura puts the caster on the threat
  list. The aura then shows in the states.
* **Object down / up.** Game objects of the world database (key kind 2) that are used up (a chest opened, a herb gathered) disappear on every
  server for the given time, and come back. The game object state changes that a receiver makes itself because of the event are not told again.

### Player hit

A hit on a character of another server is applied by the server that owns the character:

| Field | Type | Meaning |
|---|---|---|
| kind, key | `u8` 7, entity key | the attacking creature (a zero key when the attacker is a player) |
| victim | `id` | the character hit |
| amount | `u32` | |
| from | `u8` | 0: a creature the sender decides; 1: the sender's player (or its pet); 2: a creature the sender decides hits the victim's summon |
| summon | entity key | only with `from` 2: the victim's summon |

The receiver applies the damage to its player (or its summon) only if the victim is its own, the attacker's copy is within 80 yards, the game
allows the attacker to attack the victim at this moment (a hit that arrives after a duel ended, from a player who may not attack, is refused), and
the amount is plausible: at most 1500 or 60% of a creature's maximum health, whichever is more, or for a player at most 2500 or the victim's maximum
health, whichever is more. A copy of a character on another server never dies of a hit: its owner decides.

## Creature list

Type 34, keyed channel, key `0x3FFF000000000001`. Every 10 seconds each server tells each responding linked peer on its map and instance which
creatures it decides within 260 yards of that peer's player:

| Field | Type | Meaning |
|---|---|---|
| count | `u16` | at most 200 |
| entries | count × (`u32` spawn, `u64` generation, `u8` flags) | flags: 1 dead, 2 in combat |

The entries are creatures of the world database on the sender's map and instance (as in its presence). A receiver that has not heard a claim for a
listed creature takes the sender as its decider (and makes it a puppet), so that it is not taken for a creature nobody decides. A receiver that
decides a listed creature itself answers with its state (the claim rule settles it). A receiver whose copy has another generation, or is dead
against alive, asks for the state (*ask*, to the sender, at most every 10 seconds per creature).

## Summons

Type 38, keyed channel, one key per summon (the reference implementation uses `0x4000000000000000 | (mix64(h) >> 2)` with `h` a hash of the key).

A creature that a server makes during play (a script's summon, a pet, a guardian, a totem) belongs for its whole life to that server, which tells
the others its state under a key of kind 3 made of its own character identifier and a number:

```
spawn = ((network time in seconds & 0xFFF) << 20) | (counter & 0xFFFFF)
```

The others show a puppet of it as a summon of the summoner they know; they remove it when told (*summon gone*), when the owner's link ends, or
when no state of it came for 10 seconds. It is never claimed, taken over or handed over; hits on it go to its owner (*damage*, or *player hit*
with `from` 2). A server shares at most 64 summons and shows at most 64 of each peer. Summons made by a mirror's actions do not exist on the
mirror's server's peers (mirrors cast nothing); vehicles and charmed creatures are not shared.

The owner sends the state when the summon starts a new movement or dies (it looks ten times a second) and every second otherwise, to the peers near
it:

| Field | Type | Meaning |
|---|---|---|
| key | entity key | kind 3, owner = the sender |
| flags | `u8` | dead, moving and walking as in the entity state |
| entry | `u32` | |
| level | `u8` | |
| name | `str` (at most 4096) | the creature's name (a pet's name of its player's choosing) |
| summoner kind | `u8` | 0 none; 1 a character; 2 a creature |
| summoner | `id` or entity key | with kind 1 the character, with kind 2 the creature |
| health, max health | `u32` × 2 | |
| x, y, z, orientation | `f32` × 4 | |
| destination x, y, z, speed | `f32` × 4 | only when moving |
| phase mask | `u32` | |
| faction | `u32` | |
| target | `id` | the character it attacks, or zero |
| look | look | |

A receiver accepts it only from the summon's owner, on its own map and instance, within 600 yards of the owner's player, for a creature template it
knows. It makes the puppet at the position the first time (not when the state is dead), and then applies the state like a puppet's entity state.

## Movement by the clock

Untouched creatures that walk a waypoint path or wander around their spawn point move by the **clock**: their position is a pure function of the
network time, of data every server has (the path, or the spawn point and wander distance) and of the creature's identity. No server decides their
movement and none sends it: every server moves its own copy, and the entity state only says (flag *on clock*) whether the creature is on the clock
for its decider. A creature leaves the clock when it is not untouched, dead, in a fight or returning from one; it rejoins it where the clock has it.

The same build computes the same positions to the last bit: the functions use only IEEE double arithmetic and the standard square root, sine,
cosine and rounding, as given here. Positions, speeds and the wander distance are single precision (`f32`) values; the difference of two
coordinates is computed in single precision and then used in double precision, so a distance is
`sqrt(double(dx)² + double(dy)² + double(dz)²)` with `dx = b.x - a.x` computed as `f32`, and an interpolated coordinate is
`f32(a.x + double(b.x - a.x) * f)`. The reference is [Clock.h](https://github.com/Project-Eternal/mod-p2p/blob/HEAD/src/core/Clock.h).

```
mix64(x):   x = x + 0x9E3779B97F4A7C15
            x = (x xor (x >> 30)) * 0xBF58476D1CE4E5B9
            x = (x xor (x >> 27)) * 0x94D049BB133111EB
            return x xor (x >> 31)                          (all modulo 2^64: splitmix64)
unit(h)     = (h >> 11) / 2^53                              (a double in [0, 1))
identity    = mix64((u64(map) << 32) xor spawn)
offset(identity, period) = mix64(identity) mod period       (0 when the period is 0)
```

**Which creatures.** A shared creature whose default movement is a waypoint path or random wandering, that is not in a formation, not on a
transport, cannot fly, and has no scripted AI (its AI is not `SmartAI` and it has no script name). A path qualifies when it has at least 2 nodes and
no node has an event, a smooth transition, spline points, or the land or take-off move type. Wandering qualifies with a wander distance of at least
1 yard.

**A path** is walked as a ring: from node 0 (after its delay) to node 1, wait there, to node 2, wait, ..., from the last node back to node 0, wait
its delay. Each node `i` has a position `p`, a delay `d` (ms) and the speed `v` of the walk that *ends* at it: the node's velocity if it has one,
else the creature's walk or run speed by the node's move type.

```
walk(i)  = |p(i) - p(i-1)| / v(i) * 1000                    (3D distance; node -1 is the last node)
cycle    = llround(sum over all nodes i of walk(i) + d(i))   (0 if fewer than 2 nodes or a speed is not positive)
t        = (time + offset(identity, cycle)) mod cycle        (in [0, cycle))
```

From `t`, go through `k = 1, 2, ..., n` (with `a = node (k-1) mod n`, `b = node k mod n`): if `t < walk(b)` the creature walks from `a` to `b`, at
the fraction `t / walk(b)` of the way (positions as floats of the double interpolation), moving toward `b` at `v(b)`; otherwise subtract `walk(b)`,
and if `t < d(b)` it stands at `b`; otherwise subtract `d(b)` and go on. (At the end of the ring by rounding: it stands at node 0.)

**Wandering** is a sequence of slots. With the spawn point `s`, the wander distance `r`, the walk speed `v`:

```
pause    = 4000 + mix64(identity xor 0xA5A5) mod 6001                      (4 to 10 s)
slot     = ceil(2 * r / v * 1000) + pause                                   (0 if r or v is not positive)
dest(k)  : h = mix64(identity * 0x9E3779B97F4A7C15 + k)                     (k as u64, modulo 2^64)
           angle = unit(h) * 2 * pi
           dist  = r * (0.25 + 0.75 * unit(mix64(h)))
           dest  = (s.x + cos(angle) * dist, s.y + sin(angle) * dist, s.z)
t        = time + offset(identity, slot * 64)
k        = floor(t / slot),   into = t - k * slot
```

During slot `k` the creature walks in a straight line (on the plane) from `dest(k - 1)` to `dest(k)` at speed `v`, then stands at `dest(k)` until
the slot ends. Each server puts a wandering creature on its own ground height.

**Moving the copy.** Every second, each server moves each creature on the clock toward where the clock has it one second later (at the speed that
covers that distance in a second, at most 1.6 times the run speed, walking or running by the nearer of the two speeds); a creature more than 25
yards from its place (or more than 2 yards the first time) is put there at once.
