# Quests

Type 29. Quest progress is always the player's own server's. Other servers need it in two cases: the scripts they run for the player's
[acts](Acts) ask about the actor's quests, and a party member shares a quest.

| Step | Name | Channel | Rest of the message |
|---|---|---|---|
| 1 | share | reliable | `u32` quest |
| 2 | result | reliable | `u8` code |
| 3 | answer | reliable | `u8` code |
| 4 | log | keyed (key 4) | the quest log (below) |

A server handles quest messages only from a peer whose [mirror](Characters) it has; others are ignored (the log comes again within 20 seconds).

Codes are the game's `QuestShareMessages` of [QuestDef.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Quests/QuestDef.h)
(0 sharing, 1 cannot take, 2 accepted, 3 declined, 4 busy, 5 log full, 6 has it, 7 finished it, ...).

## Quest log

A server sends its player's quest log to every linked peer when it changes (the reference implementation looks twice a second) and at least every
20 seconds. The receiver sets the quest log of its mirror of the sender to it, read only: the receiver's game never changes it.

| Field | Type | Meaning |
|---|---|---|
| step | `u8` | 4 |
| count | `u16` | the number of quests below |
| quests | count × quest | each quest whose status is not "none" |
| rewarded count | `u32` | at most 20000 |
| rewarded | `u32` × rewarded count | the quests handed in |

A quest:

| Field | Type | Meaning |
|---|---|---|
| quest | `u32` | |
| status | `u8` | `QuestStatus` of QuestDef.h: 1 complete, 3 incomplete, 5 failed, 6 rewarded |
| timer | `u32` | the time left of a timed quest |
| item counts | `u16` × 6 | the counts of the item objectives |
| creature or object counts | `u16` × 4 | the counts of the kill and use objectives |
| player count | `u16` | the count of the player kills objective |
| explored | `u8` | 1: the exploration objective is done |

## Sharing a quest

1. A player shares a quest. If the game allows it, the sharer's server sends *share* to every member of the party on another server that is in
   touch.
2. The member's server runs the game's own checks on its player: it already has the quest (6), it finished it (7), it cannot take it (1), its log
   is full (5), it is busy with another offer (4), else 0. It answers *result* with that code. On 0 it shows the offer to its player as coming from
   the sharer's mirror (or takes an automatically accepted quest at once), only if the sharer is a member of its group and on the same map.
3. The member's player answers. Its server checks again that the quest can be taken, adds it when accepted, and sends *answer* with the code (2
   accepted, 3 declined...) to the sharer's server.
4. The sharer's server shows the result and the answer to its player as the game shows them for a member on the same server.
