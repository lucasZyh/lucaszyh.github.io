---
title: 03新建ZigBee工程
tags: ZigBee
categories: 单片机
abbrlink: 178dbf17
date: 2023-11-03 22:30:24
updated: 2023-11-03 22:51:31
---
> 看本文之前，确保已经安装IAR及相应的驱动

# 一、新建工程

1. 打开IAR软件
2. 点击【Project】-【Create New Project】

<img src="https://s2.loli.net/2023/09/19/KFHdTB3yJ2DGwmg.png" alt="image-20230910135411008" style="zoom: 80%;" />

3. 选择【8051】-【空工程】，然后点击ok

![image-20230910135454306](https://s2.loli.net/2023/09/19/BasLMkA7YPeFQvH.png)

4. 将新建的工程存放到一个文件夹中，并给工程命名

![image-20230910135750059](https://s2.loli.net/2023/09/19/sq5FtlOySfpHKVJ.png)

![image-20230910140105601](https://s2.loli.net/2023/09/19/Nr1C6OWqfISaF7G.png)

# 二、新建文件

1. 新建空白文件

![image-20230910140151521](https://s2.loli.net/2023/09/19/a4AgPeC6m7s1JoF.png)

2. 在空白文件界面中，按下Ctrl+S，或者点击左上角的保存选项
3. 给保存的文件命名为***.c文件

![image-20230910140322936](https://s2.loli.net/2023/09/19/hqemDB6fRbW4QPU.png)

4. 右键点击工程，点击【Add Files】

![image-20230910140410063](https://s2.loli.net/2023/09/19/LuSB2KfJgWDyQ7j.png)

5. 选择刚才添加的文件，然后点击【打开】

![image-20230910140511204](https://s2.loli.net/2023/09/19/wegUrkmbaVcMxtR.png)

6. 左侧如下图所示则表添加成功

![image-20230910140601036](https://s2.loli.net/2023/09/19/mMZfxSulFJAThrD.png)

7. 打开刚才添加的.c文件，在里面输入以下代码，然后保存

![image-20230910140803273](https://s2.loli.net/2023/09/19/9Jwt1EeCPvZmlKy.png)

# 三、编译

1. 点击【编译】图标进行编译

![image-20230910140840550](https://s2.loli.net/2023/09/19/5nmgJ4eslKUBZVQ.png)

2. 输入工作空间的名称，这里命名为test_w，然后点击保存

![image-20230910141005711](https://s2.loli.net/2023/09/19/W2nBPldGy3oXujr.png)

3. 编译结果，0错误，0警告

![image-20230910141030264](https://s2.loli.net/2023/09/19/IW4zblucPHFhqrE.png)

# 四、配置工程

1. 右键工程，选择【options】。（右键工程，就是那个图标是蓝色方块的！！！）

![image-20230910141510578](https://s2.loli.net/2023/09/19/Qdn7bjRCMG9BzUq.png)

2. 打开【Device】后面的三个点

![image-20230910141704158](https://s2.loli.net/2023/09/19/aZkCPJ8ByUVhoQT.png)

3. 找到并打开【Texas Instruments】文件，然后找到并选择【CC2530F256.i51】

![image-20230910141756294](https://s2.loli.net/2023/09/19/RhOqwp3vxktuMS9.png)

![image-20230910141852672](https://s2.loli.net/2023/09/19/bc8TL65jSuMUa7n.png)



4. 完成第3步后，界面应该如下所示

![image-20230910141948328](https://s2.loli.net/2023/09/19/tNuZ9sA8y7aiJT5.png)

5. 在【linker】选项卡的【output】子菜单下，勾选下图所示两个地方

![image-20230910142052720](https://s2.loli.net/2023/09/19/AoaG3lntx8LcM2B.png)

6. 在【Extra Output】子菜单下，进行如下图配置

![image-20230910144351709](https://s2.loli.net/2023/09/19/vginZIK8w3rTRp6.png)

7. 在【Debugger】选项卡下，仿真方式选择下图所示的，选择成功后，点击【OK】即可

![image-20230910142312245](https://s2.loli.net/2023/09/19/vsSYIiELrbpUQH6.png)

# 五、测试代码

1. 将如下代码粘到刚才test.c文件中

```c
#include<iocc2530.h>

void delay()
{
   int i,j;
     for(i=0;i<1000;i++)
         for(j=0;j<30;j++);
}

void main()
{
     P1DIR |=0X01;
     
     while(1)
     {
       P1_0=0;
       delay();
       P1_0=1;
       delay();
     }
}
```

2. 编译
3. 下载

![image-20230910142853503](https://s2.loli.net/2023/09/19/yrKQjAE8WPlteZT.png)

4. 点击下图所示图标，让程序运行

![image-20230910142945959](https://s2.loli.net/2023/09/19/wYFh1L2aNzke7BH.png)

5. 看到开发板的灯闪烁即开发板正常

![image-20230910143303992](https://s2.loli.net/2023/09/19/PjaxuyWSJ2sHh5v.png)