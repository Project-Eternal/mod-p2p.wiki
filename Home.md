# mod-p2p protocol

mod-p2p lets the game servers of different players meet. Every player runs a server of their own (in the reference setup, an
[EternalCore](https://github.com/Project-Eternal/EternalCore) server compiled to WebAssembly and embedded in the web page of the game client). The
servers find each other through a relay node, a general purpose MQTT broker, open encrypted links to each other, and keep their worlds in agreement:
the other players appear in each world, chat and parties work across servers, goods change hands, creatures are decided by one server at a time.
Nobody hosts a game server for others.

This wiki is the description of the protocol between those servers. It is meant to be complete: an implementation that follows it, written for any
server core, can join the same network and work with every other server that speaks it. It is a living standard: it describes the protocol as it is
now and changes with it. Earlier states of the protocol are kept only in the history of this wiki.

What happens inside a server (how the module hooks into the core, how it stores its records, how the page hosts the network code) is not part of
the protocol and is described only where another server can observe it.

## Layers

```
+-------------------------------------------------------------------+
| Game messages      characters, chat, party, trade, creatures, ... |  types 16 and up
+-------------------------------------------------------------------+
| Node messages      ping, presence, reliable and keyed channels    |  types 1 to 15
+-------------------------------------------------------------------+
| Links              encrypted, authenticated frames between two     |
|                    servers (hello, data, reset)                    |
+-------------------------------------------------------------------+
| Rooms              signed announcements, discovery of peers        |
+-------------------------------------------------------------------+
| Transport          relay nodes (MQTT topics) and direct WebRTC     |
|                    data channels                                   |
+-------------------------------------------------------------------+
```

* [Encoding](Encoding): the byte format every message uses.
* [Transport](Transport): how bytes travel: the topics of a relay node, the inboxes, the last will, the direct WebRTC link and its signalling.
* [Identity and cryptography](Identity-and-Cryptography): accounts, characters, certificates, signatures, the private shard key.
* [Rooms and presence](Rooms-and-Presence): the names under which servers meet, the signed announcements, the presence record, who links to whom.
* [Links](Links): the handshake, the encrypted frames, the reset, closing.
* [Node messages](Node-Messages): ping and pong, presence, the reliable channel, the keyed channel.
* [Routes and network time](Routes-and-Network-Time): the choice between relay nodes and the direct link, and the shared clock.
* [Game messages](Game-Messages): the list of game message types and the structures they share.
  * [Characters](Characters): what a player looks like and how it moves (snapshot, movement, auras on another player).
  * [Chat](Chat): say, yell, emotes, whispers, channels, party chat, random rolls.
  * [Party](Party): invitations, the party record, the state of members.
  * [Friends](Friends): friends, followers, the ignore list.
  * [Transfers](Transfers): mail, gifts and exchanges of goods with their guarantees.
  * [Trade](Trade): the trade window between two servers.
  * [Quests](Quests): quest logs and quest sharing.
  * [Duels](Duels): duels between two servers.
  * [Instances](Instances): the shared instance of a party.
  * [Creatures](Creatures): authority over creatures and objects, their states and events, summons, movement by the clock.
  * [Spells and packets](Spells-and-Packets): forwarded game packets, channelled spells, creature texts, effects on another server's character.
  * [Acts](Acts): the acts of a player that set scripts off, replayed on the other servers.
  * [Loot](Loot): the loot of a party.
  * [World changes](World-Changes): the changes game masters make to the world of a realm.

## Conventions

* MUST, MUST NOT, SHOULD and MAY are used in their usual sense: a server that breaks a MUST does not interoperate; a SHOULD is what the reference
  implementation does and what other servers expect, with reasons to differ in special cases.
* Times are in milliseconds. *Network time* is UTC corrected by the offset the servers agree on ([Routes and network time](Routes-and-Network-Time));
  every time stamp in a message is network time unless a page says otherwise.
* Distances are in yards, positions are the coordinates of the 3.3.5a game (build 12340).
* A *server* is one player's game server; its *player* is the one character logged in on it. The protocol identifies a server by the network
  identifier of that character.
* Where a message carries a structure of the 3.3.5a game (a movement block, a spell packet, an enumeration), the page links to the definition in
  EternalCore, which is the reference implementation of the game side. The reference implementation of this protocol is
  [mod-p2p](https://github.com/Project-Eternal/mod-p2p) itself, and for the transport the page script
  [`web/p2p.js`](https://github.com/Project-Eternal/Client/blob/HEAD/games/WoW/SR-WoW/web/p2p.js) of the client.

## Versions

Every announcement carries the version of the presence record, which is the version of the protocol (currently **4**). A server links only with
servers that announce its own version: a peer whose announcements carry another version is seen but never linked to. A change that makes servers
unable to understand each other raises the version.
