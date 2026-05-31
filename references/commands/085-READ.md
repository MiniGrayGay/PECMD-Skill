# READ

- Raw heading: `'READ'`
- Category: `variables-strings-data`
- Source lines: `2568-2591` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `READ`

## Help Text

```text
命令: 'READ'
格式: READ[-UNICODE|-UNICODEB|-UTF8] [*fix] <文件名称>,[读取位置[+行数]],[变量名称]
READ [*fix] [-[*]],<读取位置[+行数]>,<变量名称>,<被读内容|被读内容变量名>
READ [*fix] --,<读取位置[+行数]>,<变量名称>
功能: 以字符串(行)的形式读取指定文件的数据。其它编码：-GBK -BIG5 -UNI -UNIBE -ANSI -编码数字
参数: ■文件名称: 已存在的文件名，支持环境变量解释；*fix:孤立的回车也当作换行(加密BAT/CMD)
■读取位置: 行号，小于0表示读取行数，0表示最后一行，其余数值读取指定的行号，支持16进制数值；
默认1。为*或**或*r则全部；*换行作为间隔；*r为回车换行作为间隔，两者可以相互转换。**为原始
内容换行。行数默认1 ，0表示到结尾。
■变量名称: 字符串，用于保存读取结果的的变量名。默认READLINE。
■被读内容: 将从此多行串内容读入。一般为由EXEC*来获取或ENVI拼装。此时文件名为-或空或-*；-*[?
]则此为被读变量名(?测编码)。-UNICODE -UNICODEB -UTF8指文件编码，可简为-UNI -UNIB，BOM优先
■格   式3: 从标准输入读入,位置一般为1，每次一行。
示例: READ %CurDir%\Memu.LST,10,CurLine 或 READ %CurDir%\Memu.LST,0,LastLine
READ  -,10,Line,%&MSG%    或    READ  -*,10,Line,&MSG
备注: ※READ命令只适用于读取纯文本文件，如菜单配置文件。读原始内容GETF
※支持UD文件： ud:UD文件名:UD内部文件名
※支持  \\?\Harddisk0Partition2\A.TXT    \\?\HarddiskVolume5\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD2012读取整个文件.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\PECMD4不能运行的代码.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\test_read_cmd.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\内存成组命令1.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\内存成组命令2.wcs` - themes=startup-shell,variables-strings,messages-events-hotkeys
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\特殊捕捉.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
