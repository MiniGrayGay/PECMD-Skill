# SUBJ

- Raw heading: `'SUBJ'`
- Category: `other`
- Source lines: `3019-3035` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `SUBJ`

## Help Text

```text
命令: 'SUBJ'
格式: SUBJ [-BD[-]] [*&-]<虚拟驱动器>,[指派给虚拟驱动器的路径|?返回名]
功能: 将路径与驱动器号关联，相当于CMD的 SUBST 命令。  -BD[-]通知盘符增加/除去
SUBJ: 参数 ■&为局部模式，其它进程很可能看不到。加载时*为持久加载；卸载时*为全部卸载，否则为最近的加载
■如果省略"指派给虚拟驱动器的路径"或带-，则删除指定的虚拟驱动器。虚拟驱动器可以中文。
路径可以是物理设备，如\Device\HarddiskVolume7 \\.\CDROM0~N  \\.\TYPE0~N
\\?\Volume{6467fdff-fe6d-11d5-8ba2-0000e232d2e9}\。
一个盘符可以连续加载不同位置，看到的是最后的。不带*卸载将看到相反的过程。带-卸载为卸载后面
指定目标。 汉字可以解决盘符不足，同时很私密，按需加载、卸载。一个设备可以多次加载。
示例: SUBJ B:,D:\My 或 SUBJ *毛:,\Device\HarddiskVolume7 或SUBJ *毛:,\Device\Harddisk0\Partition1
备注: ※虚拟时，虚拟驱动器须是不存在的；删除虚拟驱动器时，盘符必须准确，否则可能会删除物理驱动器。
```

## Related Examples

- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\ORDERUSB.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FREEUSB,ORDER_DRIVE
- `示例\SwapDrv.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SwapDrv,GetDev
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
