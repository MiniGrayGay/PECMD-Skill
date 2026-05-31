# SCRN

- Raw heading: `'SCRN'`
- Category: `other`
- Source lines: `2714-2727` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SCRN`

## Help Text

```text
命令: 'SCRN'
格式: SCRN [-win -taskbar -desk -max -display:名] [W,H,X,Y,任务栏位置,DpiX,DpiY,放X,放Y]
SCRN -cap[gui] [:格式:][文件名],[#窗口ID|<x:y:R:B>[;源文件]]  //屏幕捕捉   格式如:image/png
功能: 返回屏幕当前的宽和高。-win则为最大窗口大小。-desk不缩放
SCRN: 参数 ■变量名: 用于保存屏幕当前宽和高的变量名；
示例: SCRN ScrW,ScrH  或  SCRN -cap  a.bmp,0   或   SCRN -cap  win.bmp,#1181336
备注: ※变量名不能和已存在的变量名相同，当命令出错时两变量的返回结果均为空值或数值0
※屏幕捕捉:位置参数>=1则捕捉。无位置参数和窗口ID则获取先前的保存。无文件名则留到下次来取
```

## Related Examples

- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PE后台抓屏.WCS` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=AutoCap
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIN8任务栏.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WinMenu,OnStart,start
- `示例\分辨率变化时自动调整.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=OnDisplayCh
- `示例\图片转换.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
- `示例\抓屏.wcs` - themes=flow-functions,variables-strings,process-dll,messages-events-hotkeys
- `示例\最大窗口.WCS` - themes=flow-functions,variables-strings,process-dll,visual-media; subs=WIN1
- `示例\眼睛护士.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DOLOOP,WIN_CAP,OnTimer1
- `示例\解答集\最大窗口.WCS` - themes=flow-functions,variables-strings,process-dll,visual-media; subs=WIN1
- `示例\软键盘\软键盘v5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,PlaceIt,CheckKey,OnClose
- `示例\鼠标模拟.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
