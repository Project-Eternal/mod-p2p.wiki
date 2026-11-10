# Party

Type 21. A party (or raid) has a permanent random 128-bit **party identifier**. It is in the [presence](Rooms-and-Presence#presence) of every
member, names the party's [private room](Rooms-and-Presence#private-rooms) (so that a member who comes back finds the others), and names the
party's [instances](Instances). Every member's server keeps its own copy of the group; the server of the **leader** holds the party's state and
sends it as the *party record*, and the members' servers make their copies equal to it. What a player does to the group is also told to the other
members at once, and each copy does the same; the record repairs a copy that drifted.

## Messages

Every party message begins with a `u8` kind. Most kinds share one layout:

| Field | Type |
|---|---|
| kind | `u8` |
| party | `id` |
| target | `id` |
| a | `u32` |
| b | `u32` |
| flag | `u8` |
| extra | kind-specific, optional |

| Kind | Name | Sent by, to | Fields used |
|---|---|---|---|
| 1 | invite | the inviter, to the target | party: the inviter's party (or a new identifier if it has none); target: the invited character; extra: `id` invitation |
| 2 | accept | the invited, to the inviter and to the members of the invited's group | party: the party of the invitation |
| 3 | decline | the invited, to the inviter | |
| 4 | leave | a member who leaves (or disbands), to the members | |
| 5 | kick | the leader, to the members | target: the member removed |
| 6 | set leader | the leader, to the members | target: the new leader |
| 7 | loot rules | the leader, to the members | target: the master looter (or zero); a: the loot method; b: the threshold (item quality) |
| 8 | (not used) | | |
| 9 | raid | the leader, to the members | the group becomes a raid |
| 10 | assistant | the leader, to the members | target: the member; flag: 1 to make an assistant, 0 to unmake |
| 11 | subgroup | a member, to the members | target: the member moved; a: the subgroup |
| 12 | party identifier | any member, to members whose servers may not know it | party: the identifier |
| 13 | invitation reply | the invited, to the inviter | party: the invitation identifier; first byte of target: the result |
| 14 | record | the leader, to the members | its own layout (below) |
| 15 | member state | each member, to the other members | its own layout (below), keyed channel, key 3 |
| 16 | target icon | a member, to the members | a: the icon (0 to 7); extra: an icon token |

Loot methods and qualities are the game's: `LootMethod` in [LootMgr.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Loot/LootMgr.h),
`ItemQualities` in [SharedDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/shared/SharedDefines.h).

A receiver acts only on messages that make sense for its copy: kinds 5, 6, 7, 9, 10 and 11 only if the sender's character is the leader of its
copy of the group; a leave only if the sender is a member; a target icon only from a member.

### Icon token

| Token | Meaning |
|---|---|
| `u8` 0 | nothing marked |
| `u8` 1, `id` | a character |
| `u8` 2, [entity key](Game-Messages#entity-key) | a creature |

A receiver that does not have the marked unit shows no icon for it.

## Invitations

1. The inviter's server sends *invite* with a fresh invitation identifier. If the target's presence already shows another party, the inviter's
   server refuses at once with the game's "already in a group" message and sends nothing.
2. The target's server shows the invitation to its player as if the inviter (its mirror, which MUST be there) had invited, and answers with an
   *invitation reply*: 1 shown, 3 refused (already in a group), 4 busy (another invitation is open). 2 (declined) is defined but the decline is
   sent as kind 3.
3. The player answers. *Accept* goes to the inviter and to the members of the invited's group; the inviter's server completes the join in its copy
   and the joining server takes the party identifier of the invitation. *Decline* goes to the inviter.

The inviter's server clears the invitation (so that the target can be invited again at once) when the reply is not "shown", when no "shown" came
within 10 seconds, when 60 seconds passed without an answer, or when the target's link is lost. Other members' servers do not add the newcomer on
the news of an acceptance: they add it when the leader's record lists it.

## Party identifier

A group that has no identifier yet gets one: the identifier of an invitation it accepted, the identifier its leader made for an invitation, or a
new random one. Each server tells the identifier (kind 12) to every linked member whose server it has not told yet. When two identifiers meet (two
servers made one each), the lower identifier is kept by everybody.

## Record

Kind 14, sent by the leader's server to every member when the record changes and at least every 30 seconds:

| Field | Type | Meaning |
|---|---|---|
| kind | `u8` | 14 |
| party | `id` | |
| version | `u32` | grows by one with every change of the record |
| leader | `id` | the leader's character |
| master looter | `id` | or zero |
| raid | `u8` | 1: a raid |
| loot method | `u8` | |
| threshold | `u8` | |
| member count | `u32` | at most 40 |
| members | count × (`id` character, `u8` subgroup, `u8` flags) | in the order they joined; flags: `GroupMemberFlags` of [Group.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Groups/Group.h) (1 assistant, 2 main tank, 4 main assist) |
| icons | 8 icon tokens | the target icons |

A member's server applies a record only if the sender is the record's leader and a member of its copy, and the party is its own. A record from a
leader other than the one of its copy is applied only if its version is newer than the last one applied (a former leader's late record is
ignored). Applying makes the copy equal to the record: missing members are added, extra members removed, leader, raid, loot rules, subgroups,
assistants and icons set. A record that does not list the receiver's own player means that it was removed, unless the receiver joined less than 10
seconds ago (a record made before the leader heard of the acceptance).

## Member state

Kind 15, keyed channel (key 3), to every linked member: every second when the receiver is on the same map, every 5 seconds otherwise, and at once
when health changed by a tenth of the maximum.

| Field | Type | Meaning |
|---|---|---|
| kind | `u8` | 15 |
| party | `id` | |
| map, zone | `u32` × 2 | |
| x, y | `f32` × 2 | |
| health, max health, power, max power | `u32` × 4 | |
| power type | `u8` | |
| level | `u8` | |
| flags | `u8` | 1 dead, 2 ghost, 4 PvP, 8 away, 16 busy |
| aura count | `u8` | at most 32 |
| auras | count × (`u32` spell, `u8` aura flags) | the visible auras, with the flags of the client's aura slots |

The receiver uses it to show a member that has no mirror (far away, on another map) in the party frames and on the map, as the game shows its own
members. Until a member state arrives, a member in touch is shown from its presence.

## The leader is gone

When the leader is out of touch for 15 seconds, every member's server takes as new leader the first member of its copy, in the order of the members,
that is in touch (its own player counts as in touch), excluding the old leader. Every server comes to the same result from the same record; the new
leader's server then sends records.
