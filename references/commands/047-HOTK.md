# HOTK

- Raw heading: `'HOTK'`
- Category: `startup-session`
- Source lines: `1487-1507` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HOTK`

## Help Text

```text
命令: 'HOTK'
格式: HOTK [--delall] [?[.]返回名] [辅助按键+]<按键字母|#虚拟按键代码>[,热键命令]
功能: 设置系统级热键，并指定该热键执行的命令(.EXE 或 .CMD 或 .BAT)，支持PECMD的内部命令。
参数: ※辅助按键: 4个辅助按键(Alt、Ctrl、Shift和Win)可用字符串表示，辅助按键间用"+"连接。
■按键字母: 简单按键("a"～"z"或"0"～"9")可用字母表示，"A"～"Z"表示带SHIFT。其它按键要用前导
符"#"连按键代码表示。可以直接用后面的VK_名字(VK_可省),或附录替代串，支持16进制。
■按键代码: 由前导符"#"接虚拟按键代码组成，见示例1和示例2，支持16进制数值。
■热键命令: 必须是 PECMD 支持的有效命令。 --del表示删除。
HOTK: 示例 HOTK #255,EXEC PECMD.EXE SHUT 或 HOTK Ctrl + Alt + #36,EXEC PECMD.EXE 或 HOTK ?V #255
备注: ※第1个示例是按下电源键调用PECMD的SHUT功能关机。
※本命令不能在命令行中使用，只能在配置文件中使用。
※建议抛弃 PELOGON 。 热键个数不限。
※热键的注册结果写在注册表"HKEY_LOCAL_MACHINE\SOFTWARE\PELOGON"项下。
※HOTK是实时的，随时可用，立即生效。
※一般通过SHEL命令加载SHELL时，才能通过HOTK命令注册热键。※现在1:正常系统也可用;2:立即生效。
```

## Related Examples

- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\最精简PECMD.INI\PECMD.INI` - themes=startup-shell,messages-events-hotkeys
- `示例\正常系统系统热键2.wcs` - themes=startup-shell,flow-functions,messages-events-hotkeys
