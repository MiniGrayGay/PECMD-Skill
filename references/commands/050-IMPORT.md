# IMPORT

- Raw heading: `'IMPORT'`
- Category: `other`
- Source lines: `1582-1594` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `IMPORT`

## Help Text

```text
命令: 'IMPORT'
格式: IMPORT 文件名
I: 功能 直接嵌入另一个源文件模块。 组成一个逻辑上的大文件。
M  ├──┼──────────────────────────────────────────────┨
P: 参数 ■文件名。
O  ├──┼──────────────────────────────────────────────┨
R: 示例 IMPORT  火车模块.wcs
T  ├──┼──────────────────────────────────────────────┨
备注: ※可以嵌套，内部有防循环功能。
※在文件开头放入。运行前机械地嵌入代码。只能是一行的唯一命令，不受FIND/IFEX/_SUB影响。
```

## Related Examples

- `示例\TEST2import.wcs` - themes=misc
- `示例\TEST_消息参数.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=窗口1
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\单击停止定时器.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
