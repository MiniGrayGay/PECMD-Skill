# MEMO

- Raw heading: `'MEMO'`
- Category: `gui-controls`
- Source lines: `1978-2017` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `MEMO`

## Help Text

```text
命令: 'MEMO'
格式: MEMO[-|+.] [-right] [-center] [-vcenter[:缩小量]] [-rich] [*]
<编辑框名称>,<编辑框形状>[,编辑框内容][,目标文件名][,编辑框类型][,编辑框颜色][,字体]
功能: 在_SUB定义的窗口内建立一个多行文本编辑框。
参数: ■-表示无水平滚动条，|表示无垂直滚动条，+表示无边框，.表示不转换\n否则转换。注意以上参数必须
紧跟命令后面，不能有空格！也无顺序之分。
文本默认左对齐，-right 右对齐，-center 居中，-rich 可设置颜色。-u2d unix2dos
<编辑框名称>前的 * 表示退出代码块或函数时自动回收。
■编辑框名称: 字串，编辑框名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■编辑框形状: 编辑框位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■编辑框内容: 初始化编辑框时填入的内容，支持多行文字，\n或原生换行。逗号可用变量。
■目标文件名: 指定文本文件名，多行文本编辑框的内容由该文件载入。指定内容时忽略。
■编辑框类型: 数字(累加)，默认省略或为0，表示可编辑的多行文本编辑框，“-”负号为灰色禁用，
0x8位只读，0x10位不可见，0x20位可编辑并支持自动换行，0x40位跳到末尾；0x100接受
一个拖入文件名；0x200接受所有拖入文件名，多行；0x400数字。(为兼容)1-15=只读
■编辑框颜色: 字体:  见EDIT
示例: MEMO Memo1,L304T268W280H88,,%CurDir%\Readme.TXT,0
备注: ※MEMO命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※[编辑框内容]不为空时将忽略[目标文件名]，当[编辑框内容]为空时将加载[目标文件名]指定的内容，
超长的"编辑框内容"可以通过环境变量赋值来连接成一个新的字符串变量，方便在记事本中阅读。
※"ENVI @编辑框名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @编辑框名称.ReadOnly=数值"来设置编辑框的只读状态；0为非只读状态，非0为只读状态。
※前景颜色和背景颜色支持C格式的16进制数值，如 0xFFFFFF。
※可用"ENVI @编辑框名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @编辑框名称.LINE=数值"来使某行可见。详细参见 EDIT 控件命令。
※可用"ENVI @编辑框名称.Color=..."来设置颜色、字体。见EDIT
※可用"ENVI @控件名称.*del="来删除。
范例: ◎如何将编辑框之中的修改后的内容作为一个新变量来赋值使用？
A：%编辑框名% 如：
ENVI$ &&NL=0d 0a
EDIT| EDIT2,L36T25W187H49,EDIT2,,0x24
MEMO MEMO1,L38T81W182H77,MEMO1,,
MESS. EDIT2【%EDIT2%】   %&NL%  MEMO1【%MEMO1%】@#OK
```

## Related Examples

- `示例\7z进度信息.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=ImagexExemsg,WIN1,DoIt
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\Edit内容改变.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand
- `示例\Edit内容改变2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1
- `示例\Edit内容改变3.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnCommand,OnEN_CHANGE
- `示例\MSG.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=子程式
- `示例\OnMsg.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnOK,OnMsg
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\RichEdit-替换特殊符号.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Calc_exe,OnInit,OnInit_2,OnMouse
- `示例\richeditmenu.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,MyMenu,OnCOPY,OnPAS
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TEST_消息参数.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=窗口1
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区演示.说明框.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\按键检测.wcs` - themes=gui-controls,flow-functions,variables-strings; subs=WIN1,GetKey
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\网络通讯.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnRecv,OnQuit,OnListen
- `示例\自动调整大小-可变大小.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnSize_WIN1
- `示例\表格.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnB4,OnLButton,OnLButton2
