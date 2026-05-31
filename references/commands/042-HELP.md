# HELP

- Raw heading: `'HELP'`
- Category: `appendix`
- Source lines: `1408-1421` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `HELP`

## Help Text

```text
命令: 'HELP'
格式: HELP [-hlpdoc=帮助页] [*[命令行高度]] [[~]目录书签] [文字前景颜色][#文字背景颜色]
功能: 显示帮助信息。有*时命令行高度<=-100000或空，没有命令行。高度>=100000没有帮助窗口
HELP: 参数 ■目录书签 要直接显示的目录项（前几个字符）；~前导强制为搜索文本而不是书签，后加.则该行正好
显示在顶行(否则做表格调整)。*表示换行符
■数值(支持16进制)。
示例: HELP 0x00EEFF#0xFF0000  或  HELP 键值  或  HELP  ~示例 EDIT.
备注: ※不用命令行参数，直接执行本程序，也会显示帮助信息。
```

## Related Examples

- `示例\RICHEDIT1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\默认颜色内置脚本.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts
