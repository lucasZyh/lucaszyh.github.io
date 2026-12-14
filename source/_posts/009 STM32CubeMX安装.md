---
title: STM32CubeMX安装
tags: stm32
categories: 单片机
cover: 'https://yhblog-bucket.oss-cn-beijing.aliyuncs.com/images/06.png'
abbrlink: '45675238'
date: 2023-04-06 17:18:47
updated: 2023-04-06 17:20:19
---

# 一、STM32CubeMX下载

> **官网地址**：[STM32CubeMX - STM32Cube初始化代码生成器 - 意法半导体STMicroelectronics](https://www.st.com/zh/development-tools/stm32cubemx.html#get-software)
>
> 官网下载需要注册账号
>
> 网盘链接（6.8）：
>
> 链接：https://pan.baidu.com/s/1kiSD3hMxjB7ds3zk093eug?pwd=yvpq 
> 提取码：yvpq

![image-20230406132652808](https://s2.loli.net/2023/04/06/4hwRofItbnax7F8.png)

# 二、JRE下载、安装

这里STM32CubeMX使用需要JRE环境，不过现在JRE已经集成到JDK中了，不需要单独安装，所以这里直接下载JDK即可

> 链接：https://pan.baidu.com/s/1IuYbyeED61E9qa8hRWcl1w?pwd=bq03 
> 提取码：bq03

由于不需要编写Java程序，所以这里的安装一切默认【或者中间修改一下安装路径】，不需要配置环境变量

# 三、CubeMX安装

> 一切默认，中间只需要更换一下安装路径

<img src="https://s2.loli.net/2023/04/06/GNdM9BOaRjXwtWA.png" alt="image-20230406145741710" style="zoom: 67%;" />

<img src="https://s2.loli.net/2023/04/06/Lw1ghqjMzbrO4sf.png" alt="image-20230406145804402" style="zoom:67%;" />

<img src="https://s2.loli.net/2023/04/06/jrzgIWfkHuFU2Xh.png" alt="image-20230406145844132" style="zoom:67%;" />

<img src="https://s2.loli.net/2023/04/06/sy3Lgwofe2RikMD.png" alt="image-20230406145942453" style="zoom:67%;" />

<img src="https://s2.loli.net/2023/04/06/fxTiaqncDQVPJjk.png" alt="image-20230406150036442" style="zoom:67%;" />

# 四、基本配置

## 1.更改存放芯片包的位置

> 打开软件，点击【Help】->【Updater Settings】

<img src="https://s2.loli.net/2023/04/06/RIuUYVjgeptrviN.png" alt="image-20230406150503036" style="zoom: 50%;" />

<img src="https://s2.loli.net/2023/04/06/lL7hXCNosdqD1Fg.png" alt="image-20230406150804885" style="zoom:67%;" />

## 2.安装芯片包

> 点击【Help】->【Manage embedded software packages】

<img src="https://s2.loli.net/2023/04/06/CwSWY94mx1atybs.png" alt="image-20230406150916064" style="zoom:60%;" />

> 选择自己的开发版型号，进行安装

<img src="https://s2.loli.net/2023/04/06/npWAGjM5Kbt3PCu.png" alt="image-20230406151059393" style="zoom:67%;" />

> 等待安装

![image-20230406151113614](https://s2.loli.net/2023/04/06/AhdQ4okECMbOIxt.png)

> 安装完成后，芯片前面会变绿

<img src="https://s2.loli.net/2023/04/06/zNfY5XCJ9Avohy8.png" alt="image-20230406151210065" style="zoom: 67%;" />

# 五、测试

## 1、基本配置

> 新建项目,【file】->【new project】

![image-20230406151422379](https://s2.loli.net/2023/04/06/YUNJPEZLosCSmzi.png)

> 选择芯片

![image-20230406151642740](https://s2.loli.net/2023/04/06/oC839fHbpZKmNTI.png)

> 芯片配置：RCC、SYS、GPIO、时钟

> **RCC:**

<img src="https://s2.loli.net/2023/04/06/ovX4H3nA2SGZw5s.png" alt="image-20230406152148371" style="zoom:67%;" />

> **SYS:**

<img src="https://s2.loli.net/2023/04/06/fXDQaVmRKr8cYjv.png" alt="image-20230406152244643" style="zoom:67%;" />

> **GPIO:**

在右侧芯片图中点击PA2引脚，并设置为Output

![image-20230406152417178](https://s2.loli.net/2023/04/06/5b1z7j6wU2tyofB.png)

在左侧进行引脚具体参数配置

<img src="https://s2.loli.net/2023/04/06/lykciDfhsHpYS6Z.png" alt="image-20230406152616933" style="zoom:67%;" />

> 时钟

![image-20230406152831324](https://s2.loli.net/2023/04/06/OtTQj3KUP9o6EzB.png)

##  2.文件生成

> 选择文件路径，选择【MDK-ARM】，版本为【V5】

![image-20230406153201270](https://s2.loli.net/2023/04/06/sW6ei9dcBrQmUja.png)

> 设置生成文件

![image-20230406153548772](https://s2.loli.net/2023/04/06/JcBKS9u6jyYiap1.png)

<img src="https://s2.loli.net/2023/04/06/g75HAXWpY6KFzfu.png" alt="image-20230406153644277" style="zoom:50%;" />

## 3.最终生成文件

![image-20230406153734704](https://s2.loli.net/2023/04/06/Pq1i3lLjpzanIAc.png)

## 4.打开文件，编译测试

![image-20230406153846661](https://s2.loli.net/2023/04/06/2NBtnOk31SCXlob.png)

> 打开工程后，找到main函数，在while循环中添加下列代码

<img src="https://s2.loli.net/2023/04/06/qV43D7LsiRF5Aj1.png" alt="image-20230406165320245" style="zoom:67%;" />

```c
		HAL_GPIO_TogglePin(LED1_GPIO_Port,LED1_Pin);
		HAL_Delay(1000);
```

> 烧录下载程序，LED灯闪烁
