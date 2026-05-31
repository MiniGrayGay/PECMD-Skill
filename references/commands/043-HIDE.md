# HIDE

- Raw heading: `'HIDE'`
- Category: `other`
- Source lines: `1422-1436` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HIDE`

## Help Text

```text
命令: 'HIDE'
格式: HIDE
功能: 隐藏 PECMD.EXE 进程。
参数: ■无
HIDE├──┼──────────────────────────────────────────────┨
示例: HIDE
备注: ※本命令目的是隐藏 PECMD.EXE 进程，以防被其它程序或人为误杀。
※本命令不能在命令行中使用，只能在配置文件中使用。
※SHEL命令必须在 HOTK 和 HIDE 命令之后。
※只有通过SHEL命令加载SHELL时，HIDE命令才能隐藏PECMD.EXE进程。
```

## Related Examples

- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\格式化分区信息.wcs` - themes=gui-controls,tables-lists,variables-strings,disk-partition
- `示例\特别执行PENetwork.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=MYRUN
- `示例\特殊捕捉.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
