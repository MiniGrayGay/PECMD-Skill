# TIME

- Raw heading: `'TIME'`
- Category: `variables-strings-data`
- Source lines: `3219-3236` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TIME`

## Help Text

```text
命令: 'TIME'
格式: TIME [-t:[+]次数] [*] <定时器名称>,<定时器周期>,[定时器事件]
功能: 在_SUB定义的窗口内建立一个定时器控件。
参数: <定时器名称>前的 * 表示退出代码块或函数时自动回收。
■定时器名称: 字符串，定时器的名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■定时器周期: 数字，单位为毫秒，数值大于0表示定时器即刻工作，数值为0时表示定时器暂停工作。
■定时器事件: 触发定时器时执行的命令，必须是 PECMD 支持的有效命令。
示例: TIME Timer1,10000,FILE %TEMP%\*.*
备注: ※TIME命令可以用在_SUB命令和_END命令之外。以执行某些命令。
※环境变量 %定时器名称% 为定时器的工作状态，0为暂停，非0为已启动。
※暂停定时器可用 "ENVI @定时器名=0"，再启动定时器可用"ENVI @定时器名=定时器周期[<;|,>次数]"
※删除定时器可用 "ENVI @控件名称.*del=" (或"ENVI @定时器名=-del")。然后可重新定义
```

## Related Examples

- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\CursorTest.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\timer限次定时器_test.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\TREE.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnQSel,OnTEST
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\不同透明度窗口2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,W_LABE,W_EDIT
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\单击停止定时器.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\可DEL定时器.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDel,OnAdd,OnTimer1A
- `示例\可变定时器.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=WIN1,OnTimer1A,OnTimer1B
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\外置子窗口演示.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- `示例\多级菜单+窗口菜单.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,MyMenu1,MyMenuSub1
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\多线程后台等待某键.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=FlashK,FlashK0,MoniKEY
- `示例\多行定时器.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\拖动敏感区.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\按键检测.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,GetKey
- `示例\控件上AltMove1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,ForAltMove,RegAltMove
- `示例\控件上AltMove2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,WinIn,ForAltMove,RegAltMove1
- `示例\文字不透明窗口透明.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- `示例\最大窗口.WCS` - themes=flow-functions,variables-strings,process-dll,visual-media; subs=WIN1
- `示例\没有键盘焦点.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnT1
- `示例\画布演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnPaint
- `示例\眼睛护士.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DOLOOP,WIN_CAP,OnTimer1
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\解答集\最大窗口.WCS` - themes=flow-functions,variables-strings,process-dll,visual-media; subs=WIN1
- `示例\设定背景色.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\读键盘灯_ 状态.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\软键盘\软键盘.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘.旧.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoIt,ReleaseFocus
- `示例\软键盘\软键盘V2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘v4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,CheckKey,OnClose,UpdateCase
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\进度条加文本2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
- `示例\非窗口控件操作.WCS` - themes=flow-functions,variables-strings,messages-events-hotkeys
