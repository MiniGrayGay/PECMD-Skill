# NAME

- Raw heading: `'NAME'  'FNAM'`
- Category: `variables-strings-data`
- Source lines: `2206-2221` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `NAME`, `FNAM`

## Help Text

```text
命令: 'NAME'  'FNAM'
格式: NAME [-ext] <变量名><=><文件名>
FNAM [-ext] <变量名><=><文件名>
功能: 返回指定文件名的基本名(无目录、无扩展名) ；-ext则保留扩展名。
FNAM: 参数 ■变量名: 用于保存主名的变量名称；
■文件名: 合法的文件名称。
示例: NAME  fNam=C:\Windows\System32\calc.exe 或 NAME aExt=X:\Path1\Path2\FileName
备注: ※示例1结果是"calc"，示例2返回结果是FileName；
※FDIR、FDRV、FEXT 的返回值都可以用 FIND 命令检测或比较。
※支持  \\?\Harddisk0Partition2\A.TXT    \\?\HarddiskVolume5\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\列出所有网卡.WCS` - themes=flow-functions,variables-strings,device-network-ipc,files-registry-shortcuts
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\复杂_长REG.reg.ini` - themes=variables-strings,files-registry-shortcuts
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
