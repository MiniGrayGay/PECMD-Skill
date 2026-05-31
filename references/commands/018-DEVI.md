# DEVI

- Raw heading: `'DEVI'`
- Category: `disk-device-network`
- Source lines: `533-600` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DEVI`

## Help Text

```text
命令: 'DEVI'
格式: DEVI [*rescan] [*norescan] [*devclass:DevClass] [$]<CAB路径>[,匹配级别[,解压目录]]
DEVI [*rescan] [*norescan] [*nocheck]   <INF路径>[,DevClass]
DEVI [*rescan] [*norescan] <含有INF子目录的目录>[,DevClass]
DEVI [*rescan] [*norescan] <*sub|*self> <含有INF文件的目录>[,DevClass[|OptClass]]
DEVI $[$]<INF路径>,[安装节],[操作码]            <===◆标准安装模式, 默认DefaultInstall,132
DEVI [*rescan] [*norescan] *extract <CAB路径>,[匹配级别],解压目录             <===纯解压
DEVI [*rescan] [*norescan] *nocheck <CAB路径>,[匹配级别],解压目录,INF相对路径 <直接安包内INF
DEVI *rescan[:Fun]                                                     <===重新扫描硬件改动
DEVI listdev:变量名  [*devclass:DevClass] [*ALL] [*listdev=i|c|+] [*devid:[h|c|+|@:]ID]
[*comp[+]] [*hwid] [*inst] [*many] [*rescan] //查询 可'preID1''preID2'...
DEVI *[*]disverify  <===关闭驱动校验 **为强制         DEVI *autodisverify <==驱动判断模式
DEVI <*enable|*disable|*remove|*restart>:[h|c|+:]设备实例路径/(hc)ID  <===启用/禁用/删..设备
DEVI <*update|*install>:硬件ID:INF <===更新/安装设备  可'硬件ID1:INF1''硬件ID2:INF2'... 上同
DEVI *status:返回名:[h|c|+:]设备实例路径/(hc)ID [*nl]   <===查询   可'ID1''ID2'...
status:0x400=有问题 0x8000=权限 0x8=运行      PROBLEM:0x16=禁止
DEVI buildcache: [-a: 体系] 驱动目录  //生成目录的自动加速缓冲
功能: 从 CAB 文件或INF文件或指定的文件夹中查找(并安装)驱动程序。
※*dummy 则不实际安装。用于调试，如查看 DevClass。*devid:设备ID 则安装指定设备驱动。
*nnverify 则不禁止驱动签名校验；*rverify之后恢复禁止驱动签名校验设置。 *7pe[-]则强制使用
Drvload。*inner则强制不使用Drvload。*drvload/*devcon优先用drvload(默认)/devcon。
*retid:变量名 返回本次安装驱动的设备的ID。*auto自动转换是否“处理INF”(CAB默认。注意会改写
INF) *sys:拷贝到系统目录 *cab强制为CAB文件  *comp+：也匹配兼容ID   *ret:返回名：返回报告
*IdCah:PeVar：可续用ID缓冲  *infcache:加速缓冲文件  *optsys[:值]系统工具优先 *num:个数
参数: ■指定CAB文件路径。CAB前导"$"表示解压缩驱动文件后安装驱动，否则不安装驱动；可内置
■INF前导"$"表示执行拷贝的标准模式；否则只加载设备驱动（可能因找不到设备而不加载）；
■*nocheck：不检查硬件ID强制安装；*norescan：禁止重新扫描硬件改动。
■*rescan[:Fun]：重新扫描硬件改动(NT6非强制安装时默认)，可单用；Fun:0~7。*rescan:3或2
■*showdev:显示设备.
■匹配级别：设备ID的以&分隔的节数，默认2。
■查询：默认为设备ID，*listdev=c则为兼容ID，*listdev=i则为唯一ID。*ALL则包含不存在设备
■支持'"串1""串2""串3"'
示例: DEVI *retid:&&IDS $%SystemRoot%\DRV.CAB  或 DEVI MyInf*.INF 或 DEVI %SystemRoot%\Inf\*.INF
DEVI %SystemRoot%
DEVI *extract myCab.CAB,,D:\ABC
DEVI *dummy *sub  D:\ABC                  //打印D:\ABC下所有INF的DevClass到LOGS。
DEVI *sub  D:\ABC,Net                     //D:\ABC下寻找并安装网络驱动。
DEVI *devclass:Net  $D:\DRV.CAB,,%TEMP%   //D:\DRV.CAB中寻找并安装网络驱动。
DEVI *devid:PCI\VEN_8086&DEV_1229 $D:\DRV.CAB,,%TEMP%                      //网卡Intel8255x
DEVI *disable:PCI\VEN_14E4&DEV_16B5&SUBSYS_05001025&REV_10\4&14C08592&0&00E3  //禁用网卡BCM
DEVI $$D:\MyDrvs\Drv1.inf                 //◆标准安装模式, 默认DefaultInstall,132
DEVI: 备注 ※此命令使用自定的(而非系统的)驱动搜索算法，可快速解压缩可能用到的驱动程序，因此，一个设备可
能搜索到多个驱动程序。
※在CAB中，把每个驱动单独放在一个目录中，并保证CAB中INF文件总是在当前目录的最前面，且CAB中的
INF文件必须经过处理。建议使用配套程序XCAB来制作。
※驱动文件是CAB时，NT5.x系统中，前导'$'和[释放目录]不能同时设置(除非按NT6模式或*sys)，但可同
时省略。省略前导'$'时只解压文件；省略[释放目录]时，将进行驱动匹配解压，INF文件
被解压到 "%WinDir%\INF" 目录，SYS文件解压到 "%WinDir%\SYSTEM32\DRIVERS" 目录，其它文件解压
到" %WinDir%\SYSTEM32" 目录。
※驱动文件是CAB时，NT6.x系统中，(*sys同此)有前导'$'，[释放目录]为空或*，则为%TEMP%下的一个临
时目录，安装后自动删除。有释放目录'$'可省。将CAB压缩文件按目录结构解压到指定目录中，当有前
导'$'时表示解压后安装目标目录的驱动文件。如果不安装，需要指定*extract。
※如果其它文件需要解压缩到特定目录中，可以在文件名中使用"#"代替目录分隔符，如文件
"SYSTEM32#WBEM#MOF#XXX.MOF"将会被解压缩到"%SystemRoot%\SYSTEM32\WBEM\MOF\XXX.MOF"。
※NT6.x系列WinPE中，用DEVI命令安装"%WinDir%\INF"的INF文件将不进行硬件ID匹配检查(直接安装)。
※此命令还有一个功能：从本地磁盘中搜索驱动，如"DEVI \Windows,Display"。但此命令未完善，会提
示驱动文件对话框。因此，本功能暂不提供技术支持。
*self表示搜索其下*.inf；*sub还要搜索子目录；*self*sub都没则搜索其下INF\*.inf
※DevClass: Battery CDROM Computer DiskDrive Display FloppyDisk HIDClass Image Infrared
Keyboard MEDIA Media Monitor Mouse Net PCMCIA Ports Processor SCSIAdapter System USB
Volume fdc hdc
※%&__DEVI.REBOOT%: 是否需要重启   ID中*字符用^*(或*)替代
```

## Related Examples

- `示例\DEVI列出ID.wcs` - themes=variables-strings,device-network-ipc,messages-events-hotkeys
- `示例\PECMD集成测试\PECMD集成测试.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=BUG说明,WIN1,Page1,Page2
- `示例\TestDrvInf.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MyWindow,pe3ext
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\调用进程传回数据-共享内存.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\调用进程传回数据-标准错误输出.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
