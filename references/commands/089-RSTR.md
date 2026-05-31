# RSTR

- Raw heading: `'RSTR'`
- Category: `variables-strings-data`
- Source lines: `2664-2678` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `RSTR`

## Help Text

```text
命令: 'RSTR'
格式: RSTR [*] <变量名><=><数目>,<字符串>
功能: 从指定"字符串"的右边截取指定数目的字符，并将结果返回给指定名称的变量。 *则后面是变量名
参数: ■变量名: 用于保存命令结果的变量名；
■字符串: 源字符串，长度不限；
■数  目: 指定截取字符的数目。
示例: RSTR aStr=2,1234567890 或 RSTR aStr=5,1234567890
备注: ※当"数值"小于1时或超出源字符串的长度时，返回结果为整个源字符串(相当于字符串复制)；
※该命令按 Unicode 字符串处理，示例1的返回值为"90"，示例2的返回值为"67890"。
```

## Related Examples

- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\磁盘符列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
