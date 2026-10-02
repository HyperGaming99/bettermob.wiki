# Commands

Alias: `/bmob`. Permission for every command: `bettermob.admin` (default: op).

| Command | Description |
|---|---|
| `/bettermob spawn <id> [amount]` | Spawn a registered mob at your location |
| `/bettermob give <item> [player] [amount]` | Give a registered item. Without a player it goes to you |
| `/bettermob skill <id> [player]` | Run a skill by hand, with you (or the player) as caster |
| `/bettermob list` | List all registered mob IDs |
| `/bettermob packs` | List packs in `packs/` and whether they are enabled |
| `/bettermob reload` | Reload config, mobs, skills, items and packs |

All IDs tab-complete. `/bettermob skill` is the quickest way to test a skill without
reproducing the trigger that normally fires it.

`reload` re-reads the files. Mobs that are already spawned keep the definition they were
spawned with until they are respawned (or their chunk is loaded again).
