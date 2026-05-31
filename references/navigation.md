# PECMD Reference Navigation

Generated reference library for the `pecmd-scripting` skill. Raw help files and raw example trees are not required for installed skill use.

## Files

- `help-overview.md`: global usage notes, supported controls, and built-in variables before the command reference starts.
- `command-index.md`: all command/help sections with category, aliases, source line range, and detail file.
- `commands/`: one generated detail file per command/help section.
- `examples-index.md`: every indexed source example with detected commands, subroutines, themes, and risk flags.
- `examples-by-command.md`: reverse index from command to examples.
- `examples-by-theme.md`: reverse index from task theme to examples.
- `assets-index.md`: metadata for archives, images, binaries, and other non-text files referenced by the source examples.
- `best-practices.md`: hand-maintained practical notes migrated from `PECMD-Pro-Max`; not generated from help or examples.

## Counts

- Help sections: 135
- Text examples: 392
- Non-text assets: 31

## Command Categories

- `appendix`: 11
- `disk-device-network`: 16
- `files-registry-shortcuts`: 13
- `flow-functions`: 15
- `gui-controls`: 29
- `other`: 10
- `process-dll-ipc`: 7
- `startup-session`: 15
- `variables-strings-data`: 19

## Example Themes

- `device-network-ipc`: 35
- `disk-partition`: 69
- `files-registry-shortcuts`: 64
- `flow-functions`: 354
- `gui-controls`: 239
- `messages-events-hotkeys`: 227
- `misc`: 5
- `process-dll`: 265
- `startup-shell`: 41
- `tables-lists`: 91
- `variables-strings`: 353
- `visual-media`: 42

## Lookup Flow

1. Read `command-index.md` or search `commands/` for exact command syntax.
2. Read `examples-by-command.md` for working examples that use the command.
3. Read `examples-by-theme.md` when the user request is task-oriented rather than command-oriented.
4. Treat source example paths as provenance; the raw `示例/` tree may not be bundled in the packaged skill.
