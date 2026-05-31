# EDIT

- Raw heading: `'EDIT'`
- Category: `gui-controls`
- Source lines: `725-763` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `EDIT`

## Help Text

```text
命令: 'EDIT'
格式: EDIT[-|+.*=] [-right] [-center] [-vcenter[:缩小量]] [-rich] [-3D] [*]
<编辑框名称>,<编辑框形状>,[编辑框内容],[编辑框事件],[编辑框类型],[颜色],[字体]
功能: 建立一个单/多行文本编辑框。
参数: ■-表示水平滚动条；|表示垂直滚动条；+表示无边框；.表示不转换\n否则转换；*表示预解释事件(变量
)；=表示编辑框内容是文件名。注意以上参数需紧跟命令“EDIT”后，不要有空字符！也无顺序之分。
文本默认左对齐，-right 右对齐，-center 居中，-rich 可设置颜色，-3D 3D轮廓。-u2d unix2dos
<编辑框名称>参数前的 * 表示退出代码块或函数时自动回收。
■编辑框名称: 字串，编辑框名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■编辑框形状: 编辑框位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■编辑框内容: 字串，初始化编辑框时填入的文字内容。\n或原生换行。逗号可用变量（事件同）。
■编辑框事件: 在单行编辑框内按下回车键时执行的命令，必须是 PECMD 支持的有效命令。
■编辑框类型: 数字(累加)，默认为0，正常编辑框，“－”负号为灰色禁用，1密码输入框，8只读，4多
行，0x10不可见，0x20可编辑并支持自动换行，0x40/0x800跳到末尾/行尾；0x100接受一个拖入文件名
；0x200接受所有拖入文件名，多行；0x400数字。为兼容:单独的2=禁用 3=只读 0x1000按字符换行
■颜色: 数字，由"文字颜色#背景颜色[#活动文字颜色#活动背景颜色]"组成，省略时为默认颜色。
■字体: 格式为“字体大小[~^][:字体名]”。 ~:反缩放 ^内核大小
字体名可以附带其他修饰[**BbUuIiSs#Weight#Width#CharSet#Quality#Orientation#Escapement#
OutPrecision#ClipPrecision#PitchAndFamily]。适用其它字体设置。  缩小量<0:按字体高分
示例: EDIT Edit1,L32T244W240H24,C:\Windows,ENVI @Label1=%Edit1%,0x224
备注: ※该命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※要设置编辑框的文字内容，可使用 "ENVI @编辑框名称=文本内容" 来设置，参照 ENVI 命令的说明。
※"ENVI @编辑框名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @编辑框名称.ReadOnly=数值"来设置编辑框的只读状态；0为非只读状态，非0为只读状态。
※可用"ENVI @编辑框名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @编辑框名称.LINE=数值"来使某行可见。不可查询。行号从1开始。0和1直接跳回1行号，
“-1”直接到末尾。而以:引导为相对位置，负数为上滚行数。
※可用"ENVI @编辑框名称.Val=?变量名"来获得实时内容。
※可用"ENVI @编辑框名称.Color=[:字号[:字体名:]BITUL;][颜色[#背景色]][;起始位置[;终止位置]]"
设置颜色字体。位置按内容计算，从0开始。省略位置为当前选择的范围。-1为最末尾。 终止位置默认
为-1。汉字和换行占一个位置。B:粗体 I:斜体 U:下划线 L:连接 T:删除线
位置可以为“行号:[列号]”，行号列号从1开始。
※可用"ENVI @控件名称.*del="来删除。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\CursorTest.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\DROPFILE_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDrop2,OnDrop1
- `示例\EDIT-LABE-3D轮廓演示.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN3
- `示例\EDIT_ReadOnly.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win2
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\EDIT修改并定位.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,SetPos
- `示例\edit加解密.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\EDIT更新显示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\Edit滚动.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\Gui进度测试.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN1
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RICHEDIT-EN_CHANGE--新版不用了.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\RICHEDIT1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SetLimitText.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEDIT2_CHANGE,SetLimitText
- `示例\SPIN_TEST.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS_标签切换2.txt` - themes=gui-controls,tables-lists
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\TEST_消息参数.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=窗口1
- `示例\TEST_消息映射.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\不同透明度窗口2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,W_LABE,W_EDIT
- `示例\分区演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\单击停止定时器.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\实时调试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\将窗口定义为私有的辅佐函数.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=SetPrivateWin,&WIN01
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\无激活无焦点按钮.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,OnMouse,TryIt
- `示例\无激活无焦点按钮2.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\没有键盘焦点.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnT1
- `示例\滑块演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\滚动条对应为一列表.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EENEKEY
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\监视多个变化.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnTMPDir,OnFileimg
- `示例\繁体测试.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
- `示例\背景进度条-PBAR光滑.wcs` - themes=gui-controls,flow-functions,variables-strings,visual-media; subs=WIN1
- `示例\表格和EDIT内按回车键.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=A,CA,C1,C2
- `示例\表格选择单元格并记录.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,PUSHPOS,POPPOS,OneAdd
- `示例\设定背景色.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\超级捕捉.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\进程间传递字符串.wcs` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,OnSETTEXTL1,GetWindowText,OnSEND
