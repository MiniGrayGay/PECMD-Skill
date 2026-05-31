# SERV

- Raw heading: `'SERV'`
- Category: `other`
- Source lines: `2766-2782` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SERV`

## Help Text

```text
命令: 'SERV'
格式: SERV [-wait] [启动开关] [?返回名] [!]<服务名称>
SERV-create [?返回名] 服务名称,文件,类型,启动,出错处理,依赖,用户,密码,显示名,Group,Tag
SERV-delete [-stop-] [?返回名] 服务名称  //无-stop-含自动停止
启动开关： -boot -system -auto -demand -disabled -delayed-auto  -stop
功能: 启动或停止或查询服务或驱动程序。
SERV: 参数 ■指定服务名称。前导"!"表示停止服务，否则启动服务。
示例: SERV FBWF 或 serv-create imdisk,system32\drivers\imdisk.sys,1,2,0,,,,ImDiskVirtualDiskDriver
备注: 可用此命令来启动FBWF服务(如果安装了的话)，以增加系统盘的可写空间，这样PE就能在光盘上运行了。
查询返回:错误码 ServiceType CurrentState ControlsAccepted Win32ExitCode
ServiceSpecificExitCode CheckPoint dwWaitHint dwProcessId dwServiceFlags
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
