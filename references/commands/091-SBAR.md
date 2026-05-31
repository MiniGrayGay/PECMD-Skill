# SBAR

- Raw heading: `'SBAR'`
- Category: `gui-controls`
- Source lines: `2693-2713` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SBAR`

## Help Text

```text
命令: 'SBAR'
格式: SBAR [-left -right -color:杆色:块色:[*]绑定者] [*] 名称,形状[,值信息,命令,状态]
功能: 在_SUB定义的窗口内建立一个滚动条。
参数: <按钮名称>前的 * 表示退出代码块或函数时自动回收。
■滑块名称: 字符串，按钮名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■形状: 按钮位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■值信息: [起始值][:终到值][:初值][:页大小] 。默认:0:100:0。
■事件: 点击该按钮时执行的命令，必须是 PECMD 支持的有效命令。
■状态: 数字，负号为禁用状态。0x10不可见。0x40水平
示例: SBAR SBAR1,L32T108W300H54,0:100:50:20,CALL OnSBAR1 %SBAR1%,0x40
备注: ※本命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※"ENVI @名称.Enable=[#]数值"，0为禁用状态；1为可用状态。#用于子线程
※可用"ENVI @名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @名称.VAL=[当前值][:起始值][:终到值][:页大小]"来设置值信息。
※可用"ENVI @名称.VAL=?[当前值名][:起始值名][:终到值名][:页大小名]"来查询值信息。
```

## Related Examples

- `示例\SBAR-Test.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Win1,OnScroll,OnQ,OnTEST
- `示例\swinbar-color.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Page1,Win1
