# STRL

- Raw heading: `'STRL'`
- Category: `variables-strings-data`
- Source lines: `3004-3018` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `STRL`

## Help Text

```text
命令: 'STRL'
格式: STRL [*] [-m|-8] <变量名><=><字符串>
STRL -bin <变量名>=ＰＥ变量名　 //返回对象的内存字节数
功能: 返回指定"字符串"的长度。 *则后面是变量名，此时没有则返回-1
-m/8返回多字节码/UTF8的字节数，汉字一般为2。否则为UNICODE数，汉字为1 。【-m一般不用】
STRL: 参数 ■变量名: 用于保存命令结果的变量名；
■字符串: 被检测的字符串，长度不限；
示例: STRL iLen=1234567890 或 STRL dLen=一二三四五
备注: ※该命令的返回结果是Unicode字符串的长度，示例1的返回值为10，示例2的返回值为5
```

## Related Examples

- `示例\EDIT修改并定位.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,SetPos
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
