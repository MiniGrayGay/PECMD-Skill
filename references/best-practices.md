# PECMD Best Practices

Hand-maintained practical notes distilled from `PECMD-Pro-Max`, reconciled with the local PECMD2012 help, examples, encoding tests, and the author-confirmed WCS encoding recommendation.

Use this file when writing non-trivial scripts, debugging variable scope, GUI events, DLL calls, loops, string parsing, startup behavior, or thread communication. For exact command syntax, still open the generated command file under `references/commands/`.

## New Script Baseline

- Save new `.WCS` files as UTF-16LE with BOM unless the user requests another supported mode.
- Do not copy the Pro-Max default of `#code=65001` into new scripts by habit. Use `#code=65001` only for an intentionally UTF-8 script; use `#code=936` only for an intentionally GBK/CP936 script. The file bytes and `#code` declaration must match.
- Put modern interpretation and local-variable behavior at the top of reusable scripts:

```pecmd
ENVI^ EnviMode=1
ENVI^ ForceLocal=1
SET$ &NL=0d 0a
SET$ &TAB=09
```

- Preserve empty comma fields. PECMD command parameters are positional.
- Quote paths with spaces, especially `LOAD "C:\Program Files\...\file.wcs"`.
- Put complex logic in named `_SUB` blocks. `_SUB` declares a callable block and does not run until `CALL`.

## Execution Model

- Command-line mode runs one command, for example `PECMD.EXE ENVI $PPPoE=OK`.
- Script mode loads a file, for example `PECMD.EXE LOAD C:\PECMD.INI`.
- `MAIN path\PECMD.INI` is the standard WinPE entry because it loads the script and starts the Windows message loop needed by GUI windows.
- GUI windows are usually `_SUB` blocks called with `CALL @WindowName`. Normal functions use `CALL Name`; current object/context calls use `CALL * Name`.
- `EXIT FILE` stops the whole script. `EXIT _SUB` returns from the current function. `EXIT CONTINUE`, `EXIT LOOP`, `EXIT FORX`, and `EXIT BREAK` are loop-control forms.
- File-level and function-level `{` blocks should start at column 1. Inside `TEAM`, `LOOP`, `FIND`, or `IFEX`, `{}` means a grouped command body.
- `_SUB`, `WRIT`, and `LOOP` should be on their own lines. Do not define `_SUB` inside `FIND`, `IFEX`, or `TEAM`.
- Valid comment markers include `//`, `;`, and the backtick. Put a space before inline comments, for example `SET &a=1 // comment`.
- A line whose first non-space character is `\` is continued from the previous line.

## Variables

| Layer | Read syntax | Common write syntax | Lifetime |
|---|---|---|---|
| Environment variable | `%var%` | `ENVI var=value` or `ENVI $var=value` | Process-level, inherited by child processes |
| PE global variable | `%&::var%` | `SET &::var=value` | Cross-function, cross-thread, file-level |
| PE local variable | Usually `%&var%` | `SET &&var=value` or `SET &var=value` with `ForceLocal=1` | Current `_SUB` or `{}` scope |
| PE nearest lookup | `%&var%` | `SET var=value` or `ENVI &var=value` | Finds nearest local/global match; creates local when missing under `ForceLocal=1` |

- `ENVI^ ForceLocal=1` makes `ENVI` and `SET` default to PE local variables. Use it in new reusable scripts.
- `ENVI^ EnviMode=1` makes empty variable references expand to an empty string and avoids legacy multi-pass surprises.
- `SET` is effectively `ENVI &`: it creates or changes PE variables, not environment variables.
- `%Desktop%` is the environment variable form; `%&Desktop%` is the PE variable form.
- Use `&::` variables for deliberate cross-thread communication.
- Use `ENVI-env` or `SET-env` only when you intentionally need to bypass `ForceLocal=1` and operate on environment variables.
- `SET~ &&dest=Source.Key` performs indirect dereference: expand the right side as a variable name, then read that variable.
- `ENVI-ret %~1=%&value%` writes a return value into the variable name passed by the caller.
- A `^` prefix pre-expands the command. Use it for dynamic variable names inside loops, for example `^SET`, `^ENVI`, `^CALC`, or `^IFEX`.

## Flow And Parsing Traps

- `FORX ... &&item, { }` declares the loop variable with `&&`, but read it inside the loop as `%&item%`, not `%&&item%`.

```pecmd
FORX *NL &list,&&line,
{*
    SET &value=%&line%
}
```

- `FIND` and `IFEX` use different comparison prefixes:
  - `FIND`: `$` = string compare, `|` = floating compare, `#` = integer compare.
  - `IFEX`: `$` = floating compare, `|` = string compare, `#` = integer compare.
- Empty string checks commonly use `FIND $%&var%=,` or `FIND *=var,`. Non-empty can use `FIND *<>var,`.
- In `FIND`, a bare token is a literal string. Prefer `FIND $%&var%=value` for variables.
- `CALC &J=1+2` is valid, but if the expression starts with a variable, add spacing: `CALC &J= %&I% + 1`. Keep spaces around subtraction, for example `3 - 2`.
- Literal percent signs in strings must be doubled as `%%`.
- `MSTR` defaults to space-delimited fields. Use `MSTR*` for TAB-delimited text and `MSTR -delims:xx` for explicit delimiters.
- `MSTR <N->` means field N through the end; `<-1>` means the last field; `<~N>` strips surrounding quotes.
- `LPOS &&pos=needle,,%&haystack%` searches for `needle` inside `haystack`. Do not reverse the arguments.
- `SED` defaults to regex mode. A dot matches any character; use `\.` or literal mode when replacing an actual dot. Count `0` replaces all matches; negative counts replace from the end.
- `FIND --wid*@ &var` returns TAB-delimited rows: index, window ID, control ID, parent window ID, thread ID, process ID, type, title. Parse rows with `FORX *NL` and fields with `MSTR*`.

## GUI Patterns

- Window functions follow this shape:

```pecmd
_SUB MainWindow,L200T120W520H320,Title,[closeCmd],[icon],[style],[mask] [-flag]
    ITEM BtnOk,L20T20W100H28,OK,CALL OnOk
_END
```

- Common window flags include `-top`, `-nocap`, `-nosysmenu`, `-trap`, `-size`, `-maxb`, `-minb`, `-ntab`, `-scale[:DPI]`, `-csize`, `-na`, and `-layer`.
- Use `ENVI @Control=value` for text and `ENVI @Control.Property=value` for state.
- Common operations: `.Enable=0|1`, `.Visible=0|1`, `.POS=L:T:W:H`, `.POS=?;&L:&T:&W:&H`, `.SENDMSG=...`, `.POSTMSG=...`.
- The official property spelling is `Visible`. Some legacy SDK examples use `Visable`; keep it only when preserving existing style.
- Process-local visibility is `ENVI @Control.Visible=0|1`. Cross-process/window-ID visibility uses `ENVI @@Visible=WindowID:0|1`.
- Control notification message handlers use an underscore prefix, for example `ENVI @Table1.MSG=_%&::WM_RBUTTONDOWN%: CALL OnRightClick`. Window-level messages omit the underscore.
- For resizable windows, save initial positions with `ENVI @Control.POS=?` and handle `WM_SIZE` (`0x0005`) to recalculate layout.
- `TABL` bulk data is usually TAB-separated. Typical operations:

```pecmd
ENVI @Table1.Val=1*;%&rows%
ENVI @Table1.Sel=?;&sel
ENVI @Table1.Val=?%&sel%.1;&firstColumn
ENVI @Table1.Val=?*;&count
ENVI @Table1.Val=-*
```

- `LIST` can be cleared with `ENVI @List1.VAL=`, appended with `ENVI @List1.ADD=item`, selected by 1-based index with `ENVI @List1.isel=2`, and queried with `ENVI @List1.QUERY=;&items`.
- For context menus, define a menu `_SUB` and open it with `CALL @--popmenu MenuName`.

## Threads

- Prefer PE variables in threaded code. Environment variables are process-level and can race across threads.
- Use `&::name` for deliberate cross-thread state.
- `THREAD* CALL Worker` keeps a persistent/shared relationship in persistent stacks such as windows or `*` functions.
- Plain `THREAD CALL Worker` copies variables to an independent child thread.
- In non-persistent `{}` blocks, `THREAD*` and `THREAD` both copy local variables; use `&::` for reliable communication.
- Use `THREAD -waitx` rather than `THREAD -wait` when the GUI message loop must keep pumping messages.
- Use `POSTMSG` or a window message handler to notify the UI thread after background work.

## DLL Calls

- Windows API calls normally use stdcall/PASCAL; use `--c` only for CDECL functions.
- Prefer comma-separated parameters with `--qd` and explicit type prefixes:

```pecmd
CALL $ --qd --ret:&&r user32.dll,GetSystemMetrics,#0
CALL $ --qd --ret:&&hwnd user32.dll,FindWindowW,$Progman,#0
SET$ &buf=*260 0
CALL $ --qd --ret:&&r kernel32.dll,GetWindowsDirectoryW,*&buf,#260
```

- Do not use dot syntax such as `Func.#Param`; it does not parse reliably.
- Integer arguments need `#`; Unicode string arguments need `$`; ANSI string arguments use `@`; PE buffer addresses use `*&buf`.
- Use `--bool` when the Windows API returns `BOOL`.
- Use `CALL $ --ret:&&h ,-LoadLibrary,^user32.dll` to load a DLL, call by handle with `*%&h%`, and release with `CALL $ ,-FreeLibrary,*%&h%`.
- If `GetProcAddress` or buffer output behaves oddly, prefer direct function-name calls or built-in commands.
- Before reaching for DLL calls, check built-ins: `FIND --wid*@`, `FIND --pid*@`, `REGI`, `EXEC*`, `IFEX MEMU=?`, and `IFEX C:\=?`.

## Startup And WinPE

- `INIT IU,3000` is a common startup form: install PECMD tray support and detect USB removable disks with a timeout.
- Public WinPE builds should avoid `INIT K` unless specifically needed; it installs a low-level keyboard hook.
- `SHEL` sets the Windows shell and can auto-reload it when killed. If scripts use `HOTK` or `HIDE`, place `SHEL` after those commands.
- `OnShutdown.wcs` under `%SystemRoot%\System32\` is automatically run before shutdown, reboot, logout, suspend, hibernate, poweroff, lock, or unknown shutdown events.
- Do not assume disk numbers, partition numbers, or drive letters are stable in WinPE. Locate removable media by marker files or explicit user targets.

## Quick Troubleshooting

- DLL returns empty: verify a simple `GetTickCount`, then add `--qd`, `#` integer prefixes, `$` string prefixes, and `*&buf` for output buffers.
- Loop variable empty: in `FORX`, read `%&item%`, not `%&&item%`.
- `MSTR` returns empty: print the source value, check the delimiter, then try `MSTR*` or `MSTR -delims:09`.
- `LPOS` wrong: check the argument order, `needle,,haystack`.
- `SED` replaces too much: remember it is regex by default.
- Window enumeration parsing wrong: `FIND --wid*@` rows are TAB-delimited; use `MSTR*`.
- GUI handler not firing: control notifications need `_msg#`; window messages do not.
- Text garbled: preserve existing encoding; for new WCS use UTF-16LE with BOM unless the user requested another supported encoding.

