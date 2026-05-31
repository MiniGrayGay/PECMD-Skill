# KILL

- Raw heading: `'KILL'`
- Category: `process-dll-ipc`
- Source lines: `1674-1688` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `KILL`

## Help Text

```text
命令: 'KILL'
格式: KILL[**] [-force] [-exitcode=NUM] [-explorer]  <进程名[|用户名]|*pid|\[窗口标题]|@[窗口名]
|@@窗口ID|**tid|*&hpid|**&htid>
KILL -svr2
功能: 强制终止指定的进程。NUM指进程退出码. -svr2针对MESS-svr2  -force强制杀除进程 -1 1次
-explorer 表示explorer.exe 不自动重启    -gui 表示进程管理器  KILL**强制同步   -tree进程树
KILL: 参数 进程名称，即 EXE 文件名(或路径),支持*?。pid为进程PID。省略窗口标题/窗口名称为本窗口。
示例: KILL WinLogon   或  KILL \%ABC%   或 KILL -exitcode=0 *123 或  KILL @ABC
备注: 此命令将终止与"进程名称"前部分匹配的所有进程，所以如果省略参数，可能将全部进程关闭。
```

## Related Examples

- `示例\7z.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=7zip
- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\HKEY注销2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnITEM1
- `示例\KillApps.WCS` - themes=flow-functions,variables-strings,process-dll; subs=KillApps
- `示例\LABE透明文本.wcs` - themes=gui-controls,flow-functions,process-dll; subs=Win1
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\SHEL切换到Explorer.wcs` - themes=startup-shell,flow-functions,process-dll
- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL多行.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\TrapClose_Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\WIN8任务栏.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnStart,start
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\不同透明度窗口.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnPOS,WIN1,WIN2
- `示例\不同透明度窗口2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,W_LABE,W_EDIT
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\单击停止定时器.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\固定窗口.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WinMenu
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\多线程后台等待某键.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=FlashK,FlashK0,MoniKEY
- `示例\子窗口主窗口1改正.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,Page3,WIN3
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\抓屏.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\拖动敏感区.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\按钮提示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN3,DisplayGfile
- `示例\文字不透明窗口透明.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- `示例\最大窗口.WCS` - themes=flow-functions,variables-strings,process-dll,visual-media; subs=WIN1
- `示例\杀死祖母.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=S,page1,测试
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\眼睛护士.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DOLOOP,WIN_CAP,OnTimer1
- `示例\禁用标签1和2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,Page3,DOIT
- `示例\窗口可见切换.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=win01,win02
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\自制MESS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MYMESS
- `示例\解答集\最大窗口.WCS` - themes=flow-functions,variables-strings,process-dll,visual-media; subs=WIN1
- `示例\设置查询子界面4种方法.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page0,Page1,Page2,Page3
- `示例\软键盘\软键盘.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘.旧.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoIt,ReleaseFocus
- `示例\软键盘\软键盘V2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘v3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,UpdateCase,PinPong
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
