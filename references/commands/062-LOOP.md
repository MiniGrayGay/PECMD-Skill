# LOOP

- Raw heading: `'LOOP'`
- Category: `flow-functions`
- Source lines: `1894-1914` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LOOP`

## Help Text

```text
命令: 'LOOP'
格式: LOOP[;:] <循环条件>,[!]<循环命令>                         //;:替代,
格式: LOOP[;:] {! }{$#}[{! }<条件1> 关系运算符 {! }<条件2>  ...],{!}<循环命令>       //组合条件
功能: 测试循环条件，执行循环命令。
参数: ■循环条件: 格式为[$#]变量1[<比较符>变量2]。前导符'$'为字符串比较(不分大小写);或'左部'<比较
符>'右部'或*变量<比较符>变量；前导符'#'为整数INT64比较；前导省略或前导|为进行Double比较。
※比较符   比较操作符"<"、">"、"="、"!"、">="、 "<="、"!="、"<>"分别表示：小于、大于、等于、
不等于、大于等于、小于等于、不等于、不等于。
■循环命令: 前导符'!'表示条件先取反。循环执行该命令，直至循环条件成立
※组合条件: []为标志,可嵌套()。[前的$#表示后面默认为此。关系运算|&@。需要空格间隔
示例: LOOP #%Number%<100,CALL DoLoop  或 LOOP $%Characters1%=%Characters2%,!CALL DoLoop
LOOP [ 条件1 & ! 条件2 & 条件3 ], 做某事   //组合范例
LOOP [ #2 < 12 & $7 < 8 & 4 < 10 ],  MESS LOOP1   //组合范例
备注: ※循环命令内必须存在修改变量的命令，否则循环不会结束(形成死循环)；循环体建议放在_SUB 与 _END
定义的语句中；
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\CheckCmd.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=CheckCmd
- `示例\CONTINUE_BREAK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\Pecmd数组.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组2.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组3.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\RUNASUSER.WCS` - themes=flow-functions,variables-strings,process-dll; subs=RUNASUSER
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\ShuZu数组.WCS` - themes=flow-functions,variables-strings
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SORTNUM.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=SORTNUM
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TrimX.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TrimX
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\admin.ini` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=NT6_DispInputIcon,NT6_ENDPROG,LOGOBEGIN,LOGOEND
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出所有网卡.WCS` - themes=flow-functions,variables-strings,device-network-ipc,files-registry-shortcuts
- `示例\命令数组.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=INIT_ARRAY_CMD_RET
- `示例\多线程后台等待某键.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=FlashK,FlashK0,MoniKEY
- `示例\定时关机脚本.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetLastInputMs,GetCurMs,GuanJi
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\恢复性卸载.WCS` - themes=flow-functions,variables-strings,disk-partition; subs=UMOUNTS2
- `示例\按键检测.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,GetKey
- `示例\时间转换.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=UTC2System,UTC2Local
- `示例\桌面守护者.wcs` - themes=flow-functions,variables-strings,process-dll
- `示例\测计时精度.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=Tutc,Tuptime,Tuptimens
- `示例\测试内存不足.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\测试窗口抖动.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTEST
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\特别执行PENetwork.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=MYRUN
- `示例\生日快乐歌.wcs` - themes=flow-functions,variables-strings,process-dll; subs=PlayMusic
- `示例\禁用金山独霸服务.系统根目录下.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FIX
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\线程测试.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnTest
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
- `示例\自动脚本支持函数.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WAIT_FIND_WIND,HelloWindow,SetAcative,SetWindowText
- `示例\超长List.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\软键盘\软键盘.旧.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoIt,ReleaseFocus
- `示例\运行一次实例.WCS` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys; subs=CHECK,CHECKEx,WIN1
- `示例\进程同步.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts
