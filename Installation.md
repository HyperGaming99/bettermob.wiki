# Installation

## Requirements

- Paper (or a fork) **1.21+**, Java 21. Folia is supported.
- [BetterModel](https://modrinth.com/plugin/bettermodel) and/or ModelEngine if you want
  custom models. Without them mobs still spawn and run their AI and skills, they just keep
  their vanilla look.

## Install

1. Download `bettermob-<version>.jar` from the
   [Releases](https://github.com/HyperGaming99/bettermob/releases) page.
2. Put it into `plugins/` together with BetterModel (and/or ModelEngine).
3. Start the server. BetterMob creates `plugins/BetterMob/` with a few example files.

## Folder layout

```
plugins/BetterMob/
├── config.yml        # DisabledPacks: [...]
├── mobs/             # mob files
├── skills/           # skill files
├── items/            # item files
└── packs/
    └── some_pack/
        ├── mobs/
        ├── skills/
        └── items/
```

- Files can be nested in any depth of sub-folders.
- Folder names inside a pack are matched case-insensitively (`Mobs`, `mobs`).
- If two mobs, skills or items share an ID, the one loaded first wins and the console
  logs a warning for the other.

## Your first mob

Create `plugins/BetterMob/mobs/my_pig.yml`:

```yaml
Type: PIG
Display: '&dFancy Pig'
Health: 20
```

Then run `/bettermob reload` and `/bettermob spawn my_pig`.

To give it a model, add a model skill (see [Skills](Skills)):

```yaml
Skills:
  - model{mid=my_model_id} @self ~onSpawn
  - model{mid=my_model_id} @self ~onLoad
```

`my_model_id` must exist in BetterModel. Test it first with `/bettermodel spawn my_model_id`.
