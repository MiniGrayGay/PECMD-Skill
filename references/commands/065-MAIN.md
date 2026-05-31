# MAIN

- Raw heading: `'MAIN'`
- Category: `startup-session`
- Source lines: `1952-1965` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `MAIN`

## Help Text

```text
命令: 'MAIN'
格式: MAIN[*]  [--user] [--wait] [文件路径|TEAM或EXEC开始的命令]
功能: 初始化桌面，接管 Ctrl+Alt+Del，并创建新进程执行 LOAD 功能。 --user为用户级
参数: ■指定初始化的配置文件路径。*表示立即隐藏守护进程。如指定文件不存在而#102脚本非空，用#102
MAIN├──┼──────────────────────────────────────────────┨
示例: MAIN %SystemRoot%\System32\PECMD.INI
备注: ※MAIN命令创建LOAD进程，执行完LOAD功能后会驻留内存，安装盘键钩子，挂接"ExitWindowsEx"函数。
※建议不要用PELOGON.EXE，直接用PECMD MAIN。
※LAOD命令完成LOAD文件的功能后会自行退出内存，其它的参照LOAD命令的说明。
```

## Related Examples

- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\LOAD函数.wcs` - themes=startup-shell,flow-functions,process-dll,messages-events-hotkeys; subs=FUN2
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\SWIN穿透操作.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page1
- `示例\tips-ts.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=Mouse_In,MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
