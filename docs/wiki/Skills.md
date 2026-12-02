# Skills

A skill is a small instruction package an agent loads when a task matches it.
The Grimoire ships one: `destiny-grimoire`. It teaches an agent how to query
the archive, how to verify a quote and where the limits are.

This page is agent-agnostic. It applies to every persona in the series and to
any runtime that can read a markdown file.

## What the skill enables

| It can | It cannot |
|---|---|
| Find a character's canon lines | Invent a line the archive does not contain |
| Look up books, records, items, activities, seasons and events | Browse the live internet or a live game API |
| Check a quote against the canon before speaking | Decide whether a quote fits a persona |
| Report coverage gaps honestly | Fill a gap with a guess |
| Query from a shell or an MCP client | Require an account, key or network call at query time |

The persona decides voice. The skill decides facts. Keep them separate: a
verified line still has to fit the character's point of view.

## Where it lives

- Source: `skills/destiny-grimoire/SKILL.md` in the Grimoire repository.
- Deployed agents: reachable through the `lore/` mount at
  `lore/skills/destiny-grimoire/SKILL.md`. The agent repos do not install a
  separate copy.
- Canon: `db/grimoire.db` (Grimoire root) or `lore/db/grimoire.db` (agent root).

## How an agent loads it

1. Read `SKILL.md` when the conversation needs lore, a quote check, an item, a
   season, an activity, a record or a coverage answer.
2. Use the query CLI (`db/query.py`) or the MCP adapter, never `source/`.
3. Verify before quoting: `verify "<line>" --speaker "<Name>"`.
4. If the archive has no answer, say so. A gap is a valid result.

OpenCode and other skill-aware runtimes look for skills in their own skills
directory. To enable discovery, copy or symlink `skills/destiny-grimoire` into
that directory. The agent repos do not do this automatically. A runtime without
skill support can simply be pointed at `SKILL.md` and told to follow it.

## How it composes with a persona

| Layer | Owns | Example |
|---|---|---|
| Persona | voice, history, boundaries | "The Drifter calls you kid" |
| Skill | facts, queries, verification | `character "drifter" --limit 20` |
| Runtime | tools, memory, permissions | file access, subagents, MCP |

A persona without the skill can still talk; it cannot check a line. The skill
without a persona can answer questions; it has no voice. Together they produce
a character who is both in voice and in canon.

## Related

- [Agent Series](Agent-Series.md) for the roster and consult IDs.
- [Query CLI](Query-CLI.md) and [Reference Commands](Reference-Commands.md) for
  the command surface.
- [MCP Server](MCP-Server.md) for clients without a shell.
