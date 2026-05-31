# PBAR

- Raw heading: `'PBAR'`
- Category: `gui-controls`
- Source lines: `2380-2399` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `PBAR`

## Help Text

```text
命令: 'PBAR'
格式: PBAR [*] [-smooth] <进度条名称>,<进度条形状>,[进度条进度][,[#颜色:]文本]
功能: 在_SUB定义的窗口内建立一条进度条。
参数: <进度条名称>前的 * 表示退出代码块或函数时自动回收。
■进度条名称: 字串，进度条名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■进度条形状: 进度条的位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■进度条进度: 浮点数(1～100)，初始化进度条的进度百分数，默认为0。
示例: PBAR Pbar1,L360T11W428H16,0
备注: ※PBAR命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※要设置进度条的进度和文本，可以使用 "ENVI @进度条名称=进度[;[#颜色:]文本]" 来设置 ，参照
ENVI 命令的说明；当设置的数值为-1时将会使进度条隐藏，大于100的数值将被忽略。
※可用"ENVI @进度条名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @进度条名称.color=颜色"来设置文本颜色。
※可用"ENVI @进度条名称.percent=[-]smooth"来切换光滑模式。
```

## Related Examples

- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\CPU.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SWIN_dpi.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1,GetDpiPercent
- `示例\Test7Zip.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnJieYa,OnWM_7ZIP,OnWndProc1
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\动态进度条\动态进度条文本.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\动态进度条\动态进度条文本1.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=&WIN1,OnDo,OnMsg
- `示例\没有键盘焦点.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnT1
- `示例\眼睛护士.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,DOLOOP,WIN_CAP,OnTimer1
- `示例\背景进度条-PBAR光滑.wcs` - themes=gui-controls,flow-functions,variables-strings,visual-media; subs=WIN1
- `示例\解答集\_SUB内延时.wcs` - themes=gui-controls,flow-functions,variables-strings,disk-partition; subs=__,WIN1
- `示例\设定背景色.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本.WCS` - themes=gui-controls,flow-functions,process-dll; subs=WIN1
- `示例\进度条加文本2.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本3.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本4.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进度条加文本5.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
