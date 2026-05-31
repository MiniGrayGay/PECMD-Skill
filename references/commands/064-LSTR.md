# LSTR

- Raw heading: `'LSTR'`
- Category: `variables-strings-data`
- Source lines: `1937-1951` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LSTR`

## Help Text

```text
命令: 'LSTR'
格式: LSTR [*] <变量名><=><数目>,<字符串>
功能: 从指定"字符串"的左边截取指定数目的字符，并将结果返回给指定名称的变量。*则后面是变量名
参数: ■变量名: 用于保存命令结果的变量名；
■字符串: 源字符串，长度不限；
■数  目: 指定截取字符的数目。
示例: LSTR aStr=2,1234567890 或 LSTR aStr=5,1234567890
备注: ※当"数值"小于1时或超出源字符串的长度时，返回结果为整个源字符串(相当于字符串复制)；
※该命令按 Unicode 字符串处理，示例1的返回值为"12"，示例2的返回值为"12345"。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
- `示例\默认颜色内置脚本.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts
