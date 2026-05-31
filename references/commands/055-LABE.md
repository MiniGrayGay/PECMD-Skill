# LABE

- Raw heading: `'LABE'`
- Category: `gui-controls`
- Source lines: `1689-1729` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LABE`

## Help Text

```text
命令: 'LABE'
格式: LABE[-|+.*>] [-right -center -left -trans -nf -w -vcenter -ncmd -3D -mod] [*]
<标签名称>,<标签形状>,[标签文字],[*][执行命令],[颜色集合],[字体大小:[字体名]]
功能: 在_SUB定义的窗口内建立一条静态文字标签。
参数: ■-与|表示水平和垂直滚动条(只能看不能动,否则用EDIT)，+表示带边框，.此处不转换“\n”；>则ENVI
@转换\n；*表示预解释事件(变量)注意以上参数必须紧跟LABE命令后，不要有空格！也没有顺序之分
-right 右对齐， -center居中，-left左对齐，-trans透明标签，-3D:3D轮廓。-mod:凸起 -nf:不闪
-w[x] 自动换行[可断词]
<标签名称>前的 * 表示退出代码块或函数时自动回收。-vcenter只用于单行文本。-ncmd无命令特性
■标签名称: 字串，标签名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■标签形状: 标签的位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■标签文字: 字符串，要标签显示的文字，支持多行显示，文字行间用"\n"表示断行。
■执行命令: PECMD有效的命令，如 EXEC $%CurDir%\a.TXT 或 EXEC $http://mdyblog.blog.163.com。
*则不显示手形状光标。
■颜色集合: 数值，依次由正常文字颜色、正常背景颜色、活动文字颜色和活动背景颜色四种颜色组成，
四个数值之间由'#'字符分隔，格式为"数值1#数值2#数值3#数值4"，支持16进制数值，如 0x00FFFF#0x
FFF0000#0x0000FF#0000，任一颜色值省略都采用系统默认颜色值,背景0xFFFFFFFF透明。如果活动组颜
色中某一#没有，则同正常组对应颜色；如只有0/1个#，两组颜色相同。
■字体大小: 数值，支持16进制数值，如0x0A，省略该参数时为系统默认的字体大小。-16 不可见。
LABE├──┼──────────────────────────────────────────────┨
示例: LABE Label1,L20T280W128H48,请点击"打开"按钮以浏览文件。
LABE Label2,L20T24W80H20,帮助说明,EXEC %CurDir%\ReadME.EXE,0xFF0000,12
LABE Label3,L20T48W80H20,DSystem,EXEC $http://mdyblog.blog.163.com,0x000000##0x0000FF,14
备注: ※LABE命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※当设置了"背景颜色"或"执行命令"时，"标签文字"会居中显示，居中显示的文字无法分行显示。
※要设置标签上文字内容，可以使用 "ENVI @标签名称=标签文字" 来设置 ，参照 ENVI 命令的说明。
※"执行命令"若是通过EXEC命令执行网页地址时，可以包含网址字符串"//"。
当"执行命令"不省略时，鼠标移到其上会变成手形鼠标。
※"标签文字"和"执行命令"均不能含有','字符；若"标签文字"非要含","字符，可用变量传入(%DouHao%)
可在下一条命令ENVI命令来设置，也可在窗口启动后通过启动一次定时器，在定时器内用ENVI命令来设
置。若"执行命令"非要含有','字符，可放入变量；可用CALL命令来完成；可用预解释模式(%MYCMD%)。
※系统默认的字体大小和颜色值在不同系统中可能不同，与系统的设置有关。
※可用"ENVI @标签名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※关于消息，默认没有消息。有命令时激活消息，没有命令但需要消息，可以用*放到命令域。激活消息
时被它挡住的控件不能操作。
※可用"ENVI @控件名称.*del="来删除。
```

## Related Examples

- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\bingbing.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,Test1,Test2
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\DROPFILE_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDrop2,OnDrop1
- `示例\EDIT-LABE-3D轮廓演示.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN3
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\LABE_CENTORX.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\LABE透明文本.wcs` - themes=gui-controls,flow-functions,process-dll; subs=Win1
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\PECMD自删除演示.exe.autoapp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RADI_CHEK_TRANS_6法.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinTest
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\SPIN_TEST.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\SWIN_dpi.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1,GetDpiPercent
- `示例\swinbar-color.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\SWIN穿透操作.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page1
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\TEST1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MAIN_COUNT,TEST22,MSG1,TEST1
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\TEST_消息参数.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=窗口1
- `示例\TEST_消息映射.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\timer限次定时器_test.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\tips-ts.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=Mouse_In,MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\不同透明度窗口.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnPOS,WIN1,WIN2
- `示例\不同透明度窗口2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,W_LABE,W_EDIT
- `示例\凸起的LABE.wcs` - themes=gui-controls,flow-functions; subs=WIN1
- `示例\分割线.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WIN1
- `示例\分区演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\单击停止定时器.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\固定窗口.wcs` - themes=gui-controls,flow-functions,process-dll; subs=WinMenu
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\外置子窗口演示.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- `示例\多级菜单+窗口菜单.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,MyMenu1,MyMenuSub1
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\多线程后台等待某键.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=FlashK,FlashK0,MoniKEY
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
- `示例\拖动控件.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnMOUSEBegin,OnMOUSEMOVE
- `示例\拖动敏感区.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\按键检测.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,GetKey
- `示例\捕鼠器2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\控件无默认焦点.wcs` - themes=gui-controls,flow-functions,messages-events-hotkeys; subs=WIN1
- `示例\文字不透明窗口透明.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- ... 29 more examples; see `../examples-by-command.md`.
