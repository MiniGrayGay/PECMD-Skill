# SWIN

- Raw heading: `'SWIN'`
- Category: `gui-controls`
- Source lines: `3036-3060` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SWIN`

## Help Text

```text
命令: 'SWIN'
格式: SWIN   [*] [画框名]:类名:[名称],<形状>,[内部位置][,状态]     //画中画
SWIN   [*] -:类名:[名称],<形状>,,[状态]
SWIN  -sub[:-#LxTyWwHh]] [类名]:[名称][,][命令行参数]          //外置子窗口 -有标题 #有边框
功能: 属性表。
SWIN 命令后的 * 表示退出代码块或函数时自动回收。
■画框名: 画框的名字
参数: ■类名: 就是 _SUB定义的窗口。将据此生成一个具体的窗口实例
■名称: 字符串，窗口实例名称应是唯一的，不能与其它控件名称或环境变量名称同名。默认类名前加适
当数量-，表示直接提升子界面PE变量相应级别。
■形状: 位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■内部位置: 在画框中的位置，格式为<L左T上>，左上均为数值。 默认0
■状态: 数字，负号为灰色不可用。0x10不可见 0x40有边框 0x80/0x100水平/垂直滚动条 0x200标题
示例: SWIN -:Page1,L42T5W194H125 或  SWIN Swin1:Page1,L42T5W194H125,,0x1C0
备注: ※SWIN命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※可用"ENVI @名称.Enable=数值"来设置可用状态；0为不可用状态，1为可用状态。
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，1为可见。
※窗口实例中this指代当前实际的窗口实例，-指代父级窗口实例，不同级别用:分隔.
如：ENVI @this:Page1:ITEM.Enable=1
```

## Related Examples

- `示例\DEBUG测试\子窗口控件关闭卡死.检测.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Page1,Page2,WIN3
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SWIN.测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,Page1,Page2,WIN3
- `示例\SWIN_dpi.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1,GetDpiPercent
- `示例\swinbar-color.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1
- `示例\SWIN改变大小响应滚动条.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page11,OnItem1,OnItem3
- `示例\SWIN穿透操作.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=MAIN,Page1
- `示例\外置子窗口演示.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,WIN2
- `示例\控件上AltMove2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Windows1,WinIn,ForAltMove,RegAltMove1
