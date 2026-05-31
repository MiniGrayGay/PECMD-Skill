# RECY

- Raw heading: `'RECY'`
- Category: `files-registry-shortcuts`
- Source lines: `2592-2605` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `RECY`

## Help Text

```text
命令: 'RECY'
格式: RECY <分区标识>,<最大容量>
功能: 设置 Windows 系统回收站，支持 XP/2003/VISTA/Windows7 及其 WinPE 系统。
参数: ■分区标识: 用分区盘符或"*:\"来表示，分区盘符表示指定分区，"*:\"表示所有分区，"\"可以省略。
■最大容量: 数值，表示回收站的最大空间，NT5.x系统表示百分数，NT6.x系统表示以MB为单位的容量；
当数值为0时表示禁用指定分区的回收站功能，被删除的文件将不会移到回收站中。
示例: NT5.x系统: RECY D:,10或RECY E:,0或RECY *:,0  NT6.x系统: RECY C:,2048或RECY D:\,0或RECY *:\,0
备注: ※在NT5.x系统中最大容量超30时，PECMD会使用默认值10；WinPE 中该命令建议放在 INIT 命令后使用。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
