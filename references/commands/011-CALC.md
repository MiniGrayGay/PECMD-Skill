# CALC

- Raw heading: `'CALC'`
- Category: `variables-strings-data`
- Source lines: `345-386` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `CALC`

## Help Text

```text
命令: 'CALC'
格式: CALC[-u-txt-cb-[Lfr:Lto[:Rfr:step]]] [-gui -base=[u]2|8|10|16|N -err=出错值]
[[[#]变量]=]表达式1[#[#][小数位数][E|F|G]]
CALC 格式  [[[#]变量]=][[#|$]子名1=]表达式1及后缀;或换行[[#|$]子名2=]表达式2及后缀;...
功能: 将表达式的运算结果保存在"变量"中。E为科学计数法，F为小数形式，G为自动取较简洁方式。
参数: ■-base=表示输出进制。结果：2进制为0bNNNN ；8进制为0oNNNN ；16进制为0xNNNN ；这些数据可以直
接参与CALC运算。其它非标准进制无前缀，不参与运算。也适用浮点数。-gui:图形界面 u:无符号输出
■前导"#"表示所有变量按 int64 型数据来处理，省略或$该前导表示所有变量按double型数据来处理；
■表达式中可以是具体数值，也可以是已存在的变量； 支持科学计数法e输入。 默认g格式
■支持运算符号: 或"||"；与"&&"；异或"@@"；位或"|"；位与"&"；位异或"@"；=,<>；>,>=,<,<=；"+"
,"-"；乘"*",除"/",余"%"；幂"^",和括号()[]{}，级别依次优先。项数不限。数据(包括浮点数)支持
TGMKS后缀。K=1024 S=512 。减号后需一个空格。
支持的数学常数: e (表示自然常数)、pi (表示圆周率π)，共2个数学常量。
■后缀"#" : 表示运算结果按double型数据来处理时，保留的小数位数，默认尽可能多，最多16位；
默认清除后面无意义的0；#后再加一个#则保留0； 四舍五入。
支持的数学函数:           abs(a)    绝对值函数、arccos(a) 反余弦函数、arcctg(a) 反余切函数
arcsin(a) 反正弦函数、arctan(a) 反正切函数、ceil(a)     向上整数、cos(a)      余弦函数
ctg(a)      余切函数、deg(a)    弧度转角度、div(a,b)    整除函数、exp(a)     e的幂函数
frac(a)   取小数函数、floor(a)    向下整数、hypot(a,b)  弦长函数、int(a)      取整函数
lg(a)       常用对数、ln(a)       自然对数、log(a,b)    对数函数、max(a,b)  最大值函数
min(a,b)  最小值函数、mod(a,b)    余数函数、pow(a,b)      幂函数、pow10(a)  10的幂函数
rad(a)    角度转弧度、rand(a)     随机函数、round(a)  4舍5入取整、shl(a,b)  位左移函数
shr(a,b)  位右移函数、sin(a)      正弦函数、sqrt(a)     开方函数、tan(a)      正切函数
xor(a,b)  位异或函数、not(a) [可~a] 按位反、lnot(a) [可!a] 逻辑反
示例: ◆ CALC #Sum = 128 + 32*22 或 CALC Sum = %Datum1% + %Datum2% * 32
◆ CALC #Result = 128 * ( 64 +66 )或 CALC Result = %Datum1% * ( %Datum2% + 12 )
◆ CALC 1+3 或 CALC V=  &v1=1+3;%&v1%*100 或 CALC =  &v1=1+3;%&v1%*100
备注: ※"变量"可以用 ENVI 命令来直接设置(赋值)，也可以是 CALC 命令运算赋值的结果；
※要比较数值大小还可用IFEX命令来判断。
※16位10进位以内的数据，浮点/整数处理没有任何区别。±9007199254740991
※为了使用%方便，%n%*等参数禁止，需要的用ENVI转换成变量引用或命令前加^。TEAM中用|要加|。
※获取随机数：%RANDOM%直接引用，为每次都不同的 63 位正整数。 也可以 RAND 变量名 或 ROUND()。
0----9:    CALC #R0_9=%RANDOM% % 10 或 RSTR R0_9=1,%RANDOM% 或 ROUND(10)
※没有变量名则显示结果。可以分号或换行间隔多个表达式。
※CALC及PECMD涉及的整数极限范围为：－0x8000000000000000～0x7FFFFFFFFFFFFFFF，浮点数无此限制
※-[f1:t1[:f2]] 为向量操作 %%d为游标,参数为左侧起止，右侧开始
```

## Related Examples

- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BigTabl2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\bingbing.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,Test1,Test2
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\CAB内可执行文件直接执行.wcs` - themes=variables-strings,process-dll
- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\CONTINUE_BREAK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\CursorTest.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DiskOnline磁盘联机.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=IsOnLine
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\EDIT更新显示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GIF动画演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\MemoryCopy测试.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\Pecmd数组.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组2.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组3.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\readini.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=READINI
- `示例\RICHEDIT-EN_CHANGE--新版不用了.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\ShuZu数组.WCS` - themes=flow-functions,variables-strings
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SORTNUM.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=SORTNUM
- `示例\SPIN_TEST.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\timer限次定时器_test.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- ... 90 more examples; see `../examples-by-command.md`.
