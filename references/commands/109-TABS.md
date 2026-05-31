# TABS

- Raw heading: `'TABS'`
- Category: `gui-controls`
- Source lines: `3130-3155` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `TABS`

## Help Text

```text
命令: 'TABS'
格式: TABS   [*] 名称,<形状>,属性页集合,[状态]
功能: 属性表。
参数: 名称前的 * 表示退出代码块或函数时自动回收。
■名称: 字符串，名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■形状: 按钮位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■属性页集合: 页1类名[:页1名称][:页1标题][:页1提示];页2类名[:页2名称][:页2标题]:[页2提示];..
.。类名就是_SUB定义的窗口，支持变量。页名称用于操作的实际名称，默认为其类名。子界面页名称
前加适当数量-，表示直接提升子界面PE变量相应级别。
■状态: 数字，负号为灰色不可用状态按钮、0x10不可见、4多行、0x20宽模式、0x40有边框、0x80竖排
THICKFRAME=0x40000  DLGFRAME=0x400000 BORDER=0x800000
示例: TABS TABS1,L32T108W300H54,Page1:P1:title1:tip1;Page2:P2:title1:tip1
备注: ※TABS命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※要设置属性页上的文本："ENVI @名称.Tilte序号=文本" ，序号从1开始。
※可用"ENVI @名称.Enable=数值"来设置可用状态；0为不可用状态，非0为可用状态。
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @名称.Select=序号"来设置选择页；>=1。  %&名称.Select%   %&名称.Tilte序号%
※设置属性页上提示："ENVI @名称.Tip序号=文本" 。%&名称.Tip序号%
※窗口实例中this指代当前实际的窗口实例，-指代父级窗口实例，不同级别用:分隔.
如：ENVI @this:P1:ITEM1.Enable=1
```

## Related Examples

- `示例\DEBUG测试\TABLX86背景变灰的问题.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINW,Page1
- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\TABL在TABS中查询1.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询1同名.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询2.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABL在TABS中查询3.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,MH2012,CHCOLOR
- `示例\TABS_标签切换2.txt` - themes=gui-controls,tables-lists
- `示例\TABS_标签切换2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS_标签切换2另.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,WIN3,OnLButton_TABS1
- `示例\TABS属性页表.画中画.窗口类实例_TEST.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\TABS模拟.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,MH2012,OnNotiFy,OnNotiFyTABS1
- `示例\子窗口主窗口1改正.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,Page3,WIN3
- `示例\按钮提示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN3,DisplayGfile
- `示例\杀死祖母.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=S,page1,测试
- `示例\禁用标签1和2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,Page3,DOIT
- `示例\设置查询子界面4种方法.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page0,Page1,Page2,Page3
