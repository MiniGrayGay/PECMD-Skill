# SPIN

- Raw heading: `'SPIN'`
- Category: `gui-controls`
- Source lines: `2975-2997` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SPIN`

## Help Text

```text
命令: 'SPIN'
格式: SPIN [-right] [-left] [*] <按钮名称>,<形状>[,值信息][,命令参数名][,命令][,状态]
功能: 在_SUB定义的窗口内建立一个上下键按钮。
参数: <按钮名称>前的 * 表示退出代码块或函数时自动回收。
■按钮名称: 字符串，按钮名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■形状: 按钮位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■值信息: [伙伴EDIT名][:起始值][:终到值][:初值] 。默认:0:100:0。EDIT名优先于自动结伴。
■事件: 点击该按钮时执行的命令，必须是 PECMD 支持的有效命令。
■命令参数名: [新值名][:按钮名][:旧值名] 。按钮名返回0/1 ，对应下按钮/上按钮。
■状态: 数字，负号为禁用状态。0x10不可见。0x20回绕。0x40水平。0x80自动结伴前一控件。
示例: SPIN SPIN2,L32T108W300H54,edit1:-10:10,&&pos:&&id:&&oldv, CALL OnSPIN1 %&pos% %&id%,0x40
备注: ※SPIN命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※要设置SPIN上的文本，可使用 "ENVI @SPIN名称=按钮文本" 来设置，参照 ENVI 命令的说明。
※"ENVI @SPIN名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @SPIN名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @SPIN名称.VAL=[当前值][:起始值][:终到值]"来设置值信息。
※可用"ENVI @SPIN名称.VAL=?[当前值名][:起始值名][:终到值名]"来查询值信息。
```

## Related Examples

- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SPIN_TEST.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN2,OnButton1,OnButton2
- `示例\抓图界面.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnBrow,OnDo
