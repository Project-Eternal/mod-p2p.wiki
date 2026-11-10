# Friends

Friends, followers and the ignore list are each server's own lists; the protocol carries only what the other side needs.

## Being online

A friend is *online* for the friends list when it is [in touch](Rooms-and-Presence#in-touch). Its status (away, busy) is bit 0 and bit 1 of the
`status` field of its [presence](Rooms-and-Presence#presence), its zone the `zone` field. A change of either reaches every server that hears the
presence.

To see a friend come online from anywhere in the world, the two servers both join the [pair room](Rooms-and-Presence#private-rooms) of the two
characters: the friend's server because the character is its follower (below), the other because the character is its friend.

## Friend

Type 22, reliable, to the character added or removed.

| Field | Type | Meaning |
|---|---|---|
| added | `u8` | 1: the sender's player added the receiver's character as a friend; 0: removed it |
| (reserved) | `u32` | 0 |

The sender asks for a link to the character when the list changes and sends the message when the link is up. The receiver, unless its player
ignores the sender:

* on 1, remembers the sender's character as a *follower* (a character that has its player as a friend), tells its player that the character added
  them as a friend, and joins the pair room. The reference implementation keeps at most 50 followers, forgetting the oldest;
* on 0, forgets the follower.

## Ignore list

A character on a server's ignore list does not exist for that server: no link is made to it, its announcements and hellos are ignored, it gets no
mirror and none of its messages is shown. An ignored follower is forgotten.
