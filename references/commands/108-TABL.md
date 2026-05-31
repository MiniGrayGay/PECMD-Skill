# TABL

- Raw heading: `'TABL'`
- Category: `gui-controls`
- Source lines: `3061-3129` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TABL`

## Help Text

```text
命令: 'TABL'
格式: TABL [-hfont:头部字体大小[:字体名及修饰]] [-font:字体大小[:字体名及修饰][:头部高:头部颜色:渐
变度:::字体高:字体宽:行高]] [-color:[背景色][#文字背景色][#默认文字颜色][#选择单元格颜
色]] [-sps -cksz:打勾器大小]  [*] [名称],<形状>[,格式数据][,数据][,状态]
功能: 表格。
TABL 命令后的 * 表示退出代码块或函数时自动回收。-sps:列以连续的空字符间隔。选择单元颜色可
为*，表示取默认的颜色；只能选择一行时对行选择也有效。
参数: ■名称: 字符串，窗口实例名称应是唯一的，不能与其它控件名称或环境变量名称同名。默认类名
■形状: 位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■格式数据：表头. 各列TAB键间隔。每列『[#颜色[#背景色]][=|+]宽度[/间隔]:标题』。无则从数据确
定列数。宽度前*为左对齐(默认)，=为右对齐，+为居中。前1个对齐和间隔为头部。列颜色优先默认文
字颜色。下面增加列同此。
■数据：表格内容初始化数据.各列TAB键间隔。各行换行符间隔。
■状态: 数字。负号为灰色禁用。0x10不可见。0x40有边框，0x80无水平滚动条，0x100无垂直滚动条，
0x200无网格线。0x400带打勾器。0x800拖拉标题调整列顺序。0x2000无标题。0x4000禁止调整宽度。
0x10000只能选择(加亮)一行。0x40000可双击选单元。0x80000禁用行选择。0x100000勾选行着色。
0x200000/0x400000第一/都列可含图片。"*P:W宽H高S源宽V源高X源偏Y源纵偏|[?|]文件名[>S源宽V源
高X源偏Y源纵偏|[?|]文件名Chk]%Nla%文本"  ?关联[替代]勾/选 |高级方式 源宽/源高/源偏/源纵偏:
负号表示倍数0x800000/0x1000000单画横/竖线。0x4000000TAB切换。0x8000000选择图片。
注意选择和勾选是2套独立方案！
1> 单击行着色：0x10000
2> 双击选单元格着色，禁止行选择：0x40000＋0x80000＝0xC0000
3> 只用勾选但不着色,禁止行选择：0x80000＋0x400＝0x80400            //多行勾选
4> 只用勾选并着色,禁止行选择：0x100000＋0x80000＋0x400＝0x180400   //多行勾选
5> 无钩勾选并着色,禁止行选择：0x100000＋0x80000＝0x180000  并配合Check=XX;2 //选多行无钩
6> 自由着色：0x80000   //ENVI @名称.color=着色
示例: TABL TABL1,L42T5W194H125,50:C1%TAB%+50:C2%TAB%-50:C3,%MUI_LINE_DATA%
ENVI @TABL1.Sel=?.&Line,&Col
备注: ※TABL命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※可用"ENVI @名称.Enable=数值"来设置可用状态；0为不可用状态，1为可用状态。
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，1为可见。
※可用"ENVI @名称.Sel=行号[;值]"来选择某行。行号，列号从1开始(下同)。值0/1，默认1，0为去选择
，2为乒乓选择。
※可用"ENVI @名称.Sel=?[*]变量名"来获得当前选择行号。<=0没有选择。*返回全部选择行空格分隔。
※可用"ENVI @名称.Sel=?.[行变量名][;列变量名]"来获得当前鼠标下单元位置。<=0无效。
※可用"ENVI @名称.Sel=+行;列"来设置当前选择单元位置。<=0无效。等于鼠标双击。
※可用"ENVI @名称.Sel=?+[行变量名][;列变量名]"来获得当前选择单元位置。<=0无效。
※可用"ENVI @名称.Val=?*;[行数变量名][;列数变量名]"来获得当前行数和列数。
※可用"ENVI @名称.Val=?*.*;变量名"来获得全部数据。行间回车换行。
※可用"ENVI @名称.Val=?行号[.列号];变量名"来查询指定行/单元的内容。各列TAB键间隔(下同)。
※可用"ENVI @名称.Val=行号.列号;值"来设置指定单元的内容。
※可用"ENVI @名称.Val=[>]行号[*[*[*]]][#][.列号][/行高];值"来设置指定行的内容。间隔TABL开关
指定。行号0为最后开始新增行并填入内容。有列号从此列开始填入内容。行号后*为可以多行,**[*]按
需加行[格],#清除尾部多余,此时“.”可省。>为插入。
※可用"ENVI @名称.Val=-[*]行号[#行数]"来删除该行或几行。*为则删除到尾部。
※可用"ENVI @名称.Val=.-列号"来删除该列。
※可用"ENVI @名称.Val=+;[#颜色][#背景色][=|+]列宽度:列标题"来增加列。
※可用"ENVI @名称.Check=?[*]变量名"来获得当前勾选择行号。空无选择。*返回全部勾选行空格分隔。
※可用"ENVI @名称.Check=?行号;变量名"来查询行是否勾选。
※可用"ENVI @名称.Check=行号;勾选"来设定行是否已经勾选。 0：不勾选，1：勾选，2：乒乓勾选。
※可用"ENVI @名称.Enable=~?[*]变量名"来获得当前禁止行号。空无选择。*返回全部勾选行空格分隔。
※可用"ENVI @名称.Enable=~?行号;变量名"来查询行是否可用。
※可用"ENVI @名称.Enable=~行号;使能[-]"来设定行是否使能。0:禁止 1:使能 2:乒乓勾选 -禁止不选
※可用"ENVI @名称.Color=[行号].[列号];[颜色][;背景色]"来设定单元格/列/行/颜色。=?[行号].[列
号];变量名;变量名; 来查询,无则返空。单元格色优先行色,行色优先列色。颜色-1为清除颜色设置。
※可用"ENVI @名称.Color=列号;[颜色][;背景色][;字体大小;字体名]"来设定列颜色。
=?列号;[变量名][;变量名]来查；无则返空
※可用"ENVI @名称.Color=*行号;[颜色][;背景色][/行高][;字体大小;字体名]"来设定行色。高0:取消
=?*行号,颜色变量名,来查询,无则返空。字体大小为-则为清除字体。
※可用"ENVI @名称.UPos=?[@#][*行号][.列号];L;T;R;B"来查位置。 *:整行  @:ICO #:LABEL区
※可用"ENVI @名称.Percent=[*行号]|[行号.列号];[百分比][C|R|L|F|K][:背景色][:进度色][:文本色
[:文本]"      K:跳过打勾器
※如需要 Val=可扩为  "Val=*:[l分行符][c分列符]:"
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\BigTabl2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\BuildIcon.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST
- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnAdd
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SelDirFiles.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SelDirFiles,OnLButton,OnOK
- `示例\TABL_SCROLL_VISABLE.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,ShowX
- `示例\TABL_TEST_SCROLL_VISABLE_POPMENU.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinTEST,SCROLL,ContextMenu,PopMenuSet
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL多行.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\TABL多行_多列VAL-图片-关联-勾选图标.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnITEM1,OnT1
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\复件FINDFILES.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=FINDFILES,&FINDFILES_WIN,OnSize_WIN1,OnTimer1
- `示例\多行单元个选择.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnLButton,OnRemove
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\捕捉TABL滚动条鼠标左键.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=A
- `示例\滚动条滚动.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnEnd
- `示例\表格.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnB4,OnLButton,OnLButton2
- `示例\表格和EDIT内按回车键.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=A,CA,C1,C2
- `示例\表格选择单元格并记录.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,PUSHPOS,POPPOS,OneAdd
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
