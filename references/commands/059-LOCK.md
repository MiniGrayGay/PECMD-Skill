# LOCK

- Raw heading: `'LOCK'`
- Category: `flow-functions`
- Source lines: `1831-1850` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `LOCK`

## Help Text

```text
命令: 'LOCK'
格式: LOCK  [--exist|--try[*]] [-backlevel:][#[#]]锁1的名字 锁2 锁3  ... [,返回名]
功能: 在本函数堆栈上申请多个自动精灵锁。一并锁定/释放。
LOCK: 参数 ■锁的名字: 普通字母数字汉字串。#表示进程之间进程锁；##表示终端服务系统锁，不同终端之间；否
则为进程内部的线程锁。不区分大小写。一般不同登录用户可用#%USERNAME%#subname;
可以用GUID，如{5ACCA58C-8EAB-410E-9263-C5ADAD0D8F9B} 。
■backlevel:为一正数，默认为0。表示退出时不销毁，而是减1,并上移一级。用于子函数创建锁。实际
按从头到此的最小数计算的。
--exist  :检测是否有这个锁，0=无 1=有 -1=失败。主要用来防止多次。
--try    :尝试锁住。 0=成功锁住 1=未锁住。 在已锁住时可以--try* 空锁操作。
示例: LOCK 售票  查票 或 LOCK --exist #售票 或 LOCK .thread 或 LOCK .com[*并发*Auth*ImpLevel]
备注: ※程序员不用解锁。函数返回或窗口销毁或退出代码块时自动解锁。多锁一起锁不易互锁。可以重复加锁
。好的书写习惯是放在函数的最开始，或紧接在{后同一行。 .thread为多线程同步；.ole 为OLE同步
.com为COM同步  约定： #pecmd 为共同瞬间锁, 将一组操作原子化。
```

## Related Examples

- `示例\IsConnectInternet.wcs` - themes=flow-functions,variables-strings,process-dll,files-registry-shortcuts; subs=IsConnectInternet
- `示例\LOCK_测试.wcs` - themes=flow-functions; subs=MyMESS,FUN
- `示例\TaskbarPbr-tst.wcs` - themes=gui-controls,flow-functions,variables-strings,process-dll; subs=WIN1,TEST1,TEST2,TaskBarPer
- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\WMI1.wcs` - themes=flow-functions,variables-strings,process-dll,device-network-ipc
- `示例\分区管理.wcs` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=Init,WIN1,ClearColorPart,SetColorPart
- `示例\右键注册器\Burner.wcs` - themes=gui-controls,startup-shell,flow-functions,variables-strings; subs=WINREG,INIT1,OnREG,WIN1
- `示例\启动内存盘IE.WCS` - themes=flow-functions,variables-strings,process-dll,disk-partition
- `示例\恢复WINDOWS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=InitCONFIG,ONSRC,ONRESTORE,ONBACKUP
- `示例\运行一次实例.WCS` - themes=flow-functions,variables-strings,files-registry-shortcuts,messages-events-hotkeys; subs=CHECK,CHECKEx,WIN1
