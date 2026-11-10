# Chat

Type 18, reliable.

| Field | Type | Meaning |
|---|---|---|
| kind | `u8` | below |
| language | `u32` | the language of the text (see `Language` in [SharedDefines.h](https://github.com/Project-Eternal/EternalCore/blob/HEAD/src/server/shared/SharedDefines.h)); other meanings for some kinds |
| text | `str` (at most 300; 2000 for kind 9) | |
| channel | `str` (at most 200) | the channel key (kind 5), else empty |
| to | `id` | the addressee (kind 4), else zero |
| number | `u32` | a number whose meaning depends on the kind, else 0 |
| extra | optional | kind 8 only (below) |

| Kind | Name | Sent to | Receiver |
|---|---|---|---|
| 1 | say | peers around within 60 yards | the mirror says the text |
| 2 | yell | peers around within 350 yards | the mirror yells; without a mirror, the text is shown as a yell if the speaker is within 300 yards |
| 3 | emote | peers around within 60 yards | the mirror performs the custom emote text |
| 4 | whisper | the addressee | shown as a whisper from the speaker if `to` is the receiver's character (or zero) |
| 5 | channel | every linked peer | shown in the receiver's channel whose key equals `channel`, if its player is in it |
| 6 | animation | peers around within 60 yards | the mirror plays the emote `number` (see `Emote` in SharedDefines.h) |
| 7 | party | the members of the party | shown as the chat type `number` (party, raid, leader...: `ChatMsg` in SharedDefines.h) if the speaker is a member of the receiver's group |
| 8 | text emote | peers around within 60 yards | below |
| 9 | channels | every linked peer | below |
| 10 | roll | peers around within 40 yards, and the members of the party | below |

The ranges are the sender's choice of addressees; "around" is defined in [Game messages](Game-Messages). A receiver shows chat only from a
character it knows, and never from one its player ignores.

## Channel keys

Two servers compare chat channels by a key:

* a zone channel (General, Trade, LocalDefense...): `z<zone>:<base>`, where `<zone>` is the decimal zone of the speaker and `<base>` the part of
  the name before `" - "` in lower case, for example `z12:general`;
* a custom channel: `c:` followed by the name in lower case.

Channels with a password and the looking-for-group channel are not shared.

## Text emote

Kind 8 is a preset emote (`/wave`, `/bow`...) that the client sends as a text emote:

| Field | Meaning |
|---|---|
| language | the emote number of the client's request |
| text | the target's name as the sender's game knows it, or empty |
| number | the text emote (see `TextEmotes` in SharedDefines.h) |
| extra | when the target is a character: its certificate as a `blob` (at most 1024), then its real name as a `str` (at most 32) |

The receiver shows the emote on the mirror to its players within 40 yards (with the animation of the text emote, if it has one). When the extra
part is there and the certificate is valid, the target is named by the name the receiver's player knows that character by: its own player's name
when the target is its own character, nothing when its player ignores the target, and otherwise the local name, the character being met if it was
unknown.

## Channels

Kind 9 tells which channels the sender's player is in, so that the members of a channel can be listed across servers: `text` is the list of
channel keys separated by line feeds (`\n`). It is sent to every linked peer when the list changes, to a new link, and at least every 20 seconds.
The receiver keeps the last list of each peer (at most 40 keys); a peer in touch whose list holds a channel is listed as a member of it. When a
custom channel (`c:` key) appears in or disappears from a peer's list, the receiver tells its player that the character joined or left the
channel, as the game does for its own members; when a peer goes out of touch it leaves all its channels.

## Roll

Kind 10 is the result of a random roll (`/roll`). The roller's server draws the number; every other server shows that result, never one of its own.

| Field | Meaning |
|---|---|
| language | the minimum |
| number | the maximum |
| text | the result, in decimal |

The receiver shows the roll as the roll of the speaker if the result is between the minimum and the maximum and the speaker is in its player's
group or within 40 yards.

## Whispers

A whisper is sent only over a link. When the addressee is not linked, the sender asks for a link (the pair room of the two characters makes them
find each other, see [Rooms and presence](Rooms-and-Presence#room-names)) and keeps the whisper for up to 10 seconds; it is sent when the link
comes up. A whisper to a character whose server has not been heard in this session is not sent: the game answers as for an unknown player.
