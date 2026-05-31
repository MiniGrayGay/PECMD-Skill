# MOUN

- Raw heading: `'MOUN'`
- Category: `disk-device-network`
- Source lines: `2072-2159` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `MOUN`

## Help Text

```text
命令: 'MOUN'
格式: MOUN[-svr] [-u] [!][Wim路径],<Mount目标目录>,[映像ID],[Wim临时目录]  //-u:支持按WIM名卸载
格式: MOUN -query 变量名[=rw][,Mount目标目录][,Wim路径]
格式: MOUN-udm  【sync】 [-ud|-uh|-muh[g]] [-u+] [-udfs] [-udm-] [-w] [-m] [-mall] [-mhide[1]]
[-findboot[Only][: 返名2]] [-CurDrv[R][+]] [-onlys] [-ud[m]id: UDx编号] [-udmask: 掩码]
[-udimg: 文件] [-check[-]] [-ret: 返名] [-mh: <efi|auto|1-4>] [-mw[-]] [-mnorhide]
[-opt[s]: imdisk参数] [-CheckFile: 标志文件]      设备名 [盘符表]
MOUN-udm  upud  -ret: &&V  -udmask: 属性  设备名  UD文件名 偏移(字节) 长度(字节,可>4G)
MOUN-udm  listudm -ret: 返名 [-norm[-]] [-udfs [-udmask: 掩码]] [-u+[pre]] [-vhd]
设备名 [UD通配符]
MOUN-udm  listud  -ret: 返名 [-udmask: flag掩码] 设备名 [多个通配符]  //返回详细UD文件列表
MOUN-udm  findboot -ret: 返名   //查找启动设备,返回:磁盘号 UDM号 类型 原始信息
MOUN-udm  findudm [-img] [-norm] -ret: 返名 盘符 //查找对应的UDM,返回:磁盘号 UDM号 盘符 类型
MOUN-udm  setboot -ret: 返名 启动菜单 [<UDM盘符|磁盘号>[#udm号]] [类型] [自动加载盘符]
MOUN-udm  ud2fs [-efi] 设备名 [bClr=1] [bMkNew=1] [FS=FAT] [sz1:sz2...[:*]]   //UD扩展区转FS
MOUN-udm  mapsub [-check] [-CheckFile[+]:Fn] [-tag[+]:Fn] [-ret:返名] [-r] 文件名 盘符
//只读UDm盘的文件可写加载
MOUN-vhd  [-c[x] -d -u -r -s:扇区大小] VHD路径,[Mount目标目录|大小|父VHD],[ID],[返回名][,PE
//变量] -c[x]创建VHDX] -r只读 -d动态 PE变量:私有加载，超出变量范围或终止自卸 -iso:ISO
MOUN-vhd -query [-r] VHD路径,收发区PE名[,返回字节数名][,命令]//GET_VIRTUAL_DISK_INFO 8B命令
MOUN-udm  OnlyApp [-noauto] //检测并执行一键恢复等单一程序
MOUN-udm  SetOnlyApp <[-reboot] [-desc:注释] -udm:磁盘号 -bioscmd:bios启动命令"
"-eficmd:efi启动命令"-efimenu:EFI菜单 -biosmenu:BIOS菜单]|启动菜单> 类型 功能 APP AppDsk
AppPt  bShutdown   OpDisk OpPt  pt_sn SrcDsk SrcPt SrcPath [WimName FSType  FSLable PBR
BootDsk  BootPt  grldr WimZx0 HvDesc]
MOUN-udm  setbootcfg 启动菜单 "值"  ["标签头"]
MOUN-udm  getbootcfg [-x[+|a]] 返回名 标签头      //-x[+|a]可[仅|全部]用动态配置
MOUN-udm  Server [-FreshDriver[+|Only] -quit|-tips- -qfree[a|-] -safe -replace]  //UDM自挂器
功能: 将WIM文件中的某个映像挂载到指定的目录中或卸下已经挂载上的映像文件。
参数: ■Wim文件名       : Microsoft Windows Imaging Format (WIM) 映像格式的文件。
■Mount目标目录   : 将WIM映像挂载到的目录。
■Wim文件的映像ID : WIM文件中的映像ID，用数值表示。只读挂载映像时，映像ID为 1 时可省略。
■Wim临时目录 : 当设置WimFltr临时工作目录时表示RW方式挂载，这个目录建议设置到硬盘。*为系统
临时目录
■-query 查询模式  变量名：返回结果    -u为卸载   MOUN-svr:非PE注销后WIM还有效
■=rw： 只返回RW标志(1/0)
■Mount目标目录： 查询的目录。无则全部（多行串）。
■-dll WIMDLL路径:
■-onlys:忽略分区表只软加载。-mhide:加载windows不认的分区。-mall:加载全部UDM分区  -m可多次
-ud或-u:软卸载 -uh:卸载分区表的盘符  -muh:先-uh再加载,智能(g强制)卸载软光盘 -u+支持U+
-cleartmp[only]:清除EFI临时分区项 -udfs支持UD  -udm listudm  -ret 返名 设备名为列出UDm分区
-udm sync  "盘符列表"  //刷新数据到存储体  -udm-:不操作UDM  掩码可为*  -mh:分区表法
-udimg: 可多次 flag掩码：0x20000:UD扩展区 0x40000仅UD扩展区 0x80000:检查UD扩展区
-mhide1: 配合 -u+ -udfs "无-udm-" 才有效  -ainf:分区表缓冲变量名 -nbrd[-]:不广播[广播]盘符
-opt[s]:可用多次  -opts:会脱引号   【-tag: 标志文件名】(可多次)。没有标志文件则不挂。
-ainf: varname: 分区表缓存区，加速。 -mnorhide:普通隐藏分区也加载
-nbrd: 不广播分区加载，加速。
-opt: 1个参数 -opts: "多个参数",可以多次。
-CheckFile: 标志文件,可以多次。有其中一个标志文件才挂载、列出。
-CheckFile+: 标志文件,可以多次。全部标志文件都存在才挂载、列出。
-CheckVol[R]: 卷标,可以多次。匹配一个才挂载、列出。 R则为正则表达式
-CheckUuid[R]: UUID,可以多次。匹配一个才挂载、列出。 R则为正则表达式
-CheckPtType: 类型,可以多次。匹配一个才挂载、列出。
-tag: 标志文件,可以多次。有其中一个标志文件才挂载。
-tag+: 标志文件,可以多次。全部标志文件都存在才挂载。
-check[-]: 只挂载有效文件系统[禁止]
-udmid: pt#物理分区号 软挂载分区默认只读
-udmdev:"类型标识:设备标识:UDM号": 指定挂载启动设备和UDM，否则不挂。类型标识为devid则后面
为磁盘devid；类型标识为devsg则后面为磁盘签名  -check:不挂载无效文件系统
类型(setboot、findboot、findudm功能): udm ud u+ pt(普通分区)   udm号可为分区号/ud文件
-vhd: 校正VHD分区
示例: MOUN %CurDrv%\外置程序\PROGRAMS.WIM,%ProgramFiles%,1  MOUN -udfs -udm- \\.\PhysicalDrive1 R-
MOUN -query RW=rw,D:\Y 或 MOUN -query MSG1,D:\Y 或 MOUN -query ALL
MOUN-udm  -mhide \\.\PhysicalDrive* R- 或MOUN-udm  -u \\.\PhysicalDrive1 或MOUN-udm  -u "" R
MOUN-udfs  -udm- -mall -udimg: *.img -udimg: *.iso  -udmask: 0xA0001 \\.\PhysicalDrive1 R-
MOUN-udfs  -udm- -udmask: 0x60000 \\.\PhysicalDrive1 R-    //仅UD扩展区
MOUN-udm   -mall -mhide1  \\.\PhysicalDrive%&hd%  R-    //仅UDm
MOUN-udm   -udm- -u+ -mall -mhide1  \\.\PhysicalDrive%&hd%  R-    //仅U+
MOUN-udm   -udm- -mall -mhide1  -udfs  -udimg: EFI*.IMG \\.\PhysicalDrive1 R- //仅UD
MOUN-vhd  -c D:\A3.VHD,20M      MOUN -vhd  D:\A3.VHD,B:
MOUN-udm SetOnlyApp -reboot -udm:1 "-bioscmd:chainloader /WAIPE/PEXPWIM.BIN"
"-eficmd:chainloader /EFI/boot/boot${arch0}.efi" "-desc:你好" -biosmenu:/WAIPE/PEW
-efimenu:/EFI/microsoft/boot/bcd  GHO 1  ?:\ZhiMaKaiMen_ZDHuiFu.NTR
备注: ※文件目录名支持环境变量解释；使用 FBWF 命令时，FBWF 命令须在 MOUN 命令后。
※路径以"\"开始,则搜索所有盘符和分区(含隐藏分区)指定目录的文件，如: MOUN \MyPE\OP.WIM,%PF%,1
※前导"!"表示成功挂载隐藏分区中的WIM后，给隐藏分区分配盘符，如: MOUN !\MyPE\OP.WIM,%PF%,1
※省略Wim路径为卸下映像，映像ID为非0表示卸载映像时保存修改内容，为0表示不保存修改内容。
※完整查询结果 ID FLAG "WIM文件"  "加载目录" , FLAG中 0x100位为RW。
※Mount目标目录自动创建，加载只读文件自动转为只读方式。
※内置IMDISK需要cabinet.DLL。
※自动加载盘符可放在HKLM\SOFTWARE\PELOGON\USRCFG\AutoUDmMount.DriverTo,PECMD.INI开始可设
```

## Related Examples

- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\ISO加载卸载.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\UD支持.wcs` - themes=variables-strings,process-dll,disk-partition
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\VHD_ISO私有加载.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FA,FB,FC
- `示例\VHD_Query.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WIM查询.wcs` - themes=disk-partition,messages-events-hotkeys
