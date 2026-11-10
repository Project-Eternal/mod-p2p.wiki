# Transfers

Type 23, reliable. A transfer moves goods (items and money) from one server's player to another's: a mail, the payment of a cash on delivery
mail, a gift in a trade, the exchange of a trade. Two rules hold whatever happens to the connection:

* **goods are never lost**: when a server cannot be sure of the outcome, it chooses the outcome that may duplicate goods rather than lose them;
* **no side is favoured**: both servers follow the same rules, and at the latest at the deadline a player who plays by the rules has got back at
  least what they gave.

The goods a player gives are taken out of their bags (or out of the mail) and held by their own server in a record, the *escrow*, before the other
server hears of them. *Returning* the escrow means making it an ordinary mail in the giver's own mailbox.

Every transfer has a random 128-bit identifier. Every message begins with:

| Field | Type | Meaning |
|---|---|---|
| step | `u8` | below |
| transfer | `id` | the transfer |

| Step | Name | Direction | Rest of the message |
|---|---|---|---|
| 1 | offer | giver to receiver | `u8` kind, `i64` sent at, `i64` deadline, `blob` (at most 65536) content |
| 2 | received | receiver to giver | none |
| 3 | too late | receiver to giver | none |
| 4 | record | each side of an exchange to the other | `blob` (at most 65536) trade record |
| 5 | acknowledgement | each side of an exchange to the other | none |

A server asks for a link to the other character while a transfer is open (and joins their [pair room](Rooms-and-Presence#private-rooms)), and
sends again what it owes every 10 seconds while linked and when the link comes up.

## One way transfers

Kinds of offers:

| Kind | Name | Deadline | Delivered |
|---|---|---|---|
| 1 | mail | sent at + 7 days | into the mailbox |
| 2 | payment of a cash on delivery mail | sent at + 7 days | into the mailbox |
| 3 | gift of a trade | the acceptance + 1 hour | into the bags if the trade window is still open, else by mail |
| 5 | loot | | into the mailbox (the reference implementation does not send this kind; party loot uses [Loot](Loot)) |

Kind 4 is the exchange (below) and is never an offer.

```
giver                                                    receiver
the goods are taken: the escrow holds them
                 --------- offer (id, deadline, sent at, goods) -------->
                                                         delivers them, and keeps the id: an offer
                                                         that repeats is answered "received" again,
                                                         never delivered again
                 <---------------- received (id) ------------------------
the escrow is deleted
or, at the deadline without "received" (or on "too late"): the escrow is returned to the giver
```

The receiver of an offer:

1. If it holds the transfer already: answers *received* and does nothing else.
2. If its network time is past the deadline: answers *too late* and delivers nothing.
3. If its player ignores the giver: answers *too late* (the goods go back).
4. Checks the content: money and cash on delivery at most 2,000,000,000 copper, at most 12 items, every item
   [plausible](Game-Messages#item-description). Content that fails is dropped without an answer.
5. Delivers: a gift into the bags if its trade window waits for it ([Trade](Trade)), everything else as a mail from the giver's character. A mail
   with items that is not a returned mail becomes readable when the receiver's mail delivery delay (one hour by default) has passed since `sent at`.
   A gift or loot that goes to the mailbox gets a subject and text of the receiver's own.
6. Records the transfer as received, together with the delivery, and answers *received*. It keeps the record until one hour after the deadline.

The giver deletes the escrow on *received*. On *too late*, or at the deadline without *received*, it returns the escrow. A returned mail comes back
as that mail, flagged as returned; a returned gift with a subject and text of its own.

The one case in which both players have the goods: the receiver delivered just before the deadline and its *received* arrived after the deadline,
or never.

### Content

| Field | Type | Meaning |
|---|---|---|
| subject | `str` (at most 200) | |
| body | `str` (at most 2000) | |
| money | `u32` | copper |
| cash on delivery | `u32` | copper the receiver must pay to take the items, 0: none |
| stationery | `u8` | the mail's stationery (41 is the default; see `MailStationery` in [Mail.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/game/Mails/Mail.h)) |
| checked | `u8` | mail flags: 0x02 returned, 0x08 payment of cash on delivery (`MailCheckMask` in Mail.h) |
| trade | `id` | a gift: the trade it comes from; else zero |
| item count | `u32` | at most 16 |
| items | [item description](Game-Messages#item-description) × count | |

The content MUST end where its last item ends.

### Mail and cash on delivery

A mail that the sender's player writes to a character of another server becomes a transfer of kind 1, sent at the moment the player sent it. When
the receiver's player pays a cash on delivery mail, its server sends a transfer of kind 2 with the amount as money, flagged 0x08. When the receiver
returns the mail unpaid, its server sends it back as a transfer of kind 1 flagged 0x02.

The giver of a cash on delivery mail keeps its record after *received*, until a payment of exactly the asked amount arrives from that character, or
the mail comes back returned with the same first item: the record ends then.

## Exchanges

An exchange is a trade in which both sides give (or an enchantment is part of it, see [Trade](Trade)). Its transfer identifier is the trade's
identifier. Each server holds its own escrow and its own *trade record*: what its player gives and receives, as its player saw the trade.

| Field | Type | Meaning |
|---|---|---|
| trade | `id` | the trade |
| pays | `u32` | the money this side gives, after the two sums are settled against each other |
| receives | `u32` | the money this side receives (at most one of the two is not zero) |
| enchant | `bool` | an enchantment is part of the trade |
| I enchant | `bool` | this side's player casts it (else the other side's on this side's item) |
| spell | `u32` | the enchanting spell, or 0 |
| enchanted item | [item description](Game-Messages#item-description) | the item it goes on (which never leaves its owner) |
| gives count, gives | `u32` (at most 16), item descriptions | the items this side gives, in the order of the trade slots |
| gets count, gets | `u32` (at most 16), item descriptions | the items this side receives |
| reagents count, reagents | `u32` (at most 16), item descriptions | what the enchanter's spell consumes (and the item that casts it) |

The record MUST end where its last reagent ends. Two records *mirror* each other when the trades are equal, each side's gives are the same items as
the other's gets (in order), each side's pays equal the other's receives, the enchant flags are equal, and with an enchantment the I-enchant flags
differ, the spells are equal and the enchanted items are the same item.

Each server sends its *record* (step 4) and, once it holds the other's, an *acknowledgement* (step 5: "I hold your record"). A server

* on the other's record: checks that it mirrors its own; if not, the trade does not happen: it returns its own escrow (both servers see the
  mismatch). If it does, it keeps it and acknowledges;
* **completes** when it holds the other's record and the other's acknowledgement of its own: it delivers what the other gives (into the bags if
  the window is open, else by mail), applies the enchantment if its player's item is the enchanted one, and deletes its escrow. After completing it
  still acknowledges a repeated record, until one hour after the deadline;
* at the deadline (one hour after the acceptance), without the other's record: returns its own escrow. The other cannot have completed, since that
  needs this server's acknowledgement, which was never given;
* at the deadline, with the other's record but without its acknowledgement: cannot know whether the other completed, so its player gets both: its
  own escrow back and what the other gives, in one mail.

A record that arrives before the server has begun its own side of the exchange is kept for it (the reference implementation keeps up to 16).
