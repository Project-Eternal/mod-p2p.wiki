# Trade

Type 26, reliable, between the two trading servers. Each server runs the game's own trade window between its player and the mirror of the other;
what a player does in the window is told to the other server, which does the same through the mirror. The goods change hands as a
[transfer](Transfers), never by the game's own completion of the trade.

| Step | Name | Rest of the message | The receiver, through the mirror of the sender |
|---|---|---|---|
| 1 | initiate | `id` trade | opens the trade with its player; the trade identifier is the sender's |
| 2 | begin | | begins the trade (the window opens) |
| 3 | accept | | accepts (below) |
| 4 | unaccept | | takes the acceptance back |
| 5 | cancel | | cancels the trade |
| 6 | gold | `u32` copper | offers that money |
| 7 | set item | `u8` trade slot (0 to 6), [item description](Game-Messages#item-description) | puts a copy of the item into that trade slot |
| 8 | clear item | `u8` trade slot | takes the item out of the slot |
| 9 | busy | | the other player is busy or ignores trades |
| 10 | spell | `u32` spell | the spell of the enchantment the sender's player cast on the item in the slot that is not traded (0: none) |
| 11 | window | `u8` open, `id` trade | the sender's window is open (1) or closed (0); a closed window of the same trade closes the receiver's |

The trade slots are those of the game (6 traded slots and slot 6, which is not traded and holds the item to be enchanted; see `TradeSlots` in
[TradeData.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Entities/Player/TradeData.h)). The copy put into a slot
is made from the description in the mirror's bags and removed when the trade ends; a description that is not plausible is ignored. A server tells
*window* whenever its window opens or closes (it walked away, entered combat...), and closes its own window when the link to the partner is lost.

## Both accepted

The second acceptance completes the trade on both servers: the server whose player accepts second sees the other's acceptance already on the
mirror, and the server that receives *accept* while its own player has accepted sees both. Each server then classifies the trade from its own view:

* money is settled first, so that only the difference changes hands;
* **nothing** changes hands: the window closes as completed;
* only the other side gives (a **gift** to this side): the window stays open and waits for the gift;
* only this side gives: a gift transfer (kind 3) with the trade's identifier;
* both give, or an enchantment is part of the trade: an **exchange** with the trade's identifier ([Transfers](Transfers#exchanges)).

Before the goods leave the bags, the server checks that its player has the money, that every item can be traded, that there are not two
enchantments, and for an enchantment that the item and the materials are there; if not, it cancels the trade (and tells *cancel*). Then it writes
its record, takes what its player gives out of the bags (the enchanter's materials included), and sends the transfer. The deadline is one hour
after the acceptance.

The window stays open until the other side's goods arrive (they go into the bags then, what does not fit by mail), at most 20 seconds; after that
the window closes and the goods arrive by mail. The owner of the enchanted item applies the enchantment when the exchange completes (or is not
confirmed, see [Transfers](Transfers#exchanges)); the item never leaves its owner.

A server that stops while a window is open and not yet accepted cancels the trade and tells *cancel*.
