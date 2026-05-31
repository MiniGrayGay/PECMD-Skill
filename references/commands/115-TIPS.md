# TIPS

- Raw heading: `'TIPS'`
- Category: `gui-controls`
- Source lines: `3237-3260` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TIPS`

## Help Text

```text
命令: 'TIPS'
格式: TIPS[.*] [提示框标题],<提示框内容>,[寿命],[图标样式ID],[<@[A]提示框位置>|[托盘图标]],[#WID]
TIPS#[.*] [提示框标题],<提示框内容>,#[寿命],[图标样式ID],[<@[A]提示框位置>|[托盘栏图标]]
TIPS -dummy [?]模拟设置  //设置或清除TIPS模拟,只需1次 ?只对win10有效
功能: 在屏幕指定位置或托盘处显示一个气泡提示框，省略所有参数时表示清除无效托盘图标。TIPS - 清除气
泡提示框。TIPS * 清除托盘栏图标和气泡提示框。后缀*为窗口私有TRAY控件;更新时[托盘栏图标]可填
为**而图标保持不变。   -w:等待  -f:程序结尾强制保持
参数: ■提示框标题: 字符串，提示框标题处显示的文字，长度不能超过64个字符，超出部分无效。
■提示框内容: 字符串，提示框显示的正文内容，长度不能超过256个字符，可以用"\n"表示分行。
“.”表示不转换\n。#为必须定界符，此时提示框内容可任意字符。
■提示框寿命: 数字，表示提示框持续显示的时间(毫秒)，省略为默认10秒，最长显示时间由系统决定。
■图标样式ID: 数字，默认0(无图标)，1(信息图标)，2(警告图标)，3(错误图标)，4或以上(托盘图标)
■提示框位置: 必须带前导"@"，表示在屏幕指定位置显示提示框，前导"A"表示箭型提示框，省略"A"时
表示方型提示框，位置用LxxTyy表示(xx、yy代表数字)，该参数与"托盘栏图标"不能同用
■托盘栏图标: 格式为"[文件名][#数字]"，省略"文件名"时使用 PECMD.EXE 程序资源中指定的图标。
示例: TIPS TT,11\n22\n33,5000,1,#1  TIPS TT,11\n22\n33,5000,2,@aL600T400   TIPS -dummy ?R*-20B*-20
备注: ※托盘栏气泡提示框在 PECMD 结束后也结束。
※屏幕提示框在 PECMD 结束后也结束，所以要保证 PECMD 生命期比提示框寿命稍长(WAIT命令延时)。
```

## Related Examples

- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\tips-ts.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=Mouse_In,MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\按钮提示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN3,DisplayGfile
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\软键盘\软键盘.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\软键盘\软键盘V2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,SetTray,OnShow,DoMenu
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
