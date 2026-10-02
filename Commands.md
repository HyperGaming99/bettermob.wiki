# Commands

Alias: `/bmob`. Permission for every command: `bettermob.admin` (default: op).

| Command | Description |
|---|---|
| `/bettermob spawn <id> [amount]` | Spawn a registered mob at your location |
| `/bettermob give <item> [player] [amount]` | Give a registered item. Without a player it goes to you |
| `/bettermob skill <id> [player]` | Run a skill by hand, with you (or the player) as caster |
| `/bettermob list` | List all registered mob IDs |
| `/bettermob packs` | List packs in `packs/` and whether they are enabled |
| `/bettermob debug [off\|info\|verbose\|filter <id>\|filter clear\|chat]` | Show or change the debug output. Permission `bettermob.debug` (included in `bettermob.admin`) |
| `/bettermob reload` | Reload config, mobs, skills, items and packs |

All IDs tab-complete. `/bettermob skill` is the quickest way to test a skill without
reproducing the trigger that normally fires it.

`reload` re-reads the files. Mobs that are already spawned keep the definition they were
spawned with until they are respawned (or their chunk is loaded again).

## Debug output

Set `Debug: off|info|verbose` in `config.yml` (default `off`), or change it while the server runs with `/bettermob debug`. `reload` resets it to the config value.

| Level | Logs |
|---|---|
| `info` | Every trigger that fires and whether its event was cancelled, every skill run and why it stopped (conditions, target conditions, cooldown, `castinstead`), AI goals that are missing together with the goals the mob type does have |
| `verbose` | Everything from `info`, plus every mechanic with its targeter, target count and parameters, `cancelskill`, failed conditions, BetterModel bone offsets, `shoot` and `totem` |

`/bettermob debug filter <id>` limits the output to a mob id, skill id or player name (call it again to add more, `filter clear` removes them). `/bettermob debug chat` also sends the output to you in chat. While debug is off nothing is built or logged.
