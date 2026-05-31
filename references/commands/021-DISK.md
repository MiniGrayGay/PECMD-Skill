# DISK

- Raw heading: `'DISK'`
- Category: `disk-device-network`
- Source lines: `633-683` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DISK`

## Help Text

```text
命令: 'DISK'
格式: DISK [-check] [-skiptp:tp1;tp2] [-skippt:hd1:lpt1;hd1:lpt2] [-from:盘符[表]] [-cdrom]
[变量名],[硬盘号],[分区号],功能号,[U盘符[表]][,选项]
功能: 读取硬盘信息、卸载或分配盘符卷。
参数: ■变量名: 字符串，可以是盘符、以'\'开头的Windows系统目录名、字符串变量名或空值四种形式；
■硬盘号: 数值，以0为基数的硬盘序号，可省略；
■分区号: 数值，以1为基数的分区序号，可省略；
■功能号: 数值，省略为默认值0；
■U盘卷 : 字母或盘符表示，可省略。
示例: DISK ,,,1,U: 或 DISK ,,,2,U: 或 DISK uDisk,,, 或 DISK \Windows|\WinXP|\WinNT|\Windows7,,,1,U
DISK uAllPart,,1 或 DISK Part,0 或 DISK ,1,3 或 DISK E:,1,4,1 或 DISK Vol,0,2 或 DISK ,,,3,U
DISK -check -from:C-V ,,,1,?:,0x71 //整理已有盘符
1: DISK  ,,,功能号[,U盘符][,选项]
备注: ※"硬盘号"、"分区号"、"变量名"均为空值时，"功能号"不为空值。选项0x1位表示只整已有盘符的分区
，0x2位校验分区有效性,0x4跳过0xEE 0xEF的分区。0x10已有盘符隐藏分区也排序。0x20CDROM也排序
0x40限制盘符表。根据"功能号"以下几种情况分配硬盘盘符:
1.1: DISK  ,,,1或4[,U盘符][,选项]    //4默认含有0x4选项  U盘符=?则接着固定硬盘
DISK: 1、给所有可见分区按固定硬盘序号和分区序号重新分配盘符，见示例1；
1.2: DISK  ,,,2或22[,U盘符][,选项]   //22为第一主分区   U盘符=?则接着固定硬盘
2、先给各固定硬盘的第一(主)分区分配盘符再给各硬盘的其它分区分配盘符，见示例2
1.3: DISK  ,,,3,U盘卷
3、不调整固定硬盘(和移动硬盘)的盘符，只调整U盘盘符，见示例10；
2: DISK  变量名[,,,功能号][,U盘符]
※"硬盘号"、"分区号"均为空值，"变量名"非空值时，根据"变量名"以下两种形式执行相应的功能
2.1: DISK  变量名
1、"变量名"是字符串变量形式时，将本机的硬盘数赋值给指定的"变量名"，见示例3；
2.2: DISK  \系统目录名[,,,功能号][,U盘卷]
2、"变量名"是以'\'开头的系统目录名时，搜索并加载硬盘上的系统注册表，按硬盘盘符机制分配盘
符，若要搜索多种可能的系统目录名，它们之间可用'|'隔开(见示例4)；该 功能执行失败时，再根据
"功能号"的数值执行后续的分配盘符方案，后续的分配盘符方案，见示例1、示例2和示例10；
3: DISK 变量名,,分区号
※"硬盘号"为空值，"分区号"不为空值时，将本机硬盘的加载分区数赋值给指定的"变量名"，见示例5；
4: DISK  变量名,硬盘号
※"硬盘号"不为空值，"分区号"为空值时，将指定硬盘的加载分区数赋值给指定的"变量名"，见示例6；
5: DISK [变量名],硬盘号,分区号
※"硬盘号"不为空值，"分区号"也不为空值时，根据"变量名"的格式按以下三种情况处理：
5.1: DISK   ,硬盘号,分区号
1、"变量名"为空值时，则卸载该硬盘分区分配的盘符卷，见示例7；
5.2: DISK 盘符卷,硬盘号,分区号,[功能号]
2、"变量名"为盘符卷时(如 E: 或 E:\)，为硬盘分区分配指定的盘符卷，"功能号"省略或为0时，若为
隐藏分区则不分配盘符卷，"功能号"为非0时不管是否为隐藏分区均分配盘符卷，见示例8；
5.3: DISK 变量名,硬盘号,分区号
3、"变量名"不为空值，且不符合盘符形式时，将该分区的盘符赋值给指定的"变量名"，见示例9；
※"U盘卷"表示自动整理盘符时给USB Flash Disk(闪存盘)分配的起始盘符，省略表示不整理U盘盘符；
※整理盘符命令要放在PECMD.INI最前面。
```

## Related Examples

- `示例\BCDTOOL.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FreshLable,GETLeftList,GETLINE,GETNodeI
- `示例\CheckHybridMBR.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CheckHybridMBR
- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\GETALLMBR.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\getmbr.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\SMART硬盘信息.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=ReadSMARTAttributesInit,ReadSMARTAttributes
- `示例\SMART硬盘信息.wcs.LOG` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\TESTMBR.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\分页模拟演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,SHOW_R1,SHOW_R2,OnR1
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\物理磁盘列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\物理磁盘列表详细.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList
- `示例\物理磁盘列表详细_可过滤.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList,GetAllDisk
- `示例\磁盘分区信息.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
