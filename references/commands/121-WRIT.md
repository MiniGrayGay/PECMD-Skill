# WRIT

- Raw heading: `'WRIT'`
- Category: `variables-strings-data`
- Source lines: `3368-3391` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `WRIT`

## Help Text

```text
命令: 'WRIT'
格式: WRIT[-UNICODE|-UNICODEB|-UTF8] [*fix] [*-nl] [*v] [*fv] 文件名称,[修改位置],[文件数据]
功能: 以字符串(行)的形式修改指定文件的数据。*fix:孤立的回车也当作换行 *-nl后面不追加换行 *v:写到变
量 *fv:内容是变量名 *c:先清空  *nobom:无BOM
参数: ■文件名称: 合法的文件名，支持环境变量解释；-为标准输出，--为标准错误输出，忽略位置。
■修改位置: 由前导"$"、"+"、"-"和行号组成，格式为"[$][+|-]<行号>"； 默认为+0。
前导"$"表示将"文件数据"内的环境变量展开；
前导"+"表示在指定行号位置用"文件数据"加插一行；
WRIT: 前导"-"表示删除指定行号的一行；
省略"+"和"-"时表示用"文件数据"替换指定的一行；
行号用数值表示，"0"表示操作最后一行，行号设置不合理时 PECMD 将不作任何操作。
■文件数据: 字符串，用于加插或替换文件中某行的数据，修改位置带前导"$"时支持环境变量解释。
-UNICODE -UNICODEB -UTF8指文件编码，有BOM时以BOM为准。
其它编码：-GBK -BIG5 -UNI -UNIBE -ANSI -编码数字
示例: WRIT C:\BOOT.INI,+0,C:\AVLDR.NT6=Window_7_PE 或 WRIT C:\BOOT.INI,+0,C:\AVLDR.NT5=Window_PE
备注: ※WRIT命令只适用于修改纯文本文件，如CMD、BAT批处理文件和菜单配置文件； CONOUT$为调试终端
※WRIT命令和LOOP命令必须位于单独一行，不能套在 FIND、IFEX、TEAM 命令内。
※支持  \\?\Harddisk0Partition2\A.TXT    \\?\HarddiskVolume5\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\TEST_FILE_PATH.wcs` - themes=variables-strings,process-dll,files-registry-shortcuts,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\调用进程传回数据-标准错误输出.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\调试终端.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\进程同步.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts
