# Everyday Queries

The questions people actually ask a Destiny agent, and the command that answers
each one. Agnostic: every persona uses the same archive.

Run from the Grimoire root with `db/query.py`, or from an agent root with
`lore/db/query.py`. Add `--json` for scripts. Every command on this page was
run against the shipped archive.

## Lore questions

| Ask | Command |
|---|---|
| "What happened at the Collapse?" | `search "collapse" --limit 10` |
| "Tell me about the Hive" | `search "hive" --activity menagerie --limit 10` |
| "What is the Sword Logic?" | `search "sword logic" --limit 10` |
| "Who is Savathûn?" | `entity "Savathûn"` |

## Character voice

| Ask | Command |
|---|---|
| "What would Eris say about the Moon?" | `character "Eris Morn" --about moon --limit 20` |
| "Give me a Drifter line about Gambit" | `character "drifter" --about gambit --limit 20` |
| "Give me a Zavala line" | `character "Zavala" --limit 20` |

## Quote checks

| Ask | Command |
|---|---|
| "Is this line canon?" | `verify "<line>"` |
| "Did Eris say it?" | `verify "<line>" --speaker "Eris Morn"` |
| "Is this the whole line?" | `verify "<line>" --speaker "Eris Morn" --exact` |
| "Check several lines" | `verify-many "Sounds peachy." "Clean up and move out." --speaker "Drifter"` |

Exit code `1` means the line is not canon. Never ship an unverified quote.

## Items and gear

| Ask | Command |
|---|---|
| "What is the lore on Bad Juju?" | `item bad-juju` |
| "Find a weapon by name" | `find-item "Bad Juju"` |
| "What does this armor say?" | `item <slug>` |

## Activities, seasons and events

| Ask | Command |
|---|---|
| "What is Salvation's Edge about?" | `activity salvations-edge` |
| "What happened in Season of the Haunted?" | `search "haunted" --season haunted --limit 10` |
| "What is in Festival of the Lost?" | `event festival-of-the-lost` |
| "What is missing from the archive?" | `coverage` |

## Books and records

| Ask | Command |
|---|---|
| "Read me the Books of Sorrow" | `book books-of-sorrow` |
| "What does the Remembrance record say?" | `record "Remembrance"` |
| "List the books" | `list books` |

## Discovery

| Ask | Command |
|---|---|
| "What can I search by?" | `stats` |
| "Which speakers exist?" | `list speakers` |
| "What activities are covered?" | `coverage` |

## Related

- [Query CLI](Query-CLI.md) for filters and output.
- [Reference Commands](Reference-Commands.md) for a one-page cheat sheet.
- [Skills](Skills.md) for how an agent loads this surface.
