# FBWF

- Raw heading: `'FBWF'`
- Category: `startup-session`
- Source lines: `1097-1108` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FBWF`

## Help Text

```text
命令: 'FBWF'
格式: FBWF [P可用内存百分数] [L最小值] [H最大值] [F剩余值]
功能: 设置FBWF缓存
FBWF: 参数 ■最大值、最小值、剩余值均为MB。
示例: FBWF P20 L32 H64
备注: 三个参数都可单独使用，如使用 FBWF L64 时，将不理会可用内存的大小，强制设置 64M 的 FBWF。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\最精简PECMD.INI\PECMD.INI` - themes=startup-shell,messages-events-hotkeys
