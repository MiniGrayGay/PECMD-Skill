# PATH

- Raw heading: `'PATH'`
- Category: `files-registry-shortcuts`
- Source lines: `2364-2379` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `PATH`

## Help Text

```text
命令: 'PATH'
格式: PATH [#|@]目录名
功能: 设置PECMD.EXE的当前工作目录或建立目录或删除目录。
PATH: 参数 ■目录名称。
示例: PATH %CurDrv%\外置程序
备注: ※前导"@"表示设置PECMD.EXE的当前目录，方便EXEC、DEVI等命令采用相对路径，以缩短命令行长度。
※前导"#"表示删除目录，注意该操作也可能删除同名的文件。
※省略前导符"@"和"#"时，PATH用于建立目录(能建立多级目录)。
※在配置文件内使用带前导"@"的PATH命令必须谨慎，以防引起错乱。
※当参数为空时将恢复 PECMD.EXE 默认的当前目录(%SystemRoot%\SYSTEM32)。
```

## Related Examples

- `示例\7z.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=7zip
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\TEST_FILE_PATH.wcs` - themes=variables-strings,process-dll,files-registry-shortcuts,messages-events-hotkeys
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
