# MENU

- Raw heading: `'MENU'`
- Category: `gui-controls`
- Source lines: `2018-2040` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `MENU`

## Help Text

```text
命令: 'MENU'
格式: MENU [-bar -sub] <菜单项名称>,[菜单项标题],[菜单项事件],[菜单项状态][,[?][<X:Y:W;H>]图片]
功能: 向自定义的托盘图标菜单添加一项菜单。
-bar：窗口菜单（第一个MENU命令要） -sub:后面是一个子菜单(_SUB)
参数: ■菜单项名称: 字符串，除分隔线外，菜单项名称应是唯一的，不能与其它控件或环境变量的名称同名，
当菜单项名称或菜单项名称的第一个字符为"-"时表示分隔线，否则表示正常菜单。
■菜单项标题: 菜单项上的文字，用于描述菜单项的功能或说明。
■菜单项事件: 点击该菜单项时执行的命令，必须是 PECMD 支持的有效命令。为***表示退出托盘图标
■菜单项状态: 默认为0，表示正常可用菜单，带-号或±1为灰色禁用菜单。2:分隔线 4:打钩 8:隐藏
0x20:分列
示例: MENU Menu2,分辨率1024X768 颜色32位 刷新率85,DISP W1024H768B32F85 或 MENU -
备注: ※MENU命令可以位于_SUB命令和_END命令之外。
※托盘图标菜单的图标由 _SUB 命令定义的窗口图标来决定，省略时采用 PECMD 的主图标。
※通过环境变量 %菜单项名称% 来引用菜单项标题. 还有%菜单项名称.Enable%
※用"ENVI @菜单项名称=新标题" 来设置修改菜单项标题。
※可用"ENVI @菜单项名称.Enable=数值"来设置编辑框的可用状态；0为不可用状态1为可用状态。
※可用"ENVI @菜单项名称.ID=?[hmenu][;控件ID名][;菜单序号]"查询ID名等。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\MENU_测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=MyMenu1
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\popmenu_测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMenu1
- `示例\richeditmenu.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,MyMenu,OnCOPY,OnPAS
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\右键注册器\Burner.wcs.ini` - themes=gui-controls,variables-strings
- `示例\多级菜单+窗口菜单.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,MyMenu1,MyMenuSub1
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\弹出式菜单.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DoMenu,MyMenu1
- `示例\眼睛护士.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DOLOOP,WIN_CAP,OnTimer1
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\自动脚本支持函数.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WAIT_FIND_WIND,HelloWindow,SetAcative,SetWindowText
- `示例\获取文件位置.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys
- `示例\软键盘\软键盘.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘V2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
