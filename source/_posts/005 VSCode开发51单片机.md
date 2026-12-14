---
title: VSCode开发51单片机
tags: 51单片机
categories: 单片机
abbrlink: 593df09b
date: 2023-03-27 18:51:46
updated: 2023-06-08 15:16:21
cover: https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/08.png
---

# 一、安装插件(EIDE)

![image-20230327131445564](https://s2.loli.net/2023/03/27/gzYncHyOQfkTtrx.png)

# 二、配置Keil C51路径

![image-20230327131639841](https://s2.loli.net/2023/03/27/A5xiou3GMS1Lg2t.png)

![image-20230327131952964](https://s2.loli.net/2023/03/27/gTRKO5FHth1XwAx.png)

# 三、新建项目

> 建立8位MCU项目

<img src="https://s2.loli.net/2023/03/27/4M5tfReuC1Gb8kw.png" alt="image-20230327132104007" style="zoom:60%;" />

# 四、修改编译器

![image-20230327132454865](https://s2.loli.net/2023/03/27/obfUq7KtP6vzkR2.png)

# 五、创建文件夹

> 创建一个存放代码的文件夹，并将其添加到项目中

![image-20230327132917570](https://s2.loli.net/2023/03/27/SRyjWUe5zmTakZg.png)

![image-20230327133018498](https://s2.loli.net/2023/03/27/i4UBN9D7atmwTWg.png)

![image-20230327133104574](https://s2.loli.net/2023/03/27/jRXG21PwWZLFgTu.png)

# 六、新建文件，进行测试

> 正常方式在SRC文件夹下创建文件

![image-20230327133325819](https://s2.loli.net/2023/03/27/BjI8lVZSKQyxRCo.png)

> 编译

![image-20230327133606472](https://s2.loli.net/2023/03/27/PAJulqQMj6hatwD.png)

> 使用烧录软件将生成的hex文件下载



> 流水灯代码

``` c
#include <REG51.H>
#include <intrins.h> 

void Delay(unsigned int t) // 延迟函数
{
    unsigned char i, j;
    while (t > 0) {
        i = 2;
        j = 239;
        do {
            while (--j)
                ;
        } while (--i);
        t--;
    }
}

void main()
{
    unsigned char i;
    P2 = 0XFE;
    while (1) {
        for (i = 0; i < 8; i++) {
            P2 =_crol_(P2,1);;
            Delay(500);
        }
    }
}
```

