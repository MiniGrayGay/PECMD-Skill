# CALL

- Raw heading: `'CALL'`
- Category: `flow-functions`
- Source lines: `387-447` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `CALL`

## Help Text

```text
命令: 'CALL'
格式: CALL $[? --cd --nrcd --c --[[i]v]ret:[~@]返回名 ]DLL路径|*句柄[,函数名][,[#]参数1][,...,参20
CALL $[? --cd --nrcd --c ]--ret:* DLL路径,[*]函数名[.vFun],[返名][,[#]参数][,..[,[#]参数20
CALL $--ret:返名 [--cd --nrcd ] ,-LoadLibrary,[^<]DLL[,参1,参2] //加载得句柄 ^自释放 <:COM
CALL $--ret:返名 [&&DllMemVar],-LoadLibrary,*[文件名]#资源号[|类别]//加载内存DLL句柄,自释放
CALL $--ret:返名 ,-GetProcAddress,*句柄,函数名                           //取得函数的地址
CALL $[--ret:返回名] ,-FreeLibrary,*句柄                                      //释放DLL句柄
CALL $--win [--qd@ --cd  --nrcd  --ret:返回名 ]DLL路径,函数名,命令行参数  //rundll32
CALL $--cpl CPL路径,                                    //控制面板文件
CALL [前导]<子过程名/窗口名> [命令行参数]
CALL * <子过程名>  [命令行参数]                         //  this调用
CALL <前导><窗口类名:窗口实名> [命令行参数]             //生成类的实例
CALL @-sub[:@-#LxTyWwHh]] [前导]<窗口名称> [命令行参数] //外置子窗口 @保持父子 -#有标题边框
CALL @--popmenu[:x.y[:对齐]] <窗口名> [参数表]          //弹出式菜单
CALL --mem 变量名 [*] [命令行参数]                      //运行内存动态函数代码  *this调用
功能: 调用DLL函数 或 调用子过程。
参数: ※前导"$"表示调用DLL函数,--c 为C调用规则。如果函数名称为*,那么只是DLL预加载(后面调用更快),多
次调用安全。指定DLL路径、函数名和参数。如果省略函数名，将调用"DllRegisterServer"。参数默认
CALL: 为UNICODE字符串。前导"@"则为窄字符串，"#"则表示整数。最多支持20(C调用为100)个函数参数。
--cd 执行前切换到目标目录，--nrcd/--rcd 为执行后(不)恢复目录。不明DLL多线程中另开PECMD执行
--qd都有前导，#整数,<INT64,*PE变量名,$字符串,=原始串,>VARIANT。--qd:前导表 --arg:~.表(~去
掉引号)--qd#/--qd*/--qd$/--qd@/--qd=/--qd~ 参数全为整数/PE变量名/字符串/窄字符串/原始串/UT
F8串。--m内存中运行。 --bool BOOL型的API。DLL路径可以是*[文件名]#资源号[|类别]（可CMPS）,
此时句柄为*数字。DLL（可CMPS） --co/--nco 注册DLL时初始化DLL(默认)或不。--1 后面全部为一个
参数地址调用：DLL路径写为#,函数名称直接写函数地址。 --sret返回符号数 --16返回16进制
查询地址：? 为查询地址。存入返回名。  WINAPI/[__]stdcall标记的不带--c  函数前*表示取地址，
可多次,&开始则群变量地址。.vFun:虚函数索引或[?]IDispatch函数名([propget]去掉前缀g/set/put_
)，自含this。  --vret: 返回VARIANT。 变量前可加 :VT类型:。 --get/put: 获取/设定属性
■前导"@"表示调用由_SUB命令定义的窗口，可以在_SUB命令定义的窗口内执行CALL @调用另一个窗口。
■前导"@*"表示并行调用由_SUB命令定义的窗口。和父窗口可同时操作。关闭前不能执行下一命令。
■前导"@-"表示背景调用由_SUB命令定义的窗口。继续执行下面的命令。但某些费时的操作还是会阻塞。
■前导"@~"表示后台调用由_SUB命令定义的窗口。费时的操作也不会阻塞。
■前导"@+"表示后台调用由_SUB命令定义的窗口。费时的操作也不会阻塞.弃儿窗口.程序退出不等其关闭
■前导"@^"类似@*，但父窗口不会挡住子窗口，可用于纯事件父窗口。
※省略前导"$"表示调用子过程，参数为子过程名称。
■函数参数格式：子过程和窗口中%0，%1，%2，...%n为子过程名/窗口名称、第一、第二...第n个参数，
%#为参数个数。%*为%1起全部。%~0，%~1，%~2，...%~n 就是去掉最外面的双引号，%@为%0起全部。
※CALL可以省掉，与此同时@也可以省掉。如 CALL @WIN1 a b c 可以  WIN1 a b c
※弹出式菜单：x.y为菜单坐标，省略为当前鼠标位置。 WM_MENUSELECT为菜单悬停消息,序号为
(%wParam%&0xFFFF)-%PE_MENU_IDBASE%。  选择:%&__MenuId% %&__MenuInx%
※"CALL @--"卸掉Win环境。"CALL @"初始化Win环境，任何地方都能执行WIN相关命令。
示例: ※调用DLL函数: CALL $SHELL32.DLL,DllInstall,#1,U
※调用子过程 : FIND MEM>127,CALL EXPLORER_SHELL!CALL CMD_SHELL
备注: ※DLL路径: 可以是 *句柄
※调用DLL函数: DLL中的函数默认按PASCAL调用规则，除非带--c(不明白什么意思的话，不理他)。
-DllRegisterServer：注册 -DllUnregisterServer：反注册
※调用子过程 : CALL命令只能调用同一配置文件内的子过程，CALL命令调用子过程的功能不能在命令行
中使用，其它参照_SUB和_END命令的说明。
※普通函数也可以当作窗口对象用 CALL @调用,可以生成多个对象(纤程)。关闭由内部"KILL \"，或在内
部用"ENVI  @函数名=名字甲"(默认为CALL命令行)，在外部可以用 "KILL \名字甲" 销毁对象。
※格式4中，this指代实际的窗口。
※格式2/4中某一参数如果含有空字符，需要双引号括起来。否则会被分断。
※创建窗口后%&&__LastWinID% 为刚创建窗口的唯一ID。 %&__WinID% 为本窗口ID。
※this调用:函数在调用者的栈上运行。主要是将&&初始化代码写成函数。
```

## Related Examples

- `示例\7z.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=7zip
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\CPU-P.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\CursorTest.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\DiskOnline磁盘联机.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=IsOnLine
- `示例\DROPFILE_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDrop2,OnDrop1
- `示例\EDIT-LABE-3D轮廓演示.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN3
- `示例\EDIT_ReadOnly.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win2
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\EDIT更新显示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\Edit滚动.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GIF动画演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\HasNetLink.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=HasNetLink
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\LABE透明文本.wcs` - themes=gui-controls,flow-functions,process-dll; subs=Win1
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\MemoryCopy测试.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\MENU_测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=MyMenu1
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\pecmd.exe.autoapp.wcs` - themes=flow-functions,process-dll,messages-events-hotkeys
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\PING.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING1.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=INITNET,PING,PING1,PING2
- `示例\PING2.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc; subs=PING,DecodePingReplay,TEST
- `示例\popmenu_测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMenu1
- `示例\RADI_CHEK_TRANS_6法.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinTest
- `示例\RICHEDIT-EN_CHANGE--新版不用了.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\RICHEDIT1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\richeditmenu.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,MyMenu,OnCOPY,OnPAS
- `示例\RSMB.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=Get_Split_Dmi_Info
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\SPIN_TEST.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\SWIN_dpi.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1,GetDpiPercent
- `示例\swinbar-color.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\SWIN穿透操作.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page1
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABL在TABS中查询.TXT` - themes=flow-functions,variables-strings,process-dll,tables-lists; subs=aCHECK
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- ... 123 more examples; see `../examples-by-command.md`.
