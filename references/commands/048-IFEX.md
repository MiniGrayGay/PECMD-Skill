# IFEX

- Raw heading: `'IFEX'`
- Category: `flow-functions`
- Source lines: `1508-1548` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `IFEX`

## Help Text

```text
命令: 'IFEX'
格式: IFEX[|][^#~+-;:][*ab] [! ]<条件>,[命令1][! 命令2]    //注意!后有个空格  //*ab排除AB移动盘
格式: IFEX{|}[^#~+-;:]{*ab} {! }{$}[{! }<条件1> 关系运算 {! }<条件2> ..],{命令1}{! 命令2}//组合
IFEX  查询条件=?,变量名     //查询
功能: 依据条件表达式是否成立，成立则执行命令群组1，不成立则执行命令群组2。
▲!注意：<条件>前的"!"表示条件取反。 ^#~+-为!的替代定界词, ;:为,替代。
参数: ※条件          对[可用内存]或[磁盘可用空间]或[文件目录]或[按键]的判断。
※可用内存      MEM<比较符>数值。单位M，进1法。MEMU 可用内存  MEMA 总内存
※可用内存      MEMB<比较符>数值。单位字节     MEMBU可用内存  MEMBA总内存
※磁盘可用空间  R:\<比较符>[*]数值，R:表示盘符。(MB) *则字节单位
※按键          KEY<比较符>数值。
※文件目录      文件目录名，可以使用通配符。\结尾则必须为目录。
※数值比较      $左部<比较符>右部。带符号浮点数。 #则为整数比较
※字串比较      |左部<比较符>右部。 或'左部'<比较符>'右部'   *左变量名<比较符>右变量名。
※比较符     比较操作符"<"、">"、"="、">="、"<="、"<>"，"&", "|","@"，分别表示：小于、大于、
等于、大于等于、小于等于、不等于、与、或、异或。&|@只用于组合条件，前后有空格。
※数值          比较的数值支持整数与浮点数，磁盘单位是MB，按键数值是按键代码。可带TGMKS
※命令          要执行的一条或多条命令，多条命令之间用"|"分开。命令群组之间用分隔符"!"分开。
※IFEX|         群组方式，表示检测后面参数中的“|”字符。默认不检测“|”，以免出错。
※查询条件      MEM[UA]=?  MEMB[UA]=? R:\=? KEY=?数值
''为字符串比较。【:e文件名】为检测文件名 【:p程序名】为检测进程
示例: IFEX KEY=17,TEAM TEXT 搜索系统字体…| FONT \WINDOWS!TEXT 安装外挂字体
IFEX 条件1,!! IFEX 条件2,! IFEX 条件3, 做某事1! 做某事2    //嵌套，可和FIND混合
IFEX [ 条件1 & ! 条件2 & "a   b.txt" ], 做某事1! 做某事2   //组合范例
IFEX [ $2 < 12 & C:\>10 & C:\ > 10 & ( C:\boot.ini ) & MEM > 100 ], MESS YES //组合范例
备注: ※本命令功能强大，也比较复杂，且可以嵌套(IFEX或FIND)使用，实现判断多个条件。关系运算符&|@
※本命令嵌套FIND或IFEX命令时，被嵌套的命令中使用"!"分隔符，小心不要引起混淆。逗号后紧接!!表
示没有ELSE部分，便于嵌套组合。[前的类型表示[]中默认全部为此类型，可以再单独指定其中的类型
※与本命令功能相似的命令是 FIND 命令。
※本命令用于变量判断时，所有变量均按double数据类型来处理。
※组合条件: []为标志,可嵌套()。[前的$|表示后全为$|比较,可省。关系运算符为|&@。此时基本条件表
达式后需要空格断开。
※IFEX X:,//只检测是否有X盘符-对应FDRV，不排除X为垃圾盘符。兼容虚拟盘。IFEX X:\,如果返回真，
则必有文件系统，否则无文件系统或无盘或为垃圾盘符。
※支持  \\?\Harddisk0Partition2\    \\?\HarddiskVolume5\  \\?\ImDisk0\
```

## Related Examples

- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\CursorTest.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DiskOnline磁盘联机.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=IsOnLine
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\HasNetLink.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=HasNetLink
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\ISO加载卸载.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\PECMD2012读取整个文件.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\RADI_CHEK_TRANS_6法.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinTest
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SORTNUM.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=SORTNUM
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\TEAM嵌套.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\TrapClose_Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\VHD_Query.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\windows版本.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- ... 78 more examples; see `../examples-by-command.md`.
