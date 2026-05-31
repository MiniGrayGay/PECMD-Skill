# SHEL

- Raw heading: `'SHEL'`
- Category: `startup-session`
- Source lines: `2783-2801` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SHEL`

## Help Text

```text
命令: 'SHEL'
格式: SHEL [-user|-sys] [-shel:"自动命令"] <文件名(含路径)|TEAM或EXEC开始的命令>[,密码BASE字符串]
[,重试次数]
功能: 加载指定的SHELL，并将SHELL锁定。  -user强制配合MAIN -user。 -sys直接强制为系统SHELL
参数: ■SHELL文件名(含路径，可使用环境变量)
■密码是英文字母和数字，区分大小写。
■省略密码BASE字符串时会自动登录，默认的重试机会为3次。
SHEL├──┼──────────────────────────────────────────────┨
示例: SHEL %SystemRoot%\EXPLORER.EXE
备注: ※本命令功能与EXEC $相似，修改进程中关机代码(挂接"ExitWindowsEx"函数)。
※本命令同时具有锁定SHELL的功能，当SHELL被杀时能自动加载SHELL。
※本命令建议与HIDE命令一起使用，可以达到较好的目的。
※本命令不能在命令行中使用，只能在配置文件中使用。
※SHEL命令必须在 HOTK 和 HIDE 命令之后。
```

## Related Examples

- `示例\SHEL切换到Explorer.wcs` - themes=startup-shell,flow-functions,process-dll
- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\最精简PECMD.INI\PECMD.INI` - themes=startup-shell,messages-events-hotkeys
