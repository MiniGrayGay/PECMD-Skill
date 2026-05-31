# fenqutype

- Raw heading: `'fenqutype'  '分区类型操作数'`
- Category: `disk-device-network`
- Source lines: `3466-3551` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `fenqutype`, `分区类型操作数`

## Help Text

```text
命令: 'fenqutype'  '分区类型操作数'
2.分区类型操作数，16进制
0  空(彻底隐藏)          1c  隐藏Win95FAT32LBA  70  DiskSecure Mult bb  Boot Wizard hid
1  FAT12                 1e  隐藏Win95FAT16LBA  75  PC/IX           be  Solaris boot
2  XENIX root            24  NEC DOS            80  Old Minix       c1  DRDOS/sec (FAT-
3  XENIX usr             39  Plan 9             81  Minix / old Lin c4  DRDOS/sec (FAT-
4  FAT16 <32M            3c  PartitionMagic     82  Linux交换分区   c6  DRDOS/sec (FAT-
5  扩展分区              40  Venix 80286        83  Linux           c7  Syrinx
6  FAT16                 41  PPC PReP Boot      84  隐藏OS/2 C:     da  Non-FS data
7  HPFS/NTFS             42  LDM                85  Linux扩展分区   db  CP/M / CTOS /HIDE_DELL
8  AIX                   4d  QNX4.x             86  NTFS volume set de  Dell Utility
9  AIX bootable          4e  QNX4.x 2nd part    87  NTFS volume set df  BootIt
a  OS/2 Boot Manag       4f  QNX4.x 3rd part    8e  Linux LVM       e1  DOS access
b  Win95 FAT32           50  OnTrack DM         93  Amoeba/隐藏Linu e3  DOS R/O
c  Win95 FAT32LBA        51  OnTrack DM6 Aux    94  Amoeba BBT      e4  SpeedStor
e  Win95 FAT16LBA        52  CP/M               9f  BSD/OS          eb  BeOS fs
f  Win95扩展分区LBA      53  OnTrack DM6 Aux    a0  IBM Thinkpad hi ee  EFI GPT
10  OPUS                  54  OnTrackDM6         a5  FreeBSD         ef  EFI (FAT-12/16/
11  隐藏FAT12             55  EZ-Drive           a6  OpenBSD         f0  Linux/PA-RISC b
12  HIDE_FAT/Compaqdiagno 56  Golden Bow         a7  NeXTSTEP        f1  SpeedStor
14  隐藏FAT16<32M         5c  Priam Edisk        a8  Darwin UFS      f4  SpeedStor
16  隐藏FAT16             61  SpeedStor          a9  NetBSD          f2  DOS secondary
17  隐藏HPFS/NTFS         63  GNU HURD or Sys    ab  Darwin boot     fd  Linux raid auto
18  AST SmartSleep        64  Novell Netware     b7  BSDI fs         fe  LANstep
1b  隐藏Win95FAT          65  Novell Netware     b8  BSDI swap       ff  BBT/XENIX bad blocks table
13  btron                 2a  atheOS  AFS        2b  Sylstor         32  NOS
35  JFSonos/2oreCS        7e  linux              7f  linu x          d7  HIDE_DELL
dd  HIDE_DELL             ee  保护的MBR          ef  EFI 系统分区    bc  ATI_SEC_ZONE
fd  Linux RAID            fe  SpeedStor
┠─────────────────── Ｇ Ｐ Ｔ 分区类型GUID  ─────────────────────┨
EBD0A0A2-B9E5-4433-87C0-68B6B72699C7  MS Basic Data(NTFS/FAT32/FAT16/FAT12的GUID相同)
024DEE41-33E7-11D3-9D69-0008C781F39F  MBR partition scheme
C12A7328-F81F-11D2-BA4B-00A0C93EC93B  EFI system
21686148-6449-6E6F-744E-656564454649  BIOS boot
E3C9E316-0B5C-4DB8-817D-F92DF00215AE  Microsoft reserved
5808C8AA-7E8F-42E0-85D2-E1E90434CFB3  LDM metadata
AF9B60A0-1431-4F62-BC68-3311714A69AD  LDM data
DE94BBA4-06D1-4D40-A16A-BFD50179D6AC  Microsoft recovery
75894C1E-3AEB-11D3-B7C1-7B03A0000000  HP-UX data
E2A1E728-32E3-11D6-A682-7B03A0000000  HP-UX service
0FC63DAF-8483-4772-8E79-3D69D8477DE4  Linux data
A19D880F-05FC-4D3B-A006-743F0F84911E  Linux RAID
0657FD6D-A4AB-43C4-84E5-0933C84B4F4F  Linux swap
E6D6D379-F507-44C2-A23C-238F2A3DF928  LVM
8DA63339-0007-60C0-C436-083AC8230908  Linux reserved
83BD6B9D-7F41-11DC-BE0B-001560B84F0F  FreeBSD boot
516E7CB4-6ECF-11D6-8FF8-00022D09712B  FreeBSD data
516E7CB5-6ECF-11D6-8FF8-00022D09712B  FreeBSD swap
516E7CB6-6ECF-11D6-8FF8-00022D09712B  FreeBSD UFS
516E7CB8-6ECF-11D6-8FF8-00022D09712B  FreeBSD vinum volume manager
516E7CBA-6ECF-11D6-8FF8-00022D09712B  FreeBSD ZFS
48465300-0000-11AA-AA11-00306543ECAC  Mac OS X (HFS+)
55465300-0000-11AA-AA11-00306543ECAC  Mac OS X Apple UFS
6A898CC3-1DD2-11B2-99A6-080020736631  Mac OS X ZFS
52414944-0000-11AA-AA11-00306543ECAC  Mac OS X Apple RAID
52414944-5F4F-11AA-AA11-00306543ECAC  Mac OS X Apple RAID offline
426F6F74-0000-11AA-AA11-00306543ECAC  Mac OS X Apple boot
4C616265-6C00-11AA-AA11-00306543ECAC  Mac OS X Apple label
5265636F-7665-11AA-AA11-00306543ECAC  Mac OS X Apple TV recpvery
6A82CB45-1DD2-11B2-99A6-080020736631  Solaris boot
6A85CF4D-1DD2-11B2-99A6-080020736631  Solaris root
6A87C46F-1DD2-11B2-99A6-080020736631  Solaris swap
6A8B642B-1DD2-11B2-99A6-080020736631  Solaris backup
6A898CC3-1DD2-11B2-99A6-080020736631  Solaris /usr
6A8EF2E9-1DD2-11B2-99A6-080020736631  Solaris /var
6A90BA39-1DD2-11B2-99A6-080020736631  Solaris /home
6A9283A5-1DD2-11B2-99A6-080020736631  Solaris EFI_ALTSCTR
6A945A3B-1DD2-11B2-99A6-080020736631  Solaris reserved1
6A9630D1-1DD2-11B2-99A6-080020736631  Solaris reserved2
6A980767-1DD2-11B2-99A6-080020736631  Solaris reserved3
6A96237F-1DD2-11B2-99A6-080020736631  Solaris reserved4
6A8D2AC7-1DD2-11B2-99A6-080020736631  Solaris reserved5
49F48D32-B10E-11DC-B99B-0019D1879648  NetBSD swap
49F48D5A-B10E-11DC-B99B-0019D1879648  NetBSD FFS
49F48D82-B10E-11DC-B99B-0019D1879648  NetBSD LFS
49F48DAA-B10E-11DC-B99B-0019D1879648  NetBSD RAID
2DB519C4-B10F-11DC-B99B-0019D1879648  NetBSD concatenated
2DB519EC-B10F-11DC-B99B-0019D1879648  NetBSD encypted
53746F72-6167-11AA-AA11-00306543ECAC  Apple Core Storage (i.e. Lion FileVault) partition
7C3457EF-0000-11AA-AA11-00306543ECAC  APFS(Apple File System)
◎用本PECMD SHOW 等加载，只要不是0和扩展分区，没有任何区别。 数值主要是给人看的，给自动化软件一个暗示。
本人再加几个，很好理解的。
15  隐藏扩展分区          1f  隐藏Win95扩展分区LBA                   95  隐藏Linux扩展分区
```
