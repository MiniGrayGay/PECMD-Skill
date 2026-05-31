# CMPS

- Raw heading: `'CMPS'`
- Category: `other`
- Source lines: `499-511` in `PECMD2012.1.88.05.94-CN.txt`
- Names/Aliases: `CMPS`

## Help Text

```text
命令: 'CMPS'
格式: CMPS [-f] [-m] [-bin|-src[:控制字]] [-utf8] [-o] [-u] 源文件 [,]  压缩文件
CMPS: 功能 压缩文件。
参数: ■-f 表示保留资源文件的格式标志，可要可不要。-m不加密。-u解压。-o旧式加密 -bin二进制文件
■控制字: 1:删除注释行 2:换行符转换  4:压缩空行 8:删除行后注释(危险)
示例: CMPS A.wcs  A.wcz   或   CMPS -m B.wcs  B.wcz 或 CMPS -u B.wcz  B2.wcs
备注: 压缩文件可以直接load运行，或作为内置脚本，图标，位图。大小不限。加密文件可运行不可解压。
```

## Related Examples

- `示例\WCS2HTMLBBS.WCS` - themes=gui-controls,tables-lists,startup-shell,flow-functions; subs=INITVAR,INIT_HTML,INIT_BBS,INIT_WORD
- `示例\压缩测试.wcs` - themes=startup-shell
