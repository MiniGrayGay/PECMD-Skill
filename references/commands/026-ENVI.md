# ENVI

- Raw heading: `'ENVI'  'SET'`
- Category: `variables-strings-data`
- Source lines: `780-962` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `ENVI`, `SET`

## Help Text

```text
命令: 'ENVI'  'SET'
格式: ENVI[.$#%~~.*=<>-x1-[Lfr:Lto[:Rfr:step]]] [&[&]|^][$][#][-][*][ ][[~析构函数~]名称][=值]
ENVI[.$#%~~.*=<>] &::[名称][=值]     //全局ＰＥ变量
SET-copy  ＰＥ变量名=源ＰＥ变量名[;源偏移;长度;目的偏移]   //2进制拷贝对象，扩展为部分拷贝
SET-cmp  ＰＥ变量名=源ＰＥ变量名;源偏移;[长度];目的偏移;[S|s|I|i] //比较 S/s/I/i字符串比较
，S/I宽字符，s/i窄字符，I/i不分大小写, S/s/I/i且没有长度字段则无长度串比较
SET-tom   ＰＥ变量名=源ＰＥ变量名   //UNICODE转多字节串（如GBK）
SET-tow   ＰＥ变量名=源ＰＥ变量名   //多字节串（如GBK）转UNICODE
SET-addr  [地址名][;长度名]=源ＰＥ变量名   //返回内存地址，字节长度
SET-swap  ＰＥ变量名=ＰＥ变量名2   //对象内容交换
SET-make  ＰＥ变量名=[地址|&PE变量名[@[$]偏移]][;[*][[$]字节数]]  //创建PE变量。*为char串
SET-mkdummy  ＰＥ变量名=[地址][;[*][[$]字节数]]  //同-make,但只利用原内存创建dummy对象
地址 可为 PE变量名[@[$]偏移] 或 (shm)共享内存名[@[$]偏移]   字节数为~由对象确定  $:加宽
SET-mkfixdummy  ＰＥ变量名=[地址][;[*][字节数]]  //同-mkdummy,但内存将不变动
SET-zero  ＰＥ变量名=[[$]数值][@[$]偏移]][;[$]数量]  //清除变量的内存，默认0  $:加宽,可多次
//后缀-env //临时取消forcelocal便于操作环境变量，必须是第一个后缀
//后缀-std //临时EnviMode=1便于操作环境变量，必须是第一个后缀
//后缀-ret[回溯级别]    //回溯指定级别(默认1)再操作ＰＥ变量名，如函数返回
//后缀-get[回溯级别]    //回溯指定级别(默认1)再获取ＰＥ变量，如函数传入ＰＥ变量名
//后缀-raw              //等号后的部分不解释
SET-数据类型  ＰＥ变量名=数值[:[~]偏移字节数]   //在ＰＥ对象中制作指定类型的2进制数据。
SET?数据类型[0[@]s] 源ＰＥ变量名或地址=变量名[:[~]偏移字节数]//取ＰＥ对象中指定类型2进制数据
SET-*结构体  ＰＥ变量名.成员=数值[:[~]附加总偏移字节数]
SET?*结构体[:0[@]s] 源ＰＥ变量名.成员=变量名[:[~]附加总偏移字节数]
。0:补0,@去0x,s带符号,数据类型：char wchar short int long longlong int64 float [l]double
[int]ptr(指针)  ~:类型单位  BOOLEAN=bool=1 BOOL=enum=4   两命令整数值可用&var(取地址)
ENVI^ 专用于控制命令.^为第一个后缀
SET-def  ABC  //确保本级有ABC变量，无则加一个空变量，有则什么也不做。ENVI &&ABC等也可。
ENVI-ex 返回名=[&[&]]待查变量名  //检查是否存在该变量 &为PE变量，&&本级PE变量，否则环境变量
变量名第一个前缀^表示环境变量(ENVI ^ABC=1)，同样%^变量名%也为环境变量；不受FORCELOCAL控制。
功能: 设置或清除环境变量。SET是PE变量版。
SET等价于ENVI & 。SET-def和SET & 等价于ENVI && 。其它和ENVI相同。 -[f1:t1[:f2]]为向量操作
参数: ■指定环境变量名称和值。
"."表示\n转换为换行，如果是控件为禁止换行。"$"表示值按16进制转换为对应字符，8个一组或空格
分隔；"%"默认按10进制转换，空格分隔；均为UNICODE。"~"表示变量再解释一次；"~~"再2次。"*"多
轮次"$""%"时，[*重复因子]数据。=按空格分隔的词重复,[*重复因子] 词.#配合$%转换为对应字节/内
存模式。<>针对ＰＥ变量，<为在后面追加，>为在前面插入。-x1 -x2 -x3 表示再解释1~N次
前导"$"表示设置系统级环境变量，"#"表示设置用户级环境变量,可同时用；均广播所有程序,5秒等待
超时，且系统忙。*-配合$#, -为THREAD后台广播；*只设置系统,不广播,以后可以ENVI来一次广播。
前导"&"表示设置函数或窗口ＰＥ变量。$$自动宽度
前导"&&"表示定义功能，即添加或设置本级变量，本级没有就添加，有则仅设置本PECMD程序内部使用
的环境变量。"&&"同时可屏蔽/保护上级变量。
环境变量如果没有等号=，则删除变量。       如"ENVI ABC"
PE变量如果没有等号=，则仅清除变量内容。   如"ENVI &ABC"
如果不指定值，则环境变量设为空值。        如"ENVI ABC="   "ENVI &ABC="
"ENVI *"(省略名称和值)表示将光驱的盘符以CDROM0、CDROM、CDROM1、CDROM2 等写入系统环境变量。
"ENVI $" 设置以下系统环境变量后广播变更通知：
Favorites      收藏夹目录
Desktop        桌面目录
ENVI: StartMenu      开始菜单目录
SET: Startup        启动菜单目录
Programs       程序菜单目录
SendTo         发送到目录
Personal       我的文档目录
QuickLaunch    快速启动目录
■"ENVI " 注册表中环境变量变更通知所有程序(5秒超时，避免假死可用多线程或多进程)。
■析构函数 仅第一次定义该ＰＥ变量时有效。在退出变量定义范围时调用“析构函数 变量引用 变量值"
示例: ENVI TEMP=%SystemDrive%\TEMP  或 ENVI &&ABC=123   或 删除ABC：ENVI &ABC  或 ENVI$ NL=0d 0a
或 ENVI$ DATA=*1M 30 0d 0a  或  ENVI= DATA=*1K 0x00  或 ENVI$# &DATA=*1K 30
或 SET-def ~ClosehandleX~h=0。销毁时调用 ClosehandleX &h %&h% 或 SET~-x1-[1:2] B%%d=A%%d
备注: ※使用"EXEC"执行的程序，会自动继承本程序的环境变量，换句话说，如果在配置文件中设置不带"$"的
"ENVI"环境变量，对后面的"EXEC"程序也会有效。窗口名和控件名也可以带&。
※ENVI^ EXPORTLOCAL=1 可以允许自动继承本程序的ＰＥ变量。
※ENVI^ EXPORTLOCAL=0 重新禁止自动继承本程序的ＰＥ变量。(默认)
※ENVI^ EXPORTLOCAL=&1 可以允许自动继承本程序的ＰＥ变量。只对本级及以后级别有效，线程中用到
※ENVI^ EXPORTLOCAL=&0 重新禁止自动继承本程序的ＰＥ变量。(默认)只对本级及以后有效，线程用。
※ENVI^ FORCELOCAL=1 强制所有变量为ＰＥ变量。能最简单变多线程或多任务(并行窗口)。
※ENVI^ FORCELOCAL=0 取消上面的强制。(默认)
※ENVI^ EnviMode=0 兼容4.0模式，默认。空变量不解释。并自动多轮次非顺序解释。(默认)
※ENVI^ EnviMode=1 标准模式。空变量解释为空。顺序解释1遍。但仅对=前的变量名多轮次 (建议)
※当参数为空或仅有参数"$"时可以起到刷新环境变量的作用。允许空字符。注意多余的的空字符。
※标准模式下没定义的变量为空，而不是不翻译(实为一种不确定状态)。
※注意：支持前后的空字符。 如 TEAM ENVI ABC= 123  |... 则ABC为" 123  "而不是"123".
※"~"表示变量再解释一次，即解释后的数据作为变量名，返回其值。"~."解释后的数据作为函数参数，
返回其值。"~*"表示符合函数参数格式按"~."，否则按"~"解释。"~~"则如此两次。
"~"、"~~"、"~."、"~*"，可反复调用。
※允许空字符。小心末尾的空字符将被丢弃。如：ENVI  A=123          |  ENVI  B=123
//A=123后面的空格有效，B=123后面的空格全部丢弃。
├──────────────────ＰＥ变量────────────────────────┨
※ＰＥ变量由SET-def A=或SET &A=或ENVI &&A=创建并赋值（有则只赋值）；创建在本级；退出其范围时
自动销毁。 ＰＥ变量只是清空和修改，不能删除；以保证变量稳定的共享关系。
※ＰＥ变量有遮盖效应，子级变量遮盖同名上级变量。多线程中必须用ＰＥ变量，以保证互不干涉。
※ＰＥ变量的读取为%&变量名%，子级优先。函数返回，该级ＰＥ变量自动释放。ＰＥ变量可直接用SET。
※全局ＰＥ变量：所有函数、线程都可访问操作，不会自动销毁。程序运行中始终有效。
※线程创建后自动将共享点之后的PE变量复制到子线程。
※窗口和有持久栈的函数（*函数）的变量是共享的；后面函数或块的是非共享的，子线程自动复制一份
※如果使用"EXEC"执行的程序，不会自动继承本程序的ＰＥ变量。窗口名和控件名也可以带&。
※值传递和引用传递。值传递：传递的是值，单向传递，调用者到被调用者，如 %ABC%，有一对%。
※引用传递：传递的是变量名，调用者和被调用者双向传递，可以回传数值，如 ABC，无一对%。
★必须注意，引用传递支持2进制，包括2进制0，2进制0无法用值传递。
※刷新桌面：ENVI @@DeskTopFresh=[clearicon][;][1/2/4/8/16][;[-/+]路径] //1:刷新桌面和我的电
脑窗口 //2：专业刷新桌面，只刷新桌面 4:改变后刷新 8:刷新图标和文件关联
16[:方法]：刷新目录（默认桌面）-为删除+为增加默认刷新       clearicon: (先)清除图标缓存
※开启托盘菜单：          ENVI @@TaskIcoMenu=1
※关闭托盘菜单：          ENVI @@TaskIcoMenu=0
※托盘菜单开启/关闭切换： ENVI @@TaskIcoMenu=2
※一般在系统级热键中用，操作的是系统级托盘。应用程序中使用则是程序级，程序退出自动消除。
※HELP默认颜色： ENVI^ HelpColor=[*命令行高] [前景色][#背景色]      //全局
※词语分断 ENVI^ Arg=*[分断字符集]被分断字符串
=后有*则被分断字符串中间的分段符串也作为一个哑元，否则丢弃。覆盖本函数或LAMDA参数表，引用
同函数参数。分断字符集：为空则为:sp:；特别地:sp:表示空字符；]用\]；\用\\；支持变量。
分断字符集外面的[]不可省。=后有*则，奇数哑元才是词语，偶数哑元是分断字符集组成(可能为空)
※剪切板： ENVI^ Clipboard=字符串      //支持变量
※剪切板： ENVI^ Clipboard?=变量名     //查询
※查询文件版本： ENVI ?文件版本变量名[,产品版本变量名][,2]=FVER,文件名 //2:文件自己
※获得拖入文件名： ENVI ?[单个名],[全部名]=DROPFILE,wParam
对应的消息为WM_DROPFILES， wParam为消息参数1。单个名返回第一个。全部名返回全部,多行
示例: ENVI @LABE1.MSG=0x0233::wp,lp, CALL OnDrop1 %wp%  %lp%
_SUB OnDrop1
TEAM ENVI  ?&&F1,&&FS=DROPFILE,%1| ENVI @LABE1=%&FS%
_END
※移动鼠标位置： ENVI @@Cur=X;Y                      //“;”或为“,”。下面均同
※查询鼠标位置： ENVI @@Cur=?[@HWND;][[名]X][;[名]Y][;POINT结构名][;按键名][;RC名][;bIn名]
※查询鼠标位置： ENVI @窗口名.Cur=?[变量名X][;变量名Y][;变量名客户坐标X][;变量名客户坐标Y]
※移动鼠标位置： ENVI @窗口名.Cur=X;Y
※显示隐藏鼠标： ENVI @@Cur=*数字  //0为隐藏鼠标，1为显示；要配对。
※查询窗口ID控件ID：ENVI @窗口或控件名.ID=?[WID名][;控件ID名]
※查询文件位置：ENVI ?[起名][,长名][,簇大小名][,磁盘块表名][,块数名][,分区起始名]
[,DEV返回名]=FPOS,文件名
磁盘块表：表示在分区上的分布，每块一行，每行依次为起始和长度。起始-1 为特殊压缩或洞
//最多65535块 65536则可能未完，字节单位,块数前-表示相对0簇地址。起始-38:驻留文件
※查询某点出的窗口：ENVI ?[名][,顶名]=PWIN,[x],[y][,标志]
标志:1=去掉隐藏的  2=去掉禁用的 4=去掉透明的 0:全部 默认=3
※捕鼠器A： ENVI @窗口或控件名.MouseCapture=1/0   //  1为开启   0为释放
※捕鼠器B： ENVI @窗口名.MouseCapture=#1/#0       // #1为开启  #0为释放
※ENVI @@EATEKEYS=组合键1 组合键2 ...     //拦截按键 组合键格式同HOTK，但不可含空字符
如 ENVI @@EATEKEYS=VK_LWIN  VK_RWIN ALT+VK_TAB  Alt+VK_ESCAPE  Ctrl+VK_ESCAPE
※ENVI @@RMENU=变量名;文件名    //获得文件的右键菜单，多行。空行一般为分隔符
※命令别名：ENVI^ Alias [-opt] 命令别名=[命令前半部]  //命令前半部替代的命令别名,-opt优化
※开关ENVI $#广播：ENVI^ EnviBroad=0/1/-           // 1为开启(默认)   0为关闭  -为后台
※开关&&__arg参数表(兼容精简版)：ENVI^ __arg=0/1   // 1为开启   0为关闭(默认)
※PECMD内存变量： ENVI^ memvar=[?返回名,][:字节数:]偏移地址,值   //修改/查询PECMD内存变量
※PECMD内存变量： ENVI^ LoadEnvi [[HKCU\]子路径|-] [变量名]//从注册表刷新[环境变量],慎用!!
※查询父进程号： ENVI ?返回名=PPID,进程号
※查询本进程是否为管理员： ENVI ?返回名=ISADMIN
※背景进度： ENVI @窗口或控件名.percent=[百分比][RLCVEF][:背景色][:进度色][:文本色][:文本]
※           ENVI      @@percent=窗口号:[百分比][RLCVEF][:背景色][:进度色][:文本色][:文本]
※私秘模式(内存用完清0)：ENVI^ zero=0/1   //0为关闭(默认)    1为开启
※禁止X64重定向： ENVI^  DisX64=1,OldCfg
恢复：ENVI^  DisX64=%OldCfg%     //一定要配对，变量名前后一致，中间不要修改它
※查询windows版本号： ENVI ?返回名=WinVer[+][;[^][+]*|文件] //或按文件(可*)获得产品版本，
*:系统核心文件,^为文件版本， +则用文件版本地位修正WInVer
※查询是否PE中： ENVI ?返回名=ispe
※查询程序/系统位数：ENVI ?字符串名,数字名=PEBIT,[程序或System32目录]   //返回x86/x64/ia64
※查询固件变量：ENVI ?[$.]返名[,属性名]=FVAR,变量名[;名字空间GUID] // 非pe变量或$或非. 返HEX
※操作固件变量：ENVI ?[-v][属性]=FVAR+[$#%],变量名[;名字空间GUID],值     //空值删除 -v:name
ENVI ?$&v=FVAR,BootOrder  //#字节模式 $16进制 %10进制
※回调函数： ENVI^ WndProc[1|2|3][C][,指针变量]  //C为C调用。
```

## Related Examples

- `示例\7z.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=7zip
- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\ANSI-HEX.wcs` - themes=variables-strings,messages-events-hotkeys
- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BigTabl2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\bingbing.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,Test1,Test2
- `示例\BootOrder_EFI-Set.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=TestEFIBoot,ChOrderEFIBoot
- `示例\BROWDirX.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnWndProc1,OnWndProc2
- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\CallAllDllSort.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CallAllDllSort
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\CONTINUE_BREAK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DateTime.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnTime2
- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\DiskOnline磁盘联机.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=IsOnLine
- `示例\DROPFILE_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnDrop2,OnDrop1
- `示例\EDIT_ReadOnly.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win2
- `示例\Edit位置.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnMouse,Set_Color,TryIt
- `示例\EDIT修改并定位.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,SetPos
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\edit加解密.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\EDIT更新显示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=a
- `示例\Edit滚动.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\envi-env.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys
- `示例\ENVI-sys.wcs` - themes=flow-functions,variables-strings,process-dll
- `示例\EXECTimeout.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=EXECTimeOut
- `示例\EXIT-FORX-MESS.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyMainWIN,OnEnd,FUN1
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\FindCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FINDCDROM
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\GET_NETCARD.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GET_NETCARD
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetIP.WCS` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=GetCardId,GetCard,GetIPX
- `示例\getmbr.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\GetPhyPt.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetPhyPt
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GIF动画演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\HasNetLink.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys; subs=HasNetLink
- `示例\HKEY注销.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1,RemoveHKEY,OnITEM1
- `示例\HKEY注销2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnITEM1
- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\IPADDR_TEST.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2,OnButton3
- `示例\IPAD清空.wcs` - themes=gui-controls,flow-functions,variables-strings,device-network-ipc; subs=WIN1,OnITEM1,OnITEM2
- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\LABE_CENTORX.WCS` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\list_pcip.wcs` - themes=flow-functions,variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\LIST_UDISK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys,tables-lists
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\LIST的isel用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\login_pecmd.ini` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=LOGIN_WIN,OnEND
- `示例\mailslot示例.WCS` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\MemoryCopy测试.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\MKPECMDBIG5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=INITAUTO,WAIT_FIND_WIND,HelloWindow,SetAcative
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\NetShare.WCS` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=CreateDrive,RemoveDrive
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PECMD4不能运行的代码.wcs` - themes=variables-strings,process-dll,messages-events-hotkeys
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\Pecmd数组.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组2.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\Pecmd数组3.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys; subs=LISTARRAY
- `示例\PECMD查看LOGS.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=OnT1,OnSize_WIN1,OnName,WINTAIL
- ... 259 more examples; see `../examples-by-command.md`.
