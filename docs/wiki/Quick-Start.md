# Quick-Start

Get the Grimoire running in 5 minutes.

## Requirements

| Need | Version | Used for |
|---|---|---|
| Git | any current release | clone and updates |
| Python | 3.8+ | query CLI and local build |
| `curl` | any current release | download prebuilt database |

## Install

```bash
git clone https://github.com/sagaciouszu/destiny-agent-grimoire.git
cd destiny-agent-grimoire
mkdir -p db
curl -fsSL https://github.com/sagaciouszu/destiny-agent-grimoire/releases/latest/download/grimoire.db -o db/grimoire.db
python3 db/query.py stats
```

## Sync Agents

```bash
bash scripts/sync-live-agents.sh
```

## Next Steps

- [Query CLI](Query-CLI.md) for filters and JSON output
- [Platform Notes](Platforms.md) for your OS
- [Agent Setup](Agent-Setup.md) to deploy character agents