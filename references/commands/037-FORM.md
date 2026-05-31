# FORM

- Raw heading: `'FORM'`
- Category: `files-registry-shortcuts`
- Source lines: `1279-1302` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FORM`

## Help Text

```text
命令: 'FORM'
格式: FORM [-raw] [-x] <[变量名][,BUSNAME]>=<*|[\\.\]卷名称|设备名>
FORM <-free|-userfree|-userall>  变量名=<卷名称|目录>
功能: 返回指定分区盘符的介质类型。※-raw:不区分USB（避免软盘）。-x:详细可区别软盘(2=1.44M)
参数: ■变量名: 用于保存指定盘符介质类型的变量名称。BUSNAME保存总线类型，弥补介质类型信息不足。
■卷名称: 系统存在的合法盘符、文件目录名。为*则返回盘符列表
■设备名: \\.\PhysicalDrive0之类，此时返回媒体类型和总线类型
■-free:全部剩余空间（字节），-userfree:当前用户可用剩余空间，-userall: 当前用户总空间
FORM├──┼──────────────────────────────────────────────┨
示例: FORM DriveType=F: 或 FORM DriveType=C:\Windows 或 FORM DriveType=%CurDir%
备注: ※卷名称可以引用环境变量，如示例3；
※命令的返回值为以下字符串: DRIVE_UNKNOWN、DRIVE_NO_ROOT_DIR、DRIVE_REMOVABLE、DRIVE_FIXED、
FUNCTION_ERROR、DRIVE_REMOTE、DRIVE_CDROM、DRIVE_CDROMUSB、DRIVE_RAMDISK、DRIVE_USBFLASH、
DRIVE_USBDISK、或数字（其它）。
※本命令配合 FDRV 命令可以列出系统所有盘符卷的介质类型，参照 FDRV 命令的说明。
总线类型 BusTypeUnknown=0,BusTypeScsi=1,BusTypeAtapi,BusTypeAta,BusType1394,BusTypeSsa,
BusTypeFibre,BusTypeUsb,BusTypeRAID,BusTypeiScsi,BusTypeSas,BusTypeSata,BusTypeSd,
BusTypeMmc,BusTypeVirtual,BusTypeFileBackedVirtual,BusTypeSpaces,BusTypeNvme,BusTypeSCM,
BusTypeUfs,BusTypeMax,BusTypeMaxReserved=0x7F ,<0出错
```

## Related Examples

- `示例\FindCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FINDCDROM
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\LIST_UDISK.wcs` - themes=flow-functions,variables-strings,messages-events-hotkeys,tables-lists
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
