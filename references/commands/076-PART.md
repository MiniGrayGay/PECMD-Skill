# PART

- Raw heading: `'PART'`
- Category: `disk-device-network`
- Source lines: `2262-2363` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `PART`

## Help Text

```text
命令: 'PART'
格式: PART [-gui][-usb][-fs][-up] [-admin] [-super] [-align[=..]] [-alignend[=..]] [-clear] [-raw]
[-swap:id] [-CHS=C:H:S] [del/init] [-img=[*偏移*长度*]文件名|磁盘]#分区 [a|-a] type
[[-]start [len]]
格式: PART -gpt [-up] [-admin] [-super] [-align[=..]] [-alignend[=..]] [-clear] [-raw] [-cmp]
[del/init] [磁盘]#[+]分区  -|typeguid  -|start  -|len|@结尾扇区地址  guid -|属性 -|名字
PART update  [磁盘]
PART [-ahup] hupdate[f]  [磁盘]      //刷新磁盘    f:强力模式(磁盘号重排)
PART [-devid[x]] list <disk|cdrom|floppy>  [磁盘],变量名  //-devid返回磁盘DevID，-devidx则物
理序列号
PART [-hextp -phy -phy# -fill] list part [磁盘[:逻辑分区]],变量名 //list: -phy #物理分区
PART [-hextp] [-fill] [-cdrom] list drv       盘符,变量名
PART -raw list drv    盘符,变量名  //设备号 分区号 盘符类型 总线 盘符 媒体类型
PART [-drv -phy -devid] list volume [磁盘:分区|盘符|卷],变量//卷 Dev PT DevTp PTTp 偏移 大小
PART [-cdrom|-floppy] list parent     <设备号|盘符>,变量名
PART [-cdrom] list dep     <设备号|盘符>,变量名    //列出源文件名
PART /mbr[=nt6|=win|=nt5|=dos|=[*长度限制*]文件名]   [-img=文件名|磁盘]
PART [-phy] /pbr[=nt6[fat]|=win[fat]|=nt5[fat]|=dos|=[*长度限制*]文件名]
[-img=文件名|磁盘]#分区     //fat指FAT/FAT32/ExFAT系统
功能: 创建、删除、修改、隐藏、列表分区。
参数: ◎默认为较安全模式，只能操作一般不用的3、4分区，且不能是扩展分区。
-gui  图形模式。-usb 只列出USB盘。[-report[: 返回名][ 磁盘号]] 显示/输出列表。忽略其他参数
-mount- 不显示无盘符分区卷标
-admin为高级模式(危险)：可以操作1、2分区；-super为超级模式(极其危险)：可以操作扩展分区；
-align起始对齐，默认柱面对齐，后面可以=64K,=128K,=512K,=1M等；-alignend为尾部对齐，默认对
齐为-align，后面可以=64K,=128K,=512K,=1M等。
-clear为强制清除分区内有效信息；-raw不对start/len做任何调整;或返回(设备# 分区# 类型 BUS)
-up   更新磁盘后分区表更新到OS,-[a]xup加强。-hup:刷新移动磁盘 -ahup:刷新磁盘 -iv=n提取n#项
-fs0  新建的分区不弹出“未格式化”窗口,不分配盘符。 -dvol:返回动态校正VolumeGUID
C:H:S 依次为每柱面磁头数:每磁头扇区数:扇区大小。
磁盘: 为hd0至hdN 默认为hd0，类型前导hd可省。
分区: 1－4。分别指主分区表的4个分区条目物理号，是固定不变，和前面加载用的逻辑号不同。逻辑
号不固定；分区表分区空着或为扩展分区，则没有号码,无法操作(创建)它；前面一分区变空则
号码减1。如果分区的位置长度和原来不同，必须先彻底隐藏/删除才能修改。见附录。
+L为扩展分区最后增加一逻辑分区。-L为删除扩展分区最后的逻辑分区。
分区号为逻辑分区的物理号(>=5)，则可以修改其激活、类型、起始、长度。
[*][a|-a]:a为激活 -a为去激活，否则不变。  *:只有一个激活
type :分区类型 0－255。0表示彻底隐藏。分区软件和OS都看不见。分区重新赋予一个新type即可使用
<0或无不改变。磁盘、分区、type、起始、长度可为16进制。
PART: start:在磁盘上的起始位置。磁盘起始字节为0。磁盘为512字节的倍数(内部自动缩小对齐)。
可为0。<0或无不改变。-表示由list 算出的上一个分区结尾，其对齐调整不影响len。对逻辑分
区，可以加+前缀，表示跳过的长度。
len  :可为0。<0或无不改变。start_0/len可带单位后缀TGMKS。K为1024字节。S为512字节。
del  :彻底删除分区
彻底删除分区为: PART del [磁盘]#分区  或 PART [磁盘]#分区 -a 0 0 0
init :GPT/MBR分区初始化
fix :修复GPT分区表(校验,标志)
[x]update [-axup] [磁盘] 分区表更新到OS。默认为磁盘0。xupdate支持移动磁盘盘符校正
hupdate [-ahup] [-up]  [磁盘] 分区表硬刷新（U盘）。默认为磁盘0。
list disk 没磁盘参数时列出所有磁盘列表，有则返回该磁盘信息 磁盘号 大小 柱面数 磁头数 扇区数
扇区大小 媒体类型、签名(16进制)、总线类型、分区类型、移动固定磁盘。
list part [磁盘] 默认hd0，没有分区参数时列出所有分区列表(-为空,@为扩展分区)，有则返回该分区
信息：分区号 类型 引导标志、起始偏移、大小、隐藏扇区数、结尾、盘符。-hextp 类型为
16进制0xNN。-phy：分区是物理号，4个主分区1-4，逻辑分区5-N。-phy#：输出物理号
-fill：没有盘符时有占位符*
GPT则为: 分区号、类型GUID、GPT、起始偏移、大小、属性、分区GUID
list drv  盘符基本同list part，只是在命令结果最后增加一个磁盘号。
变量名：  返回查询结果。
默认是 "MS Basic Data"分区，属性0。  分区前的+表示插入模式，原有分区一次后移。物理号1~128
-cmp 压缩分区表中空条目(否则DG等不认，但不影响使用)
属性:0x1000000000000000=只读       0x2000000000000000=影子     0x4000000000000000=隐藏
0x8000000000000000=无盘符     0x0000000000000001=计算机必须的分区
/mbr 重写MBR默认为nt6(win)，可以指定文件名，不要太巨大。文件名以#开始为EXEDATA下的资源编号。
长度限制为最多读取的文件前部长度。不混淆时第二个*可以省略，如有#的时候。
/pbr 重写PBR默认为nt6(win)，可以指定文件名，不要太巨大。文件名以#开始为EXEDATA下的资源编号。
长度限制为最多读取的文件前部长度。不混淆时第二个*可以省略，如有#的时候。
示例: PART    1             //修复磁盘1的分区表有效标志。
PART    1#3  a        //1#3 分区激活
PART    1#3  -a       //1#3 分区去激活
PART    1#3  0x17 104857600  209715200    //100M+200M的分区1#3,隐藏的NTFS
PART    1#3  0x17     //  隐藏 1#3分区
PART    1#3  0x7      //  反隐藏 1#3分区
PART    1#3  -a 0     //彻底隐藏，其它分区工具和OS都看不到这个分区
PART    1#3  -1 -1 104857600 //调整长度为100M，实际还需事前缩小或事后扩大文件系统大小。例如
1）原来是100M，现在要缩小到50M：（1）先缩小文件系统大小；（2）part命令缩小分区；
2）原来是50M，现在要扩大到100M：（1）part命令扩大分区；  （2）后扩大文件系统大小
PART    1#3  -a 0 0 0 //删除分区,不影响分区里面的数据，可以再映射并加载。
PART    del  1#3      //删除分区,不影响分区里面的数据，可以再映射并加载。
PART    /MBR=*63s#5  0    //EXEDATA下的5号资源写入磁盘0的MBR，最多63个扇区。
PART    /MBR=*63s*%CurDir%\MBROS.MBR  1  //%CurDir%\MBROS.MBR 写入磁盘1的MBR，最多63个扇区
PART    1#5 a  0x7        //  反隐藏并激活 逻辑分区1#5分区
PART -super -force -clear -xup  1#2 -a 5 2.5G  3.5G // 创建扩展分区。-clear则不可恢复
PART -up 1#+L   0x7  +32256  57544704  // 扩展分区最后创建一逻辑分区
PART -up 1#-L   //  删除最后的逻辑分区
PART  -up -super -gpt -cmp 1#+1 {EBD0A0A2-B9E5-4433-87C0-68B6B72699C7}   1G   5G
{BC65AB2C-B5AF-4197-92B2-00E808FDEE09}    0x9000000000000000  "Basic data partition"
PART  -up -super -gpt -cmp del  1#2  //删除GPT分区,不影响分区里面的数据，可以再映射并加载。
PART  -up -super -gpt -cmp 1    //仅仅压缩GPT分区表，使得分区号从1开始且连续。
PART  -super -xup -swap:2 3#1   //3#1和3#2交换
PART  -xup -super -force -mbr init 1 //初始化成MBR；-mbr换成-gpt则为GPT
备注: ※磁盘操作属于比较危险的系统级操作，请谨慎！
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
- `示例\ListDiskVol.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=LISDiskVol
- `示例\MBROS映射.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=MBRMOUNT,REBOOT,&WinMenu
- `示例\Mk3PART.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Mk3PART,FmtPart
- `示例\mount500M.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=MOUNTSZ
- `示例\mount_label.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GETLABEL,MOUNT_LABEL
- `示例\ORDDISK.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=FREEUSB
- `示例\SHOW_PART_TP.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SHOW_PART_TP
- `示例\SwapDrv.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=SwapDrv,GetDev
- `示例\TESTMBR.wcs` - themes=flow-functions,variables-strings,disk-partition,messages-events-hotkeys
- `示例\VHD-Private.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\VHD.wcs` - themes=startup-shell,flow-functions,variables-strings,process-dll; subs=LOAD_VHD,UNLOAD_VHD,REG_VHD,VHD_MAIN
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\分区演示.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区演示.说明框2.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=EditDisk,OnDoit
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\列出U盘.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\创建混合MBR.wcs` - themes=startup-shell,variables-strings,disk-partition
- `示例\备份恢复分区.WCS` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\快速测试PECMD.INI` - themes=startup-shell,flow-functions,variables-strings,process-dll
- `示例\恢复MBROS_MBR.WCS` - themes=flow-functions,variables-strings,disk-partition,files-registry-shortcuts; subs=RestoreMBROS_MBR,RestoreMBROS_MBR_ALL
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\格式化分区信息.wcs` - themes=gui-controls,tables-lists,variables-strings,disk-partition
- `示例\物理磁盘列表.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=XX
- `示例\物理磁盘列表详细.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList
- `示例\物理磁盘列表详细_可过滤.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=WinDiskList,GetAllDisk
- `示例\生成磁盘镜像.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=CreateImg,OnTYPE,OnP1,OnP2
- `示例\磁盘分区信息.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings
- `示例\获取盘符或分区对应的Volume.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=GetVol,GetPtVol
- `示例\隐藏分区的算法.wcs` - themes=gui-controls,tables-lists,flow-functions,variables-strings; subs=HIDEPART,HIDEPART_GUI,HIDEPART_MSG
