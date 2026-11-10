# Duels

Type 28, reliable, between the challenger's and the target's servers. The duel is the game's own on both servers: each keeps the duel state of its
copy (one player real, the other a mirror).

| Step | Name | Rest of the message | Sent by |
|---|---|---|---|
| 1 | request | | the challenger's server, to the target's server |
| 2 | accept | | the target's server, to the challenger's server |
| 3 | cancel | | either player's server, when its player declines, cancels or forfeits |
| 4 | end | `u8` how | the loser's server, to the winner's server |

* **Request.** The target's server has the challenger's mirror cast the duel spell (7266) on its player, if neither is in a duel and they are
  within 40 yards: its game then places the duel flag and asks its player, as for a challenger on the same server.
* **Accept, cancel.** The receiver replays the answer through the mirror, if the mirror is in a duel with its player.
* **Hits** travel as all hits between players do ([Creatures](Creatures#world-events)): the victim's server applies them, so the loser's server
  decides when the duel ends.
* **End.** `how` is the game's `DuelCompleteType` of
  [SharedDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/shared/SharedDefines.h): 0 interrupted, 1 won, 2 fled. The
  winner's server ends the duel of the mirror that way.
