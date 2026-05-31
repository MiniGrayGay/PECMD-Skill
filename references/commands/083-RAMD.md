# RAMD

- Raw heading: `'RAMD'`
- Category: `disk-device-network`
- Source lines: `2519-2555` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `RAMD`

## Help Text

```text
命令: 'RAMD'
格式: RAMD [P可用内存百分数] [L最小值] [H最大值] [F剩余值]                           <===旧格式
RAMD <驱动名称>[,磁盘大小][,磁盘格式][,盘符字母][,磁盘卷标][,压缩标志][,选项]  <===新格式
RAMD ImDisk*[变量名][*[偏移]*大小*[控制]*设备] [--[f]ins [-rmeu-]] -a -t 类型 -m 加载点 [-n]
[-o op1[,op2...]] [-f|-F 源文件设备名] [-s 大小] [-b 偏移] [-v 分区号] [-S 扇区大小]
[-u ImDisk编号] [-x 1磁道扇区数] [-y 1柱面磁道数] [-p "format程序参数"]
RAMD ImDisk*[变量名]  -e [-s 大小] [-o opt1[,opt2 ...]] [-u ImDisk编号 | -m 加载点]
RAMD ImDisk*[变量名]  -d|-D [-u ImDisk编号 | -m 加载点]
RAMD ImDisk* -BD -m 加载点 [--remove] [--nbrd]                      <===通知盘符添加/删除
RAMD ImDisk*[变量名]  -l [--id] [-u ImDisk编号 | -m 加载点]         <===ImDisk完全格式
RAMD ImDisk* -gui                                                   <===ImDisk图形模式
功能: 设置RamDisk大小。 变量名返回结果。[详见Imdisk帮助.txt]   加载点:盘符或目录
RAMD: 参数 ■驱动名称: Ramdriv 或 ImDisk；最大值、最小值均为MB。
■磁盘大小: 单位为 MB，用 Pxx Lyy Hzz 定义，xx为可用内存百分数，yy为最小值，zz为最大值；
■磁盘格式: 支持 FAT、FAT32、NTFS 三种格式，设置时将按参数格式化，省略时不对磁盘作格式化；
■盘符字母: 为 ImDisk 虚拟内存盘分配的盘符，使用 Ramdriv 驱动时该参数及"磁盘卷标"均要省略；
■磁盘卷标: 使用 ImDisk 驱动时格式化磁盘时设置的卷标。
■压缩标志: 1:NTFS压缩     0或空:不压缩。
■选项: 0x1位:为1则物理内存方式,仅对Imdisk。
■控制:0x1:可写。0x10:关机自卸载。0x40:禁止关机自卸载。0x20:关机全卸载。0x100/0x200:本盘多分
区要/不要可写。ImDisk完全格式中：--nbrd 则不广播盘符
示例: RAMD P20 L32 H64
RAMD ImDisk,L64,NTFS,B:,ImDisk1[,1,1] 或 RAMD Ramdriv,P20L32H64
RAMD ImDisk*ret*2097280s*5734529s*0*\\.\PhysicalDrive0  -a  -o hd -m Z:     //扇区映射
备注: 三个参数都可单独使用，如使用 RAMD P10 时，将可用内存的10%设置为RamDisk。
※使用 Ramdriv 驱动时由驱动分配盘符并格式化；使用 ImDisk 驱动时可由 PECMD 分配盘符并格式化；
※使用 ImDisk 驱动时可用该命令给指定的虚拟盘扩大     RAMD ImDisk,L128,NTFS,B:,ImDisk2
※Pxx Lyy Hzz 三个参数可单独使用，PECMD限定的最小值为1MB，最大值(X86系统2GB，X64系统32GB)；
※挂载 WIM 映像需要物理内存方式(RAMD ImDisk,L64,NTFS,B:,ImDisk1,,1)。FAT32分区不能太小；
※命令若执行成功，进程环境变量 %CurRamDisk% 即为盘符，可按需用 ENVI 设置成系统环境变量。
※内置IMDISK需要cabinet.DLL。
```

## Related Examples

- `示例\FmtUDEx.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys; subs=UD2FS,ClearUDExt
- `示例\IMD加载卸载.wcs` - themes=disk-partition
- `示例\PE开机后加载IMDisk设置临时文件和虚拟内存.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
