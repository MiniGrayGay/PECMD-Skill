# PINT

- Raw heading: `'PINT'`
- Category: `other`
- Source lines: `2437-2464` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `PINT`

## Help Text

```text
命令: 'PINT'
格式: PINT [-TaskBand|-StartMenu] [*菜单DLL文件名,]<文件名称>,[菜单名称|菜单标识|#字符串ID]
功能: 将 EXE 或 LNK 文件 Pin 到"开始菜单"或"任务栏"，NT5.x系统只支持"开始菜单"。
参数: ■文件名称: EXE、LNK 等文件名，要带路径和扩展名，支持环境变量解释；
■菜单名称: EXE、LNK文件右键菜单对应的字符串，如"附到「开始」菜单(&U)"、"锁定到任务栏(&K)"；
建议只写前部分，"U)"等快捷键标识不写的好；
■菜单标识: 可以用"[-]StartMenu"或"TaskBand"，分别表示Pin到"开始菜单"，Pin到"任务栏"[脱离]
■字符串ID: 数值，"附到「开始」菜单"、"锁定到任务栏"在SHELL32.DLL资源字符串的序号。
#5382:从「开始」菜单脱离
PINT├──┼──────────────────────────────────────────────┨
示例: PINT %SystemRoot%\Regedit.EXE,StartMenu 或 PINT %SystemRoot%\Regedit.LNK,附到「开始」菜单
PINT %SystemRoot%\Regedit.EXE,TaskBand  或 PINT %SystemRoot%\Regedit.LNK,锁定到任务栏(&K)
PINT %WinDir%\System32\calc.exe,#5381   或 PINT %WinDir%\System32\calc.LNK,#5386
备注: ※该命令需系统功能的支持，在一些精简系统或XP、2003系统中可能因功能的精简或欠缺而无法实现；
※"菜单名称"、"菜单标识"和"字符串ID"3个参数只取其一，当3个参数均省略时表示Pin到"开始菜单"；
这3个参数因系统而异，建议使用系统的"菜单名称"(如“附到「开始」菜单(&U)”)来表示；
※"菜单名称"原理上可以用系统右键菜单的其它项目，来实现一定的功能，如用"打开(&O)"来打开文件。
※Win10 如果本程序拷贝为 本程序路径.Dir\Exporer.exe 则使用之。否则如果无非0 (DWORD)HKLM\Soft
Ware\PELONGON\USRCF\NOTMPEXPLORER 则临时创建一个。如果无非0(DWORD)HKLM\SoftWare\PELONGON\
USRCF\NODELAYEXPLORER，则Exporer.EXE TaskBand时按需延时。本程序路径.WIN10FromStartMenu
本程序路径.WIN10ToStartMenu  HKLM\SoftWare\PELONGON\USRCF\下的 WIN10FromStartMenu、
WIN10ToStartMenu、WIN10FromTaskBand、WIN10ToTaskBand  PECMD的5381/5382串 可配置Win10对应菜
单名 也可一起放入 本程序路径.USRCFG.INI
```

## Related Examples

- `示例\UDTOOL.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=udLoadIcon,udAutoLink,udAutoLink1,UD_RUNEXEF
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
