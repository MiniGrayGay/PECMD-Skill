# DIYPE

- Raw heading: `'DIYPE'  'PE定制'`
- Category: `appendix`
- Source lines: `3674-3688` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `DIYPE`, `PE定制`

## Help Text

```text
命令: 'DIYPE'  'PE定制'
◎PE制作关键资料
取得所有权限
制作PE时先加上权限管理并取得『管理员所有权限』--针对win7/win8 PE。
假设PE加载到主机  Z:\PE目录。
命令行执行：takeown /f  "Z:\PE"  /r /d y & icacls  "Z:\PE" /grant administrators:F /t
(必须确定系统存在1、takeown； 2、icacls 两命令，没有可以从正常系统拷贝过来。)
*以上由于权限问题发生*.DLL或驱动无法安装注册成功的原因，多为FAT32文件系统的问题
请在制作PE的时候多留意文件系统是否NTFS或是FAT32。
------------------------------------------------分割线-----------------------------------------------------
关于 PECMD - WinPE Commander 的特别声明
```
