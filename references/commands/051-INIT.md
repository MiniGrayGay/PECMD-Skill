# INIT

- Raw heading: `'INIT'`
- Category: `startup-session`
- Source lines: `1595-1623` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `INIT`

## Help Text

```text
命令: 'INIT'
格式: INIT [选项列表][,等待时间][,USB起始盘符]
功能: 执行最基本初始化，注册Window外壳，初始化用户文件夹和环境变量，安装键盘钩子，并建立以下目录:
Favorites  收藏夹目录                                              Programs     程序菜单目录
Desktop    桌面目录                                                SendTo       发送到目录
StartMenu  开始菜单目录                                            Personal     我的文档目录
Startup    启动菜单目录                                            QuickLaunch  快速启动目录
参数: ■选项列表: 支持4个选项，由"C"、"I"、"K"、"U"组成，可不定项使用，不分先后顺序。
◎选项"C": 表示将光驱的盘符写入环境变量；
◎选项"I": 表示将PECMD的部分功能安装到托盘图标的菜单中；
◎选项"K": 表示执行INIT命令立即安装低级键盘钩子，否则加载SHELL后才安装键盘钩子；
INIT: ◎选项"U": 表示检测USB移动硬盘的插入，自动分配盘符，提供移动硬盘的即插即用功能。
■等待时间: 数值，表示移动硬盘插入到设备就绪要等待的时间(毫秒)，设置太小可能无法分配盘符。
■USB起始盘符: USB起始盘符。默认为U
示例: INIT 或 INIT C 或 INIT CU 或 INIT CIK 或 INIT CIKU 或 INIT IU,3000
备注: ※执行INIT命令后，再执行SHEL命令加载指定的SHELL即可启动一个最小化的WinPE。
※执行INIT命令前确保%USERPROFILE%所在分区有一定的可写空间，否则INIT命令无法完成工作。
※带选项"C"时，光驱盘符保存在以CDROM开头的环境变量中(启动后须用无参数的ENVI命令刷新才生效)。
※带选项"I"时，启动后托盘出现一个图标菜单，菜单集成了常用功能，WinPE定制人员可修改菜单功能。
※选项"K"表示即刻安装键盘钩子，接管Ctrl+Alt+Del呼出任务管理器。
※带选项"U"时，启动后可实现移动硬盘的即插即用，可用命令"EJEC U-"或从托盘菜单移除移动硬盘。
※"等待时间"参数若省略时，将使用内定的默认值(3000)；选项"U"省略时，"等待时间"参数也应省略。
※公开发行WinPE的INIT命令不建议带选项"K"，本命令不能在命令行中使用，只能在配置文件中使用。
```

## Related Examples

- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8PE登录\su.ini` - themes=startup-shell,flow-functions,process-dll,files-registry-shortcuts; subs=LOGOBEGIN,LOGOEND
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\创建混合MBR.wcs` - themes=startup-shell,variables-strings,disk-partition
- `示例\最精简PECMD.INI\PECMD.INI` - themes=startup-shell,messages-events-hotkeys
- `示例\随字体自动调整大小.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnFixWinSize
