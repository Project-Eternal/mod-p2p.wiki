# World changes

Type 31, reliable. The commands of game masters change the world database: they spawn and move creatures and objects, give a vendor goods, lay
paths, add teleport places, disable spells. On the realms whose world is shared (a setting of each server; the reference configuration shares the
world of realm 2), every such change of the world database becomes a **record** that travels to every server of the realm, through any chain of
meetings, and every server comes to the same rows.

## Records

A record is one commit of the world database:

| Field | Type | Meaning |
|---|---|---|
| author | `id` | the character whose server made the change |
| sequence | `u64` | the author's number of the record: 1, 2, 3, ... |
| time | `i64` | network time of the change |
| row count | `u16` | |
| rows | count × row | |

A row:

| Field | Type | Meaning |
|---|---|---|
| put | `bool` | true: the whole row is written (inserted or replaced); false: the row is deleted |
| table | `str` (at most 256) | a table of the world database |
| cell count | `u16` | |
| cells | count × (`str` name (at most 256), `bool` key, `str` value (at most 1 MiB)) | a put lists every column; a delete lists the key columns |

`key` is true for the columns of the table's primary key. A value is written as text: `N` (null); `I` followed by a decimal integer; `F` followed by
a decimal real number (the reference writes it with 17 significant digits, as `printf` `%.17g`); `T` followed by the hexadecimal UTF-8 bytes of a text; `B` followed by the hexadecimal bytes of a binary value. A row without
a key column is not part of a record. The tables and columns are those of EternalCore's world database
([data/sql/base/db_world](https://github.com/Project-Eternal/EternalCore/tree/HEAD/data/sql/base/db_world)).

## Messages

| Step | Name | Rest of the message |
|---|---|---|
| 1 | have | `u16` count, then count × (`id` author, `u64` highest sequence held) |
| 2 | records | `u16` count, then count × `blob` (at most 4 MiB) record |

* When a link comes up, each server sends *have* with the highest sequence it holds of every author. The other answers with what it holds beyond
  that, for each author, oldest first, in *records* messages of up to 20 records.
* A server whose own world database changes makes a record with its next sequence and sends it to every linked peer.
* A server that receives a record it does not hold (and that is not its own) stores it, applies it, and passes it on to every linked peer except
  the one it came from.

Every server keeps every record of the realm.

## Applying a record

**The later change wins.** For each row (a table and its key values), a server remembers the change it came from (time, author). A row of a record
is written only if the record's time is later than that, or equal with an author identifier that is not lower; otherwise the record is kept but the
row is not changed. So every server comes to the same rows whatever order records arrive in.

**Keys from an author's range.** A row a game master creates gets a key from the author's own range, the numbers from the setting
`World.CustomIdStart` up, which means nothing on other servers. A receiver gives such a key a number of its own, and keeps the pair (author,
domain, theirs, ours) for good, so that later records of that author find the same row. It uses the author's own number when that number is free
on the receiver (so that spawns keep the same number everywhere, which the [creatures](Creatures) rely on), else the next number of its own range.
Keys below `World.CustomIdStart`, and every key when the setting is 0, are the same everywhere and are used as they are. The columns that hold such
keys, and their domains:

| Table | Column | Domain |
|---|---|---|
| `creature`, `creature_addon`, `linked_respawn`, `game_event_creature`, `pool_creature` | `guid` | 1 creature spawn |
| `creature_formations` | `leaderGUID`, `memberGUID` | 1 creature spawn |
| `linked_respawn` | `linkedGuid` | 1 creature spawn |
| `gameobject`, `gameobject_addon`, `game_event_gameobject`, `pool_gameobject` | `guid` | 2 object spawn |
| `game_tele` | `id` | 3 teleport place |
| `creature_addon` | `path_id` | 4 path |
| `waypoint_data` | `id` | 4 path |
| `waypoint_data` | `action` | 5 path script |
| `waypoint_scripts` | `guid` | 5 path script |

A key of a row that is put gets a number if it has none yet; a delete (or a reference) of an author's row that the receiver never had is dropped.

After applying a record, the server reads the changed rows into its game: creature and object spawns one by one (they appear when their part of the
map is loaded), other tables as a whole.
