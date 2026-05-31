# LIST

- Raw heading: `'LIST'`
- Category: `gui-controls`
- Source lines: `1755-1795` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LIST`

## Help Text

```text
命令: 'LIST'
格式: LIST [-h] [*] <下拉列表框名称>,<形状>,<列表框内容>,[列表框事件],[初始选中的条目],[状态]
功能: 在_SUB定义的窗口内建立一个下拉列表框。 ★注意：-h：H高度值限定可下拉的高度★
<下拉列表框名称>前的 * 表示退出代码块或函数时自动回收。
参数: ■下拉列表框名称: 字符串，下拉列表框名称应是唯一的，不能与其它控件名称或环境变量名称同名。
■下拉列表框形状: 下拉列表框形状位置和大小，格式为<L左T上W宽H高>，左上宽高均为数值。
■下拉列表框内容: 下拉列表框内可供选择的条目，条目与条目之间用字符"|"隔开。
■下拉列表框事件: 下拉列表框内被选择条目发生变化时执行的命令，必须是 PECMD 支持的有效命令。
■默认选中的条目: 初始化下拉列表框设置被选中的条目。
■状态: 数字，负号为灰色禁用。0x4可编辑列表，0x200简单列表。0x10不可见。0x100自动垂直滚动条
。0x400自动排序。0x800大写。0x1000小写。0x2000编辑不触发命令。0x4000可拖入文件。
0x10000设置不触发命令  鼠标移动WM_COMMAND:CBN_HOVER=0x7001,lp=id   0x7002,lp=ListHwnd
0x20004只读可编辑列表 0x40000/0x80000左/上对齐 0x100000指定宽度 -vcenter:参考高度 垂直居中
LIST: 示例 LIST List1,L200T360W128H232,EXPLORER|XPLORER2|CMD,ENVI @Label1=%List1%,EXPLORER
备注: ※LIST命令一般位于_SUB命令和_END命令之间，参照_SUB、CALL命令说明。
※可用 "ENVI @下拉列表框名称=[+|-|:]条目内容或条目列表" 来修改下拉列表框的条目。
前导符"+"表示向下拉列表框增加条目，格式为 "ENVI @下拉列表框名称=+新增加或选择的条目"
前导符"-"表示删除下拉列表框指定的条目，格式为 "ENVI @下拉列表框名称=-被删除的条目"
前导符":"表示选定下拉列表框指定的条目，格式为 "ENVI @下拉列表框名称=:被选定的条目"
无前导符表示初始化下拉列表框所有的条目，格式为 "ENVI @下拉列表框名称=条目1|条目2|条目3..."
实际只有"条目1"有效,且为新增加或选择的条目；=+也是如此。
所以下拉列表框的条目内容中的第一个字符不能是 "+" "-" ":";可用变量传入。
※ENVI @下拉列表框名称.ADDSEL=新增加或选择的条目
※ENVI @下拉列表框名称.DEL=被删除的条目
※ENVI @下拉列表框名称.SEL=被选定的条目
※ENVI @下拉列表框名称.VAL=重置多个新增加的条目  //|分隔 ；原来的被清除
※ENVI @下拉列表框名称.ADD1=多个新增加的条目     //|分隔
※ENVI @下拉列表框名称.ADD=多个新增加的条目      //多行串
※ENVI @下拉列表框名称.QUERY=行号;变量名         //省略行数，返回全部内容，多行串
※可用"ENVI @下拉列表框名称.Enable=数值"来设置下拉列表框可用状态；0为禁用状态非0为可用状态。
※变量 %下拉列表框名称% 为下拉列表框被选中的条目(字符串)。
※变量 %下拉列表框名称.isel% 为选择序号(从1开始)
※ENVI @下拉列表框名称.isel=被选定的条目序号
※可用"ENVI @下拉列表框名称.Visible=数值"来设置可见状态；0为不可见，非0为可见。
※可用"ENVI @控件名称.*del="来删除。
```

## Related Examples

- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\FindActive.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FIndActive
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPhyPt.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetPhyPt
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\ISO加载卸载.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\LIST_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LIST_PART_TP
- `示例\LIST_TEST_INPUT.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=windows1
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\LIST子窗口数据.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=MAIN,Page1
- `示例\LIST的isel用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\List直接设置.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MAINw,change
- `示例\LIST移动鼠标通知演示.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,ONT1
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\sort.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SORTTABL
- `示例\SwapDrv.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SwapDrv,GetDev
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\Wifi测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,WiFiConnect,WiFiQuery
- `示例\X.LOG` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\列出磁盘并自动刷新.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CZXZ,OnNewDrive
- `示例\备份恢复分区.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\多线程.界面长时间初始化.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOWFIRST,OnTimer1,OnMsg1,FINDFILE
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\子窗口主窗口1改正.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page1,Page2,Page3,WIN3
- `示例\定时提醒.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=定时提醒,WINMODIFY,读取配置,DATETIME
- `示例\定时提醒旧版.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=InitVarLine,GetCmdID,GetTimerID,InitVar
- `示例\实时调试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\拷贝测速.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=COPYTIME,OnCOPY
- `示例\格式化分区信息.wcs` - themes=gui-controls,tables-lists,variables-strings,disk-partition
- `示例\物理磁盘列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\物理磁盘列表详细.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList
- `示例\物理磁盘列表详细_可过滤.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList,GetAllDisk
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\磁盘分区信息.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\磁盘符列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\解答集\怎么获取tasklist_nh取得的程序名.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\设置查询子界面4种方法.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=Page0,Page1,Page2,Page3
- `示例\超长List.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
- `示例\限高List.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN3
- `示例\隐藏分区的算法.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=HIDEPART,HIDEPART_GUI,HIDEPART_MSG
