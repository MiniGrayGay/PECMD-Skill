# LOAD

- Raw heading: `'LOAD'`
- Category: `startup-session`
- Source lines: `1796-1830` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LOAD`

## Help Text

```text
命令: 'LOAD'
格式: LOAD [-del] [--m] <文件路径|*[文件名]#脚本ID[|目录]>[|偏移[|长度限制]][*函数名][,起始盘符]
[参数表]
格式: LOAD <*[文件名]##内部脚本ID[:目录]>[|偏移[|长度限制]][*函数名] 友好别名 [命令参数] //友好型
格式: LOAD [--logs:[*]log文件名]  --mem 变量名 [命令行参数]      //运行内存动态文件代码
//开关 --logs:[*]log文件名]           //开关 --Local：Forcelocal=1模式
//开关 --EnviMode：EnviMode=1模式     //开关 --ncd：不转移当前目录不设置环境变量(多线程)
//开关 - ：不转移持久栈
//开关 -this 或-* ：不转移持久栈和执行栈
功能: 按顺序逐条运行配置文件中的命令。  //注意：文件名有空字符需要""括起来
参数: ■指定文件名(含路径，支持环境变量)，及参数。偏移：从此处开始。偏移、长度限制支持TGMKS
■-del:加载后删除该脚本。     --m: \搜寻模式是执行所有分区上的文件，否则为第一个。
■*函数名:调用文件中的该函数并退出。
■|目录:如果目录为纯数字，需要用用一对"或',或换为“:目录”的形式.
示例: LOAD \外置程序\PECMD.INI  A B 或  LOAD #102 A B 或 LOAD "X:\Program Files\a.ini" "1 x" 2
LOAD --mem &MyStript A B C       对文件名#123,  LOAD   #123 p1 要写成   LOAD   .\#123  p1
LOAD├──┼──────────────────────────────────────────────┨
备注: ※每条命令单独一行，主流程的命令是完全按顺序执行的。不正确的命令或空行将忽略不计。
※配置文件支持整行和行后注释，整行注释可以用"//"(建议)或";"或"`"，行后注释是" //"或";"或"`"
※在配置文件中可以使用环境变量"%CurDir%"表示当前目录，"%CurDrv%"表示当前盘符。
※如果文件路径第1个非"字符是"\"，则搜索所有磁盘指定目录中的文件，如"LOAD \MyWinPE\PECMD.INI"
※配置文件所在目录被设置为当前目录，这样创建快捷方式时，快捷方式目标路径可以使用相对路径。
※其它的参照MAIN命令的说明。偏移[+长度限制]使得可以运行非文件系统(设备或片段)及合并脚本
※LOAD 支持文件编码字符集指定。CMPS压缩前：有BOM的以BOM为准；否则在第一行用#code=字符集数字
指定；如果第一行为#!开始，则放在第二行。BOM有UNICODE UNICODEBE UTF8。
※友好型：指定友好别名为%0，而不是含#的资源名。 脚本ID资源的目录默认为SCRIPT。
※文件路径或某一参数如果含有空字符，需要双引号括起来。否则会被分断。
※LOAD没有省略时，第一个字面上连续串当作文件名无论是否含有空字符变量，对应双引号可省。(兼容)
☆书写命令标准请使用 windows、LINUX 的命令行标准，这是也是 LOAD 命令的标准写法。
☆为避免 文件名 和后面 #脚本ID 混淆，可用引号括起来，此时可以为非数字
```

## Related Examples

- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\LOAD函数.wcs` - themes=startup-shell,flow-functions,process-dll,messages-events-hotkeys; subs=FUN2
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\SHEL切换到My桌面.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\THREAD个数.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,X1,X
- `示例\TimerWallpaper.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnSize,OnHide,OnExit
- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\共享内存.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=TESTSHM
- `示例\内存成组命令2.wcs` - themes=startup-shell,variables-strings,messages-events-hotkeys
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\压缩测试.wcs` - themes=startup-shell
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多信号等待.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,MF,SF
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\批处理形式的WCS脚本.cmd` - themes=startup-shell,flow-functions,variables-strings,files-registry-shortcuts
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图片.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnShow,OnChange,OnPic
- `示例\眼睛护士.cmh` - themes=startup-shell
- `示例\繁简体切换演示.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,ONXCode
- `示例\线程测试.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnTest
