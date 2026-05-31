---
name: pecmd-scripting
description: "Create, modify, review, organize, and troubleshoot PECMD2012 / WinPE Commander scripts and configuration files. Use for PECMD.INI, .WCS/.WCI/.WCX scripts, GUI windows and controls, tables, PE variables, process/DLL calls, disk/partition/registry/network operations, and any task that needs the bundled generated PECMD help and example indexes in references/."
---

# PECMD Scripting

Use this skill for PECMD2012 / WinPE Commander work in this folder.

## Reference Library

Start with `references/navigation.md`. It explains the generated reference set and the lookup flow.

Use these files as needed:

- `references/help-overview.md`: global PECMD usage notes, supported controls, built-in variables, and startup guidance from the beginning of the official help.
- `references/command-index.md`: all 135 extracted command/help sections with aliases, categories, source line ranges, and detail file paths.
- `references/commands/`: one UTF-8 Markdown file per command/help section, extracted from the PECMD2012 Chinese help corpus.
- `references/examples-index.md`: every indexed text-like source example, with detected commands, subroutines, themes, and high-risk commands.
- `references/examples-by-command.md`: reverse index from command name to all examples that use it.
- `references/examples-by-theme.md`: task-oriented index, useful when the user asks for a feature rather than a command.
- `references/assets-index.md`: metadata for archives, images, DLLs, binaries, SWF files, and other non-text assets referenced by the source examples.
- `references/summary.md`: compact command frequency and high-risk example list.
- `references/best-practices.md`: hand-maintained practical notes migrated from `PECMD-Pro-Max`, covering variables, GUI patterns, threads, DLL calls, string parsing traps, and WinPE startup caveats.

The repository is packaged for skill use: generated `references/` files are bundled, while raw help files, raw example trees, executables, compatibility-test files, and rebuild scripts may be absent.

## Lookup Workflow

For a command-specific task:

1. Search `references/command-index.md` for the command.
2. Open the matching file under `references/commands/` for exact syntax and remarks.
3. Search `references/examples-by-command.md` for real scripts using that command.
4. Treat example paths as provenance from the source corpus; do not assume the raw `示例/` tree is bundled.

For a task-specific request:

1. Open `references/best-practices.md` when the request involves non-trivial variables, GUI events, threads, DLL calls, parsing, startup, or troubleshooting.
2. Open `references/examples-by-theme.md` and choose the closest theme, such as `gui-controls`, `tables-lists`, `disk-partition`, `startup-shell`, `device-network-ipc`, or `messages-events-hotkeys`.
3. Inspect two or three representative examples before writing code.
4. Follow the command detail files for exact parameter order and edge cases.

Useful local searches:

```powershell
Select-String -LiteralPath 'references\command-index.md' -Encoding UTF8 -Pattern 'TABL|ENVI|THREAD'
Select-String -LiteralPath 'references\examples-by-command.md' -Encoding UTF8 -Pattern '^## TABL ' -Context 0,40
rg --encoding utf-8 -n "ENVI @.*\\.Sel|TABL" references
rg --encoding utf-8 -n "FORX|--qd|ForceLocal|LPOS|SED" references\best-practices.md
```

## Encoding Rules

- Preserve an existing script's encoding. Inspect before editing.
- When creating a new WCS and the user does not specify an encoding, write UTF-16LE with BOM. The PECMD author confirmed UTF-16LE with BOM is the recommended encoding.
- Supported generated WCS encoding modes are: UTF-16LE with BOM, UTF-8 without BOM, UTF-8 with BOM, GBK/CP936, and GB18030.
- Manual WinPE compatibility test with identical WCS content: GBK/CP936, GB18030, UTF-8 without BOM, UTF-8 with BOM, and UTF-16LE with BOM ran normally; UTF-16BE with BOM did not run.
- Do not generate UTF-16BE WCS unless explicitly requested for negative testing.
- When reading existing `.WCS/.wcs`, detect UTF-8/UTF-16 BOM first, otherwise try UTF-8, then GB18030/GBK if UTF-8 fails.
- Keep generated `references/*.md` as UTF-8 Markdown.

## PECMD Editing Rules

- Prefer the organized references over memory. PECMD has many compact suffixes, positional parameters, and legacy spellings.
- Use `references/best-practices.md` for migrated Pro-Max experience before generating complex GUI, threaded, DLL, parsing, or startup scripts.
- Preserve empty comma fields in commands; argument position matters.
- Quote real paths containing spaces, especially with `LOAD`.
- Prefer readable multi-line `_SUB` / `_END`, `FIND`, `IFEX`, and block forms over dense one-liners unless matching existing style.
- Use PE variables for reusable functions and threaded scripts. Many examples start with:

```pecmd
TEAM ENVI^ ENVIMODE=1| ENVI^ FORCELOCAL=1
```

- Use `CALL Name` for normal functions, `CALL * Name` for current object/context calls, and `CALL @WindowName` for window objects.
- Use `ENVI @Control.Property=value` or `ENVI @Control=value` for GUI/control state.
- The official help documents `Visible`; some legacy examples use `Visable`. Prefer `Visible` for new code unless modifying a file that already uses the legacy spelling.

## Safety

Treat scripts using `DISK`, `PART`, `SHOW`, `FILE`, `REGI`, `HIVE`, `HKEY`, `SERV`, `DEVI`, `SHUT`, `DFMT`, `EJEC`, `FBWF`, or `USER` as high risk.

Before changing disk, partition, registry, service, boot, or destructive file behavior:

- Inspect `references/summary.md` and the relevant command detail file.
- Prefer query/list/logging code first.
- Do not assume disk numbers, partition numbers, or drive letters are stable across WinPE boots.
- Require explicit target disk, partition, registry key, service name, or file path when generating destructive commands.

## Validation

Validate the packaged skill with:

```powershell
$env:PYTHONUTF8='1'; python C:\Users\6\.codex\skills\.system\skill-creator\scripts\quick_validate.py .
```
