# RUNS

- Raw heading: `'RUNS'`
- Category: `process-dll-ipc`
- Source lines: `2679-2692` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `RUNS`

## Help Text

```text
命令: 'RUNS'
格式: RUNS <程序命令>,<启动项名称>
功能: 设置Windows的启动项
参数: ■程序命令为EXE、CMD、BAT各种可执行的命令，可带参数；启动项名称为文字。
RUNS├──┼──────────────────────────────────────────────┨
示例: RUNS PECMD.EXE EXEC !%CurDrv%\外置程序\DRIVER\STARTDRIVER.CMD,安装驱动。
备注: ※原REGI命令可实现相同的功能，只是用REGI命令表示需要文字太长，才将这一功能单独做成一条命令。
程序命令和启动项名称半角英文","，可用全角中文"，"代替或变量传入。
※本命令不能在命令行中使用，只能在配置文件中使用。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
