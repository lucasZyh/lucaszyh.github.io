---
title: Tex Live下载
tags: 笔记
categories: 笔记
abbrlink: f00df655
date: 2023-04-10 23:33:49
updated: 2023-04-10 23:42:53
---

# 下载

> 镜像下载网址：[CTAN | 镜像站使用帮助 | 清华大学开源软件镜像站 | Tsinghua Open Source Mirror](https://mirrors.tuna.tsinghua.edu.cn/help/CTAN/)

![image-20230407174031122](https://s2.loli.net/2023/04/10/Fl8EvMWGS25b1d7.png)

> 下载完成后，解压，打开，双击批处理文件进行安装

![image-20230407174116660](https://s2.loli.net/2023/04/10/FThWR9M5mdKxaLN.png)

> 切换镜像源

![image-20230407180752177](https://s2.loli.net/2023/04/10/zrU3ZH9okqxdwJM.png)

> 单击Advanced，进行设置

![image-20230407174205691](https://s2.loli.net/2023/04/10/142uoWQ9sXNbGcz.png)

> 修改安装路径

<img src="https://s2.loli.net/2023/04/10/U2gF7toGq1jaLWB.png" alt="image-20230407174344805" style="zoom: 67%;" />

> 进入漫长的等待，等四千五百多个包安装完

> 等待...

> 等待...

> After a long, long time

> 出现下面的界面代表安装完成

![image-20230407202201931](https://s2.loli.net/2023/04/10/NHAfXaQ654hzUOd.png)

# 测试

> 在cmd中依次输入latex -v , tex -v, xelatex -v, pdflatex -v，如果看见版本号即安装成功

![image-20230407202354595](https://s2.loli.net/2023/04/10/9PVl4X2vAtponQu.png)

> 如果出现***不是内部或外部变量，则需要配置环境变量

添加xxx\texlive\2023\bin\win32

> 不过新版本应该默认勾选了添加环境变量

