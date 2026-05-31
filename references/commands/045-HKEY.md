# HKEY

- Raw heading: `'HKEY'`
- Category: `startup-session`
- Source lines: `1452-1470` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HKEY`

## Help Text

```text
命令: 'HKEY'
格式: HKEY[$*]  [辅助按键+]<按键字母|#虚拟按键代码>,<热键命令>
功能: 设置活动窗口或程序级热键，并指定该热键执行的命令。
参数: ※后缀"$"则程序运行时均有效(默认)，不可重用。*本窗口活动时才有效，不同窗口可重用, 个数不限。
■辅助按键: 4个辅助按键(Alt、Ctrl、Shift和Win)可用字符串表示，辅助按键间用"+"连接。
■按键字母: 简单按键("a"～"z"或"0"～"9")可直接表示，"A"～"Z"表示带SHIFT。可以直接用后面表中
的VK_名字(VK_可省),或附录替代串。
■按键代码: 由前导符"#"接虚拟按键代码组成，见示例1和示例2，支持16进制数值。
■热键命令: 必须是 PECMD 支持的有效命令。 --del表示删除。(窗口被KILL时立即全删除其HKEY)
示例: HKEY #255,SHUT R 或 HKEY Ctrl+Alt+#0x41,DISP W800H600B16F75 或 HKEY Ctrl+Alt+D,TEMP @Delete
备注: ※该命令可以位于_SUB命令和_END命令之外(用$)，以执行某些功能。 参照_SUB、CALL命令说明。
※示例1表示按下电源键调用SHUT命令重启，示例2表示按下Ctrl+Alt+A调用DISP命令设置显示模式。
※示例3表示按下Ctrl+Alt+D调用TEMP命令清除临时目录，注意设置的热键不能与其它程序的热键冲突。
```

## Related Examples

- `示例\HKEY注销.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,RemoveHKEY,OnITEM1
- `示例\HKEY注销2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnITEM1
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\正常系统系统热键.wcs` - themes=flow-functions,messages-events-hotkeys
- `示例\窗口HKEY.WCS` - themes=flow-functions,messages-events-hotkeys; subs=WIN1,WIN2
- `示例\窗口热键.wcs` - themes=gui-controls,flow-functions,process-dll,messages-events-hotkeys; subs=WIN1
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
