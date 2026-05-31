# ITEM

- Raw heading: `'ITEM'`
- Category: `gui-controls`
- Source lines: `1648-1673` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `ITEM`

## Help Text

```text
命令: 'ITEM'
格式: ITEM [-na][-b[:父窗句柄]] [-right] [-left] [-def] [-font:字体大小:字体名及修饰] [*]
<按钮名称>,<按钮形状>, [按钮标题],[按钮事件],[按钮图标],[状态]
功能: 在_SUB定义的窗口内建立一个按钮。-pcenter:图片居中 -round:椭圆按钮 -nscope[f]:无框(f:焦点)
-def:可回车键 -na:无激活无焦点 -b:绑定父窗口  -color:颜色集合
参数: <按钮名称>前的 * 表示退出代码块或函数时自动回收。 -nfocus:无焦点
■按钮名称: 字符串，按钮的名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■按钮形状: 按钮位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■按钮标题: 位于按钮上的文字，用于描述按钮的功能或执行的命令。
■按钮事件: 点击该按钮时执行的命令，必须是 PECMD 支持的有效命令。
■按钮图标: 在按钮上显示的图标，格式为<图标文件名#ID>，图标大小 = 按钮高度 - 6。
■按钮状态: 数字，默认为0表示可用状态按钮，负号为灰色不可用状态按钮。16不可见。4为多行
示例: ITEM Button3,L32T108W300H54,资源管理器,EXEC explorer.exe,%SystemRoot%\explorer.exe
备注: ※ITEM命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※要设置按钮上的文本，可使用 "ENVI @按钮名称=按钮文本" 来设置，参照 ENVI 命令的说明。
※"ENVI @按钮名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @按钮名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @按钮名称.color=[颜色]"来设置文本颜色。
※可用"ENVI @控件名称.*del="来删除。
※可用"ENVI @窗口或控件名.ID=?[WID名][;控件ID名][;图像ID名]"
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\bingbing.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,Test1,Test2
- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\EDIT修改并定位.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,SetPos
- `示例\edit加解密.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\Edit滚动.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\Gui进度测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN1
- `示例\HKEY注销.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,RemoveHKEY,OnITEM1
- `示例\HKEY注销2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnITEM1
- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\IPAD清空.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1,OnITEM1,OnITEM2
- `示例\LABE透明文本.wcs` - themes=gui-controls,flow-functions,process-dll; subs=Win1
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\LIST的isel用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RICHEDIT1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SPIN_TEST.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\swinbar-color.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\SWIN穿透操作.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page1
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL多行_多列VAL-图片-关联-勾选图标.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnITEM1,OnT1
- `示例\TABS_标签切换2.txt` - themes=gui-controls,tables-lists
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\timer限次定时器_test.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\TrapClose_Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose
- `示例\TREE.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnQSel,OnTEST
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\WIN8任务栏.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnStart,start
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\不同透明度窗口.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnPOS,WIN1,WIN2
- `示例\不同透明度窗口2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,W_LABE,W_EDIT
- `示例\使窗口最小使化.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnDO
- `示例\使窗口最小使化2.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,OnDO
- `示例\信号量演示.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1
- `示例\分区演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\单击停止定时器.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\可DEL定时器.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDel,OnAdd,OnTimer1A
- `示例\可变大小.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\固定窗口.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WinMenu
- ... 59 more examples; see `../examples-by-command.md`.
