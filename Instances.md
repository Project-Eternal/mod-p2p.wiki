# Instances

Type 24, reliable. The instance of a party (a dungeon or a raid) is kept by the server of every member, wherever the member is, so that leadership
can pass to any member and the party's progress survives the leader. All members' servers name the party's copy of an instance by the same
[instance key](Rooms-and-Presence#instance-key), computed from the party identifier and the map.

## The decider

The creatures of an instance are decided by one server: the **decider**, always one whose player is inside. Every member's server computes it the
same way:

* the current decider stays while its player is inside (its presence has the instance key) and it responds (something came from it in the last 5
  seconds);
* otherwise the leader's server, if the leader is inside;
* otherwise the first member inside, in the order of the group's members;
* otherwise (or without a group) the server itself.

Inside an instance, the decider claims every creature of it ([Creatures](Creatures#who-decides)). The state of an encounter in progress cannot be
handed over: a fight ends as a wipe when, and only when, the decider changes.

## Record

| Field | Type | Meaning |
|---|---|---|
| kind | `u8` | 1 |
| key | `u64` | the instance key |
| party | `id` | the party |
| map | `u32` | |
| difficulty | `u8` | the game's difficulty of the map |
| version | `u32` | grows by one with every change |
| encounters | `u32` | the mask of the completed encounters |
| data | `str` (at most 8000) | what the instance's script saved (its own text format) |
| dead count | `u32` | at most 5000 |
| dead | count × (`u32` spawn, `u32` respawn time) | the creatures of the world database that are dead, with the Unix time in seconds at which they come back |

The `data` text is written and read by the instance scripts of the game, which are the same for all servers of the reference implementation (see
`InstanceScript` in EternalCore); a server with other scripts cannot read it but keeps and passes it on.

* **Inside.** The decider looks at its instance every 2 seconds and sends the record to every member when it changed, to a member that joined at
  once, and to all members every 30 seconds.
* **Nobody inside.** The leader's server sends the records it holds for the party to the members who lack them (a new member at once, everyone
  every 30 seconds).
* **Asking.** A member that has no record of the party asks the leader once, and again when the members change:

  | Field | Type |
  |---|---|
  | kind | `u8` 2 |
  | party | `id` |

  The leader's server answers with every record it holds for that party, if it is the leader of that party.

A receiver accepts a record only if the party is its own, the sender is a member of its group, and the version is newer than the one it holds. It
stores the record under a local instance of its own, binds its player to it (permanently for a raid), and marks the dead creatures for that
instance with their respawn times. A member inside an instance that another server decides applies the newest record to the live instance: it loads
the script's data once, and shows the creatures listed as dead as dead.
