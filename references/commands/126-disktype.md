# disktype

- Raw heading: `'disktype'  '磁盘媒体类型'`
- Category: `disk-device-network`
- Source lines: `3552-3571` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `disktype`, `磁盘媒体类型`

## Help Text

```text
命令: 'disktype'  '磁盘媒体类型'
◎有没有办法获取分区ID为0x12的分区原本的文件系统，以及剩余空间？
如果分区没有加载先用 SUBJ 命令临时加载，再用“FIND”与“IFEX”查询。如：
FIND  C:\=?,变量名     //查询总空间 字节
IFEX  C:\=?,变量名     //查询剩余空间 字节
3.磁盘媒体类型：     HEX   DEC     磁盘媒体类型：     HEX   DEC      磁盘媒体类型：     HEX   DEC
Unknown          = 0x00,  0      F5_180_512       = 0x09,  9       F3_1Pt23_1024    = 0x12, 18
F5_1Pt2_512      = 0x01,  1      F5_160_512       = 0x0a, 10       F5_1Pt23_1024    = 0x13, 19
F3_1Pt44_512(1.44M)0x02,  2      RemovableMedia   = 0x0b, 11       F3_128Mb_512     = 0x14, 20
F3_2Pt88_512     = 0x03,  3      FixedMedia       = 0x0c, 12       F3_230Mb_512     = 0x15, 21
F3_20Pt8_512     = 0x04,  4      F3_120M_512      = 0x0d, 13       F8_256_128       = 0x16, 22
F3_720_512       = 0x05,  5      F3_640_512       = 0x0e, 14       F3_200Mb_512     = 0x17, 23
F5_360_512       = 0x06,  6      F5_640_512       = 0x0f, 15       F3_240M_512      = 0x18, 24
F5_320_512       = 0x07,  7      F5_720_512       = 0x10, 16       F3_32M_512       = 0x19  25
F5_320_1024      = 0x08,  8      F3_1Pt2_512      = 0x11, 17
PECMD2012 - 命令器的相关资料
```
