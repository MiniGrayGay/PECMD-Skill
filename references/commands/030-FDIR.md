# FDIR

- Raw heading: `'FDIR'`
- Category: `files-registry-shortcuts`
- Source lines: `1109-1125` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FDIR`

## Help Text

```text
命令: 'FDIR'
格式: FDIR [--short[+]|--long[+]] [--full|--fullfile] [--volume[part]] [--part] 变量名=文件名
功能: 返回指定"文件名"所在的目录名(最后无"\")
参数: ■变量名 用于保存目录名的变量名称；--full绝对目录，\结尾则为本身。--fullfile 文件全路径
■文件名 合法的文件名称。 -short/-long输出短/长文件名(+如有)   --volume输出volume格式
--part输出\\?\\Harddisk#Partition#  --volumepart先--volume再--part --1 如果含空格加引号
示例: FDIR fPath=C:\Windows\System32\calc.exe 或 FDIR aPath=%CurDir%\Path1\Path2\FileName
备注: ※当文件名是相对路径时，返值结果是 PECMD.EXE 的工作目录或配置文件的工作目录；
※示例1结果是"C:\Windows\System32"，示例2结果是"%CurDir%\Path1\Path2"。
※支持  \\?\GLOBALROOT\Device\Harddisk0\Partition1\A.TXT(其它同)
\\?\Harddisk0Partition1\A.TXT    \\?\HarddiskVolume1\A.TXT  \\?\ImDisk0\A.TXT
```

## Related Examples

- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\监视多个变化.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnTMPDir,OnFileimg
