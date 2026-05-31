# MESS

- Raw heading: `'MESS'`
- Category: `gui-controls`
- Source lines: `2041-2071` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `MESS`

## Help Text

```text
命令: 'MESS'
格式: MESS[-*=.-svr-svr2-max-min-size-close-top-icon[-x:x][-y:y][*]数字][-sub:LxTy:对象名]
[文字内容][@消息窗文字标题][#消息窗类型[*自动关闭的时间(毫秒)][$默认的选择]]
功能: 显示一个[是/否]选择消息窗或显示一个带[确定]按钮的消息窗口。
参数: ■消息窗文字内容: 支持多行文字，文字行间用“\n”断开或原始的多行文本，允许任何字符；保留MESS
后的空字符。MESS后的“.”或-raw表示不转换“\n”。特殊字符可用变量传入。-svr或-svr2登录前可
显示窗口。-max带最大化，-min带最小化，-size可调大小-close没有关闭小按钮。-top最顶端  -x/y:
位置。insvr:服务中显示到用户桌面。-txt静态文本 -cb拷贝到剪切板 -var文本是变量名 -id:Wnd名
-p:父窗口句柄
■消息窗文字标题: 除@之外任何单行文本，保留空字符。特殊字符可用变量传入(%老鼠%)。
■消息窗类型: 目前支持"YN"、"OK"、“YNC"、"OKC"、"RETRY"、"ABORT"6种类信息。默认OK
■自动关闭的时间设置为0或不设置时，消息窗口不会自动关闭。默认的选择用Y或N表示，如$Y、$N、$C
、$1($O)、$O、$2($C)、$3($A)、$A、$4($R)、$R、$5($I)、$I、$6($Y)、$7($N)。负数不显示计数
■MESS-bin或"MESS*"表示并行调用。父窗口可以同时操作。关闭前不能执行下一命令。
■MESS-bg或MESS-表示后台调用。继续执行下面的命令。但某些费时的操作还是会阻塞。
■MESS-tbin或"MESS~"表示后台调用。继续执行下面的命令。某些费时的操作也不会阻塞。可用于调试
■"MESS="表示阻塞调用，整个消息循环都被阻塞。(可用于特殊调试)
■"MESS"表示阻塞调用，但不阻塞整个消息循环。
■+icon后的数字:0－7。无数字无图标，0惊叹/1警告，2信息/3星号，4问题，5停止/6错误/7招手停。
>=32或前带*为自定义，对应IconGroup号,可自加icon,102为绿对钩。也可+icon**DLLEXE文件#编号。
示例: MESS 发现物理内存不足，\n是否设置虚拟内存？@设置虚拟内存 #YN *10000 $N
备注: ※用户对消息窗的选择结果保存在变量 %YESNO% %&YESNO%中，当选择[是]时，变量的值为YES，
选择[否]时这一变量值为NO，当窗口超时关闭返回默认选择，可用FIND命令判断这一环境变量的值。
其它返回值：OK、CANCEL、RETRY、IGNORE、ABORT。
※"YN"类型消息窗省略默认的选择参数时自动关闭的返回值为NO。为便于调试，所有参数都可省略
```

## Related Examples

- `示例\ANSI-HEX.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\CONTINUE_BREAK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\DEVI列出ID.wcs` - themes=variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\DiskOnline磁盘联机.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=IsOnLine
- `示例\DROPFILE_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDrop2,OnDrop1
- `示例\envi-env.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FINDCDROM
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\getmbr.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\GetPhyPt.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetPhyPt
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\HasNetLink.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=HasNetLink
- `示例\HKEY注销.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,RemoveHKEY,OnITEM1
- `示例\HKEY注销2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnITEM1
- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\import1.wcs` - themes=flow-functions,messages-events-hotkeys; subs=IMPORT_FUN
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\LIST_UDISK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys,tables-lists
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\LIST的isel用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\LOAD函数.wcs` - themes=startup-shell,flow-functions,process-dll,messages-events-hotkeys; subs=FUN2
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\MemoryCopy测试.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\pecmd.exe.autoapp.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\PECMD.HELLO2.WCS` - themes=messages-events-hotkeys
- `示例\PECMD2012读取整个文件.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\PECMD4不能运行的代码.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\Pecmd数组.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组2.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组3.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PE对象制作和提取.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\pipe示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\pipe示例2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RICHEDIT1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SORTNUM.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=SORTNUM
- `示例\struct结构体.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- ... 120 more examples; see `../examples-by-command.md`.
