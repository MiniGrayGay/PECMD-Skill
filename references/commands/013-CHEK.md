# CHEK

- Raw heading: `'CHEK'`
- Category: `gui-controls`
- Source lines: `448-469` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `CHEK`

## Help Text

```text
命令: 'CHEK'
格式: CHEK [-right -center -scale[:[H大小][[<sW;sH>]:图]片]] [*] <名称>,<形状>,[标题,事件,状态]
功能: 在窗口内建立一个复选框控件。
参数: <复选框名称>前的 * 表示退出代码块或函数时自动回收。
■复选框名称: 字符串，复选框的名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■复选框形状: 复选框位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■复选框标题: 复选框上的文字，用于描述复选框的功能或说明。
■复选框事件: 点击该复选框时执行的命令，必须是 PECMD 支持的有效命令。
■复选框状态: 数字，1或-1为钩选状态，0，2或-2为没有钩选，小于0为灰色不可用状态，±16不可见。
示例: CHEK Check1,L180T336W100H20,可写挂载,,1
备注: ※该命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※环境变量: %复选框名称% 为复选框标题，设置标题，可用 "ENVI @复选框名称=复选框标题" 来设置。
※可用"ENVI @复选框名称.Check=数值"来设置复选框钩选状态，0：不勾选，1：勾选，2：乒乓勾选。
※"ENVI @复选框名称.Enable=[#]数值"，0为禁用状态；1为可用状态(不响应)。#用于子线程
※可用"ENVI @复选框名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @控件名称.*del="来删除。  -scale:内部也缩放
```

## Related Examples

- `示例\IMAGE_Chek.WCS` - themes=gui-controls,flow-functions,variables-strings,messages-events-hotkeys; subs=WIN1
- `示例\PECMD列出进程.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnAuto,OnITEM1,OnITEM2
- `示例\PECMD进程管理器.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTable,DoKill,OnKey
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\没有键盘焦点.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnT1
- `示例\浏览图标.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标2.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\浏览图标3.WCS` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WIN1,OnClose,OnGroup,OnInit1
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\禁用标签1和2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,Page3,DOIT
- `示例\窗口托盘测试.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnClose,OnSize,OnHide
- `示例\设定背景色.WCS` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,OnTimer1
- `示例\进程管理器V2.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,Mouse_In,Mouse_Out,Status
