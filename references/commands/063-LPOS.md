# LPOS

- Raw heading: `'LPOS'`
- Category: `gui-controls`
- Source lines: `1915-1936` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LPOS`

## Help Text

```text
命令: 'LPOS'
格式: LPOS[*] [*] [-case] [[* [*]][~]变量名][,[~]行名]=字符,数值,字符串  //前缀*返回多个位置
LPOS**[*][#$] [-qu] [-delims:分割符] [-case] [[~]变量名][,[~]行名]=子字符串,数值,字符串
功能: 返回指定"字符"在"字符串"左边起出现的位置。  *则后面[字符]是变量名 ~则从右计算位置
参数: ■变量名: 用于保存命令结果的变量名；-case为大小写匹配。
■字符串: 被检测的字符串；可以任意字符，空格
■字  符: 被检测的字符，不区分大小写；可以任意字符，空格。有多个字符作子串模式。为,须紧贴=
■数  值: 指定被检测的字符出现的次数。默认为1.
■LPOS*:  表示查找的是子串。即“=”和“,”间的部分；可以是任意字符与空格。
■LPOS**: 表示查找的是子串,返回空字符分割的字串编号。 数值>=1
***或-qu 兼容MSTR。$仅空格 #仅TAB，或-delims:指定分隔符(支持\n\r\t\v\f\b)。
示例: LPOS iPos=a,2,123A56|1234A6|abcdef 或 LPOS iPos=a,3,123A56|1234A6|abcdef
LPOS*** &&P2="BB FF 199",,AA "BB FF 199" DD
备注: ※当"数值"小于1时返回最右边被检测字符的位置，如上例的结果是15；返回结果为0时表示没有找到。
※该命令按 Unicode 字符串处理，示例1的返回值为12，示例2的返回值为15(与数值为0的结果相同)。
※子串第2字符起不能为“,”；但第1字符和字符方式可以。可变量传入。
```

## Related Examples

- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\恢复性卸载.WCS` - themes=flow-functions,variables-strings,disk-partition; subs=UMOUNTS2
