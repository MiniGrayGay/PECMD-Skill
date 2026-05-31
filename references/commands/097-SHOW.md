# SHOW

- Raw heading: `'SHOW'`
- Category: `disk-device-network`
- Source lines: `2802-2832` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SHOW`

## Help Text

```text
命令: 'SHOW'
格式: SHOW [=1] [-SKIP=类型] [-check] [-skiptp:tp1;tp2] [-skippt:hd1:lpt1;hd1:lpt2]
[-from:盘符[表]]  [*&-]  [磁盘分区],[U盘符[表]],[等待时间],[起始盘符[表]]
功能: 显示系统存在的移动硬盘、固定硬盘的隐藏分区或沒有加载的分区，并给这些分区分配盘符。
参数: ■&表示局部模式，其它进程很可能看不到。加载时*为持久加载；卸载时*为全部卸载，否则为最近的加
载。-为卸载。=1 为如果已经加载，就不加载。-check:无有效系统则不加载。
■磁盘分区: 由 [硬盘号或标识符:分区号或标识符#分区号] 组成，"硬盘号"与"标识符"只取其一。
◆硬盘号: 用数值表示，小于"0"表示所有的硬盘、U盘和移动硬盘，"0"表示"hd0"，"1"表
示"hd1"，"2"表示"hd2"，"3"表示"hd3"，依次类推；
◆标识符: 用"F"或"U"表示，"F"表示固定硬盘，"U"表示U盘或USB移动硬盘；
◆分区(逻辑)号: 用数值表示，小于"0"表示全部还没有盘符的分区，"0"表示全部还没有盘
符的可见分区，"1"表示第1分区，"2"表示第2分区，"3"表示第3分区，依
次类推；为空或-则删除。#后的为物理分区号。1-4为主分区，5－N 为逻
辑分区。
■盘符字母: 用字母"A～Z"表示，省略"盘符字母"或设置盘符不合理时自动分配盘符。
可以是汉字。 汉字可以解决盘符不足，同时很私密(不能被列表)，按需加载、卸载。
■等待时间: 数字，表示为设备就绪等待若干时间(毫秒)后才执行分配盘符的功能。
示例: SHOW 0:1,H 或 SHOW U:1,U 或 SHOW F:0 或 SHOW U:0,,3000 或 SHOW U:-1 或 SHOW 0:-1 或 SHOW
SHOW 0#1,H 或 SHOW 0:1 或 SHOW 0#1 或 SHOW - 0:1 或 SHOW - 0#1
备注: ※某些型号的机子在系统启动后已经可以识别移动硬盘，但没有为移动硬盘指派盘符，可以通过 SHOW 命
令的"U"标识符为移动硬盘分配盘符，示例2表示给"移动硬盘的第1分区"指派为盘符"U:"；
※示例1表示"硬盘0分区1"指派为盘符"H:"，示例3表示自动为"固定硬盘的所有可见分区"指派盘符；
※通常"等待时间"可以省略，"等待时间"是驻留内存的PECMD在检测到移动硬盘插入时内部使用的变量；
※省略所有参数的SHOW命令不会主动载入隐藏分区，要载入隐藏分区，"分区号"必须设置为数值"-1"；
※删除盘符可用SHOW或SUBJ命令，可载入隐藏分区的外置程序并保持原分区隐藏属性。
```

## Related Examples

- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GET_DRV_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GET_DRV_TP,LOAD_BY_TP
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\恢复性卸载.WCS` - themes=flow-functions,variables-strings,disk-partition; subs=UMOUNTS2
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\解答集\_SUB内延时.wcs` - themes=gui-controls,flow-functions,variables-strings,disk-partition; subs=__,WIN1
