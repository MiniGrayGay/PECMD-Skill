# NTPC

- Raw heading: `'NTPC'`
- Category: `process-dll-ipc`
- Source lines: `2222-2231` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `NTPC`

## Help Text

```text
命令: 'NTPC'
格式: NTPC [-q|-qo] [server][,name]
功能: 获取时间，同步时间
NTPC: 参数 ■-q为同步并查询，-qo为仅查询; 结果存到name中。无-q -qo仅同步。服务器server无则默认。
示例: NTPC -q   ,现在时间
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\空闲休眠.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\空闲关机.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
