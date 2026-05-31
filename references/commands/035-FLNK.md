# FLNK

- Raw heading: `'FLNK'`
- Category: `files-registry-shortcuts`
- Source lines: `1249-1265` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FLNK`

## Help Text

```text
命令: 'FLNK'
格式: FLNK [-j] <目标路径名称>,<源文件路径名>[,链接类型标志]
功能: 建立NTFS文件系统的硬链接或符号链接
参数: ■目标路径名称: 要建立硬链接或符号链接的文件目标名；
■源文件路径名: 原本已存在的文件路径名称；
■链接类型标志: 数值，省略时为默认值0，表示建立硬链接，1表示建立符号链接。
示例: FLNK %WinDir%\System32\abcd.DLL,%CurDir%\abcd.DLL 或 FLNK %WinDir%\MyTool,%CurDir%\MyTool,1
备注: ※XP、2003系统不支持符号链接，不支持目录链接，也不支持跨卷建立硬链接；
※本命令支持环境变量解释(见示例)，也支持使用通配符；
※本命令是调用Kernel32.DLL的CreateHardLinkW或CreateSymbolicLinkW工作，是否成功与系统有关。
※-j 或 类型2 为目录链接。<源文件路径名>为空则删除。
```

## Related Examples

- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
