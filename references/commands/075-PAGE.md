# PAGE

- Raw heading: `'PAGE'`
- Category: `gui-controls`
- Source lines: `2244-2261` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `PAGE`

## Help Text

```text
命令: 'PAGE'
格式: PAGE [*force] <页面文件路径> <初始大小> [最大值]
功能: 设置页面文件(虚拟内存)。
参数: ■指定页面文件的路径，只能用 DOS 8.3 格式的路径，如"C:\PageFile.sys"。
初始大小和最大值的单位是 MB；当省略最大值时，自动设置 最大值=初始大小。
PAGE├──┼──────────────────────────────────────────────┨
示例: PAGE C:\PAGEFILE.SYS 128 256
备注: ※如果设置了页面文件，则该分区将无法执行格式化等操作。
※当可用内存>初始大小时，本命令将不设置页文件，即可以定义初始大小来作为设置页文件的条件。
※该命令有智能化功能，即从你定义的页面文件名(含盘符)所在的分区起开始搜索符合条件(硬盘和容量)
分区来设置页文件，避开速度慢的U盘和移动硬盘。以U盘或移动硬盘启动时，可能配置文件定义的页文
件就在U盘或移动硬盘。经一轮搜索若没有找到符合条件的硬盘分区设置页文件才利用U盘或移动硬盘来
设置页文件。 *force:强制。
```

## Related Examples

- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\StartKBD破解.wcs.wcs` - themes=process-dll,files-registry-shortcuts
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
