# FIND

- Raw heading: `'FIND'`
- Category: `flow-functions`
- Source lines: `1192-1248` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FIND`

## Help Text

```text
命令: 'FIND'
格式: FIND[|^#~+-;:][*c] [! ]<条件>,[命令1][! 命令2]  //注意!后有个空格  ^#~+-为!的替代。;:替代,
格式: FIND{|^#~+-;:}{*c} {! }{$}[{! }<条件1> 关系运算 {! }<条件2>  ..],{命令1}{! 命令2} //组合条件
FIND  查询条件=?,变量名       //查询
FIND [--user] --pid*@.[#父进程ID|进程ID]  变量,程序[|用户名] //查询 *只前部匹配 .匹配扩展名
FIND [--sub][--forpid:PID|--fortid:TID] --wid*@[父窗口ID] 变量名,窗口标题//查询*为只前部匹配
FIND [--sub][--forpid:PID|--fortid:TID] --wid#父窗口ID   变量名,控件ID //查询控件的窗口ID
FIND --menu    变量名,窗口ID                              //查询窗口的MENU标识
FIND --menu#0  变量名,MENU标识                            //查询MENU的子MENU标识
FIND --menu#序号  变量名,MENU标识                         //查询指定序号子MENU信息 序号>=1
功能: 依据条件表达式，成立则执行命令群组1，不成立则执行命令群组2。--sub递归。^#~+-为定界词
▲!注意：<条件>前的"!"表示条件取反。[前的$表示后全为$比较，可省；关系运算符为&|@(异或)
参数: ■条件        对[内存总数]或[磁盘总空间]或[内存进程]或[按键]的判断。
※内存总数    MEM<比较符>数值。单位M，进1法。
※内存总数    MEMB<比较符>数值。单位字节
※磁盘总空间  R:\<比较符>[*]数值，R:表示盘符。(MB) *则字节单位
※按键        KEY<比较符>[#]数值。
※内存进程[|用户名]    内存进程名(含*?)。
※字符串比较  *左部PE变量名<比较符>右部PE变量名。
※字符串比较  $左部<比较符>右部，不区分大小写的。左部、右部支持变量，含有比较符时需要变量。
为方便直接和比较符本身比较，$后的第一字符不当作比较符，当做比较内容的左部。
※数值比较    |左部<比较符>右部；带符号浮点数。 #则为整数比较
※比较符      比较操作符"="、"<>"、"<"、">"、">="、 "<=",分别表示：等于、不等于、小于、大于
、大于等于、小于等于。有后缀*c才区分大小写。
※数值        比较的数值，磁盘单位是MB，按键数值是按键代码。可带TGMKS
※命令群组    要执行的一条或多条命令，多条命令之间用"|"分开。命令群组之间用分隔符"!"分开。
※FIND|       群组方式，表示检测后面参数中的"|"字符。默认为不检测“|”，以免出错。
※查询条件    MEM=?  MEMB=? R:\=? KEY=?数值
※--wid @为全部: 一行一个。序号 窗口ID 控件ID 父窗口ID 线程ID 进程ID 类型 标题。以TAB间隔。
※--menu#序号:  序号  MENU标识  控件ID 文本。以TAB间隔。序号为空时返回全部，多行。
※--pid @为列表: 一行一个。进程ID 父进程ID 内存K CPU使用时间(100ns) 总时间 [用户 ]文件名  命
令行。0进程的“CPU使用时间”为系统“空闲时间”。以TAB间隔。
※FIND --pid  变量名   //返回： 空闲时间 总时间 CPU个数 1秒的时钟数 一时钟的100ns数。
--[in]visible :窗口[不]可见。 --class:窗口类名
*var 条件中可直接用PE变量名(如字符串的名)。
示例: FIND MEM<128,SHEL %SystemRoot%\SYSTEM32\XPLORER2.EXE!SHELL %SystemRoot%\EXPLORER.EXE
FIND $%m%=1,!!  find $%n%=1, mess aaa!mess bbb   //嵌套范例
FIND 条件1,!! FIND 条件2,! FIND 条件3, 做某事1! 做某事2   //嵌套句式，可和IFEX混合
FIND [ C:\ > 100 & $"A " <> "A" & explorer.exe ], 做某事1! 做某事2       //组合范例
FIND --pid*.123 V,  或 FIND --pid*@.123 V, //检测PID 123
备注: ※本命令功能强大，也比较复杂，且可以嵌套(FIND或IFEX)使用，判断多个条件。
※本命令嵌套FIND或IFEX命令时，被嵌套的命令中使用"!"分隔符，小心不要引起混淆。
逗号“,”后紧接!!，表示没有ELSE部分；方便嵌套组合。
※与本命令功能相似的命令是 IFEX 命令。
※按键数值,A～Z或0～9 或编码0xNN 或2位以上数字编码。#可无。只为兼容。有#一定是编码方式。
按键可以用VK_序列。按键结果保存在环境变量 %PressKey% 中。
按键只有=有意义，检测指定按键(对其它键不检测，参WAIT)。
和单独的=比较，=可以接在$之后。复杂的需要变量模式。
※--forpid:PID --fortid:分别限定所属的PID或线程ID。
※组合条件:[]为标志;可嵌套,建议()。[前的$则全为$比较。关系运算|&@。此时需要空格间隔。
※支持  \\?\Harddisk0Partition2\   \\?\HarddiskVolume5\  \\?\ImDisk0\
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\EDIT修改并定位.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,SetPos
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FINDCDROM
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\getmbr.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\LIST_UDISK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys,tables-lists
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\ShuZu数组.WCS` - themes=flow-functions,variables-strings
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SwapDrv.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SwapDrv,GetDev
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\TESTMBR.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\VHD_ISO私有加载.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FA,FB,FC
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WIN8任务栏.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnStart,start
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\不同透明度窗口.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnPOS,WIN1,WIN2
- `示例\关于多线程5.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=SHOWFIRST,F_FIND_TXT,OnMsg1,F_FIND_JPG
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\列出所有网卡.WCS` - themes=flow-functions,variables-strings,device-network-ipc,files-registry-shortcuts
- `示例\列出所有进程.wcs` - themes=flow-functions,messages-events-hotkeys,process-dll
- `示例\可以调用内部命令的内部脚本示例.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- `示例\可以调用内部命令的内部脚本示例2.wcs` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys
- ... 50 more examples; see `../examples-by-command.md`.
