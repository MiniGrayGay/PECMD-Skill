# FDRV

- Raw heading: `'FDRV'`
- Category: `files-registry-shortcuts`
- Source lines: `1126-1150` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `FDRV`

## Help Text

```text
命令: 'FDRV'
格式: FDRV <变量名><=>[文件目录名]
FDRV <变量名>=            //返回系统所有盘符，返回值是 C:|D:|E:|F:|.... 的形式。
FDRV <变量名>=*:          //返回系统所有盘符，返回值是 C: D: E: F: .... 的形式。
FDRV <变量名>=*           //返回系统所有盘符，返回值是 C D E F .... 的形式。
FDRV <变量名>=?           //返回系统所有DOS设备
FDRV -link? 返名,所有名,终极名=符号名           //返回链接对象
FDRV -vol [卷标名][,文件系统名][,序列号名][,最大文件名长度名][,标志名][,UUID名]=驱动器名
//返回卷标等 -ab为不搜索ＡＢ软盘。  -rsort为反序 。-idle为空闲盘符；-idlec除AB。
FDRV -setvol 驱动器名=卷标    //设置卷标
功能: 返回指定"文件目录名"所在的分区盘符(以":"结束，最后无"\")或系统所有盘符。
参数: ■变量名: 用于保存分区盘符的变量名称；
■文件名: 合法的文件目录名称(也可省略，省略时另有意义，见《备注》的解释。
示例: FDRV fDrive=C:\a 或 FDRV Drvs= 或 FDRV -vol V=\\?\Harddisk0Partition2 或 \\?\HarddiskVolume5
或\\?\ImDisk0\ 或\\?\Volume{cc0ac7c9-27c4-11e5-ba3b-806e6f6e6963}\ 或\\?\STORAGE#Volume#{cc0
ac7c0-27c4-11e5-ba3b-806e6f6e6963}#0000008481CD9800#{53f5630d-b6bf-11d0-94f2-00a0c91efb8b}\
备注: ※当文件名是相对路径时，返值结果是 PECMD.EXE 的工作目录或配置文件的工作目录所在的分区盘符；
※当省略"文件目录名"时返回系统所有盘符，返回值是 C:|D:|E:|F:|.... 的形式；
※示例1结果是"C:"，示例2结果是系统所有盘符的列表(注意这个列表不是固定的，会随时发生变化)。
```

## Related Examples

- `示例\DISK定C的用法.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\FindCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FINDCDROM
- `示例\FindCDROMPhy.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FindCDROMPhy
- `示例\FindDiskCDROM.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=FindDiskCDROM
- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\GetBootDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\GetPtDev.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=_INITVAR,InitializeObjectAttributes,GetSymbolic,GetMnts
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\PETOOLS_LINK.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=PETOOLS_LINK,PETOOLS_LINK1,MAKE_LINK,merge
- `示例\SeTemp.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=Setemp
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\多线程优化的ManulSetLoadMode.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CancelButt,ManulSetLoadMode,CheckMode
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\物理磁盘列表详细.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList
- `示例\物理磁盘列表详细_可过滤.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList,GetAllDisk
- `示例\磁盘符列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\禁用金山独霸服务.系统根目录下.wcs` - themes=flow-functions,variables-strings,process-dll,disk-partition; subs=FIX
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\解答集\ListDrvVol.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=ListDrvVol
- `示例\选择虚存磁盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WIN1,OnTmSetPE,SetPE,OnTable
