# FEXT

- Raw heading: `'FEXT'`
- Category: `files-registry-shortcuts`
- Source lines: `1151-1165` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FEXT`

## Help Text

```text
命令: 'FEXT'
格式: FEXT <变量名><=><文件名>
功能: 返回指定"文件名"的扩展名(不带".")
参数: ■变量名: 用于保存扩展名的变量名称；
■文件名: 合法的文件名称。
示例: FEXT fExt=C:\Windows\System32\calc.exe 或 FEXT aExt=X:\Path1\Path2\FileName
备注: ※示例1结果是"exe"，示例2返回结果是空值；
※FDIR、FDRV、FEXT 的返回值都可以用 FIND 命令检测或比较。
※支持  \\?\Harddisk0Partition2\A.TXT    \\?\HarddiskVolume5\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
