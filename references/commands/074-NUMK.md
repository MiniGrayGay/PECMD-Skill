# NUMK

- Raw heading: `'NUMK'`
- Category: `gui-controls`
- Source lines: `2232-2243` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `NUMK`

## Help Text

```text
命令: 'NUMK'
格式: NUMK <数值>
功能: 控制小数字键盘的开关状态
NUMK: 参数 ■数值0时为关，1为开
示例: NUMK 1
备注: 原有 SEND 命令可实现相同功能，但不十分准确，当 NUMK 为开时，再发送一次按键反而会关掉。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
