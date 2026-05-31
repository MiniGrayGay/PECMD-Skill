# EXIT

- Raw heading: `'EXIT'`
- Category: `flow-functions`
- Source lines: `1080-1096` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `EXIT`

## Help Text

```text
命令: 'EXIT'
格式: EXIT [脚本类型]
EXIT= [错误码或PE变量名或error] //设定错误码，默认0，PE变量名则取其地址，error返回错误码
功能: 退出当前的CALL命调用的子过程，或退出LOAD命令调用的配置文件过程，或退出LOOP调用的循环命令。
EXIT: 参数 ■脚本类型: 用 [数值或命令] 表示。 没有则自动判断(_SUB、FILE、FORX、LOOP、BLOCK)
◆命令: 不分大小写，可用 FILE、WIN、_SUB、FORX或BREAK、LOOP或BREAK、-或BLOCK、CONTINUE，分
别指当前文件、当前窗口、 当前函数、 当前FORX循环 、当前LOOP循环、跳到当前BLOCK尾部(}之
前)、跳到LOOP/FORX下一轮.  EXIT ToWin 则中止函数执行，立即返回窗口控制。   【建议使用】
◆数值: 可取"1～4"，分别指当前过程、当前文件、当前FORX循环 、当前LOOP循环    【建议不用】
示例: IFEX $%Val%=10,EXIT Loop 或 FIND $%Cancel%=YES,EXIT File!EXIT _Sub 或 EXIT 1
备注: ※示例1表示Val为10时退出当前循环；错误码是线程独立的。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CONTINUE_BREAK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\EDIT_ReadOnly.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win2
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\ShuZu数组.WCS` - themes=flow-functions,variables-strings
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\SwapDrv.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SwapDrv,GetDev
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\TESTMBR.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\TrapClose_Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\不同透明度窗口.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnPOS,WIN1,WIN2
- `示例\关于多线程5.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=SHOWFIRST,F_FIND_TXT,OnMsg1,F_FIND_JPG
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\列出所有网卡.WCS` - themes=flow-functions,variables-strings,device-network-ipc,files-registry-shortcuts
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\可以调用内部命令的内部脚本示例.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- `示例\可以调用内部命令的内部脚本示例2.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\备份恢复分区.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\子目录级数FORX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\定时关机脚本.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetLastInputMs,GetCurMs,GuanJi
- ... 45 more examples; see `../examples-by-command.md`.
