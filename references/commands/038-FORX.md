# FORX

- Raw heading: `'FORX'`
- Category: `flow-functions`
- Source lines: `1303-1334` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FORX`

## Help Text

```text
命令: 'FORX'
格式: FORX[;:] [*ab] [*cur] [/S[:子目录级数]] [/O:N] [/O:-N] [/size[*]:最小:最大:对齐] [@|$][[!]\]
文件,变量,[次数],命令及参数
FORX[;:] *[v|L] 变量表[名],<变量>,<命令> [参数表]   //*v后为变量表名  //*L后 开始 步长 结束
FORX[;:] *NL[:分隔符] 多行ＰＥ变量名,<变量>,<命令> [参数表]
功能: 对匹配的文件目录进行对应的命令操作，本命令的功能类似CMD.EXE的for命令。
参数: *ab 排除AB移动盘；/S 搜寻子目录；/O:N 按名字排序；/O:-N 反序。*cur：当前盘符优先
*qu[~]支持"定界  *off 返回变化部分 *bf 广度优先   ;:替代,  /size*:实际大小
■文件: 指定文件目录名，可带有通配符。
■变量: 指定变量名，指代找到文件，该变量不要重名。参数表中可以多处引用。
■次数: 对匹配的文件目录执行相应次数的命令操作，<=0表示对所有存在的文件执行命令操作。
■命令: PECMD合法有效的命令，命令后的参数格式和个数由该命令而定。
■多行PE变量名: 存储多行信息的变量名，注意只是名字则没有%.每次返回一行。只能是ＰＥ变量名。
FORX: 示例 ◆FORX %CurDir%\Path1\*.DLL,AnyDLL,0,CALL $%AnyDLL%
◆FORX \auto*.INF,AutoRunVirus,0,FILE %AutoRunVirus%
◆FORX !\Tools\Tools.INI,MyIni,1,LOAD %MyIni%
◆FORX /S /O:-N C:\windows\*.INI,f,0,MESS %f% @#OK
备注: ※该命令可以搜索到带有属性的文件目录，如隐藏属性的文件目录。
※前导"\"表示搜索所有分区。"!"表示对所有分区进行逆序搜索。
※前导"@"表示仅搜索目录，"$"搜索目录和文件，省略该前导表示仅搜索文件。
※前导"*"表示变量表模式，以空字符分隔。
※示例1，表示注册 %CurDir%\Path1\ 目录中的所有 DLL。
※示例2，表示删除所有分区根目录的 auto*.INF 文件。
※示例3，表示逆序搜索所有分区Tools目录下Tools.INI，并把搜索的第1个Tools.INI用LOAD命令加载。
※命令及参数为空时，变量返回找到的文件目录个数或命令执行的次数；为*返回文件列表。
※支持  \\?\Harddisk0Partition2\*.*    \\?\HarddiskVolume5\*.*  \\?\ImDisk0\*.*
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\EDIT_ReadOnly.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win2
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FINDCDROM
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\LIST_UDISK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys,tables-lists
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\关于多线程5.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=SHOWFIRST,F_FIND_TXT,OnMsg1,F_FIND_JPG
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\子目录级数FORX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\控件上AltMove1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,ForAltMove,RegAltMove
- `示例\控件上AltMove2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,WinIn,ForAltMove,RegAltMove1
- `示例\没有键盘焦点.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnT1
- `示例\物理磁盘列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\物理磁盘列表详细.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList
- `示例\物理磁盘列表详细_可过滤.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList,GetAllDisk
- `示例\磁盘分区信息.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\表格选择单元格并记录.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,PUSHPOS,POPPOS,OneAdd
- `示例\解答集\ListDrvVol.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=ListDrvVol
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\调试终端.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
