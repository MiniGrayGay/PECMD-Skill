# TREE

- Raw heading: `'TREE'`
- Category: `gui-controls`
- Source lines: `3261-3300` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TREE`

## Help Text

```text
命令: 'TREE'
格式: TREE [-font:字体大小[:字体名及修饰][:字体高:字体宽:节点高]]  [-color:[背景色][#文字色] [*]
[名称],<形状>[,图片数据][,数据][,状态]
功能: 树表。
TREE 命令后的 * 表示退出代码块或函数时自动回收。
参数: ■名称: 字符串，窗口实例名称应是唯一的，不能与其它控件名称或环境变量名称同名。默认类名
■形状: 位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■图片数据：表头. [:图标宽:图标高]图标1%TAB%图标2...
■数据：节点复表。<图标索引:选择图标索引>文本。0x09分隔节点，0x0b开始子节点0x0c结束
■状态: 数字。负号为灰色禁用。1:HASBUTTONS  2:HASLINES 4:LINESATROOT 8:EDITLABELS
0x10:DISABLEDRAGDROP 0x20:SHOWSELALWAYS   0x40:RTLREADING  0x80:NOTOOLTIPS
0x100:CHECKBOXES 0x4200:TRACKSELECT 0x400:SINGLEEXPAND 0x800:INFOTIP 0x1000:FULLROWSELECT
0x2000:NOSCROLL 0x4000:NONEVENHEIGHT 0x8000:NOHSCROLL 0x1000000:可见
示例: TREE TREE1,L42T5W194H125,#1%TAB%#2%TAB%#3,%MUI_NODE_DATA%
ENVI @TREE1.Sel=1.1,1
备注: ※TABL命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※可用"ENVI @名称.Enable=数值"来设置可用状态；0为不可用状态，1为可用状态。
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，1为可见。
※可用"ENVI @名称.Sel=节点链[;[*~#]值]"来返回选择节点链。*可多选 ~显示出来 #焦点 0/1/2(乒乓)
※可用"ENVI @名称.Sel=?[.][@*]变量名[;位置名]"来返回选择节点链。号从1开始(下同)。@句柄 *可以
多个。.[x.y]:查询鼠标(x.y)处的节点(及位置名)
※可用"ENVI @名称.hID=[~]节点链|*hID;变量名"来返回选择节点链的句柄或反过来。 ~不带*
※可用"ENVI @名称.Val=?*[+$][节点];节点数变量名"来获得当前节点数。+:子节点 $不含孩子
※可用"ENVI @名称.Val=?**[+$][节点];变量名"来获得全部节点数据  +:子节点 $不含孩子
※可用"ENVI @名称.Val=?[节点];变量名"来查询指定节点元的内容
※可用"ENVI @名称.Val=[>+][节点][*[*]$][#];值"来设置指定行的内容。
*为可以多个,**按需加节点,#清除尾部。>为(前)插入,+为后加
※可用"ENVI @名称.Val=-[*]节点[#个数]"来删除该点或几点。*删除到顶尾。
※可用"ENVI @名称.Check=?[*][节点@;][@]变量名"来获得勾选节点。无则空。*全部,空格分隔 @句柄
※可用"ENVI @名称.Check=节点;勾选"来设定节点勾选。 0:不勾选，1:勾选，2:乒乓
※可用"ENVI @名称.Enable=~?[*][节点@;][@]变量名"来获得变灰节点。无则空。*全部,空格分隔 @句柄
※可用"ENVI @名称.Enable=~节点;值"来设是否变灰。 0:灰 1:正常 2:乒乓
※可用"ENVI @名称.UPos=?[#]节点;L;T;R;B"来查位置。   #:LABEL区
※可用"ENVI @名称.Expand=[?]节点;变量名|值"来[获得]设置展开。1:收缩，2:展开，3:乒乓
```
