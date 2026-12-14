---
title: OpenHarmony一站式开发环境搭建
tags: BearPi
categories: 单片机
abbrlink: dfa045aa
date: 2023-06-11 23:47:43
updated: 2023-06-11 23:52:50
---

> 鸿蒙官方文档（[HUAWEI DevEco Device Tool使用指南](https://device.harmonyos.com/cn/docs/documentation/guide/service_introduction-0000001050166905)）
>
> 华为视频教程（[华为开发者学堂-HarmonyOS Connect 开发工具系列](https://developer.huawei.com/consumer/cn/training/course/video/C101639988048536240)）
>
> 配合以上教程阅读本文

# 一、虚拟机下载安装

我这里用的VMware17.0，安装方式参考这篇文章：https://mp.weixin.qq.com/s/AJ5Rio6aJr_D5NmJMKTRmA

# 二、Ubuntu下载安装

## 2.1下载Ubuntu镜像

下载地址：[华为开源镜像站_软件开发服务_华为云 (huaweicloud.com)](https://mirrors.huaweicloud.com/home)

![image-20230610125737728](https://s2.loli.net/2023/06/10/6LpnQyvIaWZHUEV.png)

Ubuntu-Releases的镜像地址为：https://repo.huaweicloud.com/ubuntu-releases/

<img src="https://s2.loli.net/2023/06/10/EuQ4UXLFc6hCYOo.png" alt="image-20230610125755434" style="zoom: 67%;" />

这里选择下载的是`ubuntu-18.04.6-desktop-amd64.iso`

<img src="https://s2.loli.net/2023/06/10/JHtI1vms9POF4qQ.png" alt="image-20230610125829492" style="zoom:50%;" />

<img src="https://s2.loli.net/2023/06/10/FsrTShz1R4KloZb.png" alt="image-20230610130421993" style="zoom:50%;" />

## 2.2虚拟机中搭建Ubuntu

1.打开VMware Workstation，在【文件】选项下，找到并点击【新建虚拟机】

<img src="https://s2.loli.net/2023/06/10/3bDVNASHc9xKCtX.png" alt="image-20230610131252618" style="zoom:50%;" />

2.选择【典型】

<img src="https://s2.loli.net/2023/06/10/qTlfXHcsI5t94bO.png" alt="image-20230610131421989" style="zoom:67%;" />

3.选择【稍后安装操作系统】

<img src="https://s2.loli.net/2023/06/10/9bPLqyzkupIvmSF.png" alt="image-20230610131724458" style="zoom:67%;" />

4.操作系统选择 Linux(L)，版本选择 Ubuntu 64位，点击 下一步

<img src="https://s2.loli.net/2023/06/10/RGeJy4g9TPLtaqD.png" alt="image-20230610131831305" style="zoom:67%;" />

5.点击浏览...选择安装位置

<img src="https://s2.loli.net/2023/06/10/fo9bzIJlvZrDKm7.png" alt="image-20230610132025049" style="zoom:67%;" />

6.磁盘容量尽量选择大一些，因为后面拉取源码比较大（直接100G比较好，50G后面好像会提示空间不够，拉取失败）

<img src="https://s2.loli.net/2023/06/10/JlHhEMXcFGtikNp.png" alt="image-20230610132133558" style="zoom:67%;" />

7.点击 【自定义硬件】

<img src="https://s2.loli.net/2023/06/10/yrfLw8KFO4I7pRt.png" alt="image-20230610132326637" style="zoom:67%;" />

8.运行内存建议选择4G

<img src="https://s2.loli.net/2023/06/10/BDFKjlXbmP5sn2R.png" alt="image-20230610132432860" style="zoom:67%;" />

9.处理器可以选择2个或4个，根据自己电脑的配置来

<img src="https://s2.loli.net/2023/06/10/N1WspEfTeKhUltM.png" alt="image-20230610132549650" style="zoom: 67%;" />

10.选择【新CD/DVD(SATA)】，然后选择【使用ISO镜像文件】，点击浏览，选择Ubuntu的ISO镜像

<img src="https://s2.loli.net/2023/06/10/IY7CHOukSzb4RMg.png" alt="image-20230610132631761" style="zoom:67%;" />

11.点击【网络适配器】，网络连接选择【NAT模式】

> 不要看图片！！！

<img src="https://s2.loli.net/2023/06/10/O8m1SwL52oW9tvi.png" alt="image-20230610132755447" style="zoom:67%;" />

12.移除【USB控制器】和【打印机】

![image-20230610132915299](https://s2.loli.net/2023/06/10/lbhzRIx76mfSTdW.png)

13.移除后点击【关闭】

<img src="https://s2.loli.net/2023/06/10/yFsGaCXjStvuWJo.png" alt="image-20230610133047636" style="zoom:67%;" />

14.点击【完成】

<img src="https://s2.loli.net/2023/06/10/pzS3Q9AvTE1CZdy.png" alt="image-20230610133122287" style="zoom:67%;" />

## 2.3 Ubuntu安装

1.打开 Ubuntu

<img src="https://s2.loli.net/2023/06/10/aPFJEC4qoeDROIh.png" alt="image-20230610133315380" style="zoom: 67%;" />

2.这里语言选择默认的【英语】，点击【Install Ubuntu】

<img src="https://s2.loli.net/2023/06/10/kGDit4dW9FsSBmE.png" alt="image-20230610133623902" style="zoom:67%;" />

3.后续步骤全部默认，全部点击【Continue】

4.时区选择【上海】

<img src="https://s2.loli.net/2023/06/10/1bEc5jCMVk6XAKd.png" alt="image-20230610133841264" style="zoom:67%;" />

5.输入用户名、设置密码

<img src="https://s2.loli.net/2023/06/10/gJRFQ8HeP1pToSV.png" alt="image-20230610134050571" style="zoom: 67%;" />

6.等待安装完成

7.安装完成重启

<img src="https://s2.loli.net/2023/06/10/MjQNfl6DrP8taK9.png" alt="image-20230610134432484" style="zoom:67%;" />

>如果长时间停留在下面这个页面
>
>![image-20230610134702101](https://s2.loli.net/2023/06/10/L5SsBpfDKjXMENa.png)
>
>请点击上面的，在里面选择【重启客户机】即可
>
>![image-20230610135226570](https://s2.loli.net/2023/06/10/xagDKTQbHL7NqfG.png)

# 三、Ubuntu配置

1.登录重启后的系统

> 安装VMware Tools时报错：
>
> 客户机操作系统已将 CD-ROM 门锁定，并且可能正在使用 CD-ROM，这可能会导致客户机无法识别介质的更改。如果可能，请在断开连接之前从客户机内部弹出 CD-ROM。
>
> ![image-20230610140856537](https://s2.loli.net/2023/06/10/fXQs3kP7SEnp1MD.png)
>
> 解决方式：
>
> <img src="https://s2.loli.net/2023/06/10/zf4jvla6CJe2tI7.png" alt="image-20230610141118479" style="zoom:67%;" />

2.置超级管理员密码，在命令提示窗口输入`sudo passwd`

![image-20230610145544156](https://s2.loli.net/2023/06/10/tZNo42T1IlfDE6X.png)

3.更新镜像源`sudo apt-get update`

![image-20230610154119295](https://s2.loli.net/2023/06/10/8UFXK7JMyWrZ6pE.png)

> 如果连不上网，可以去设置里面将【网络适配器】，改为NAT模式

4.win下拷贝可以到虚拟机中，只需要安装VMwareTools

如果发现安装完不可以实现复制功能，请参考博客：[(Ubuntu和Windows文件的复制粘贴功能](https://blog.csdn.net/weixin_52234647/article/details/126331438)

> 如果在根据博客内容安装时，出现一些问题不能安装，参考这篇博客：[解决方案](https://blog.csdn.net/fgets__/article/details/113626387)

# 四、DevEco Device Tool的开发环境

下载：[华为集成开发环境IDE DevEco Device Tool下载 | HarmonyOS设备开发](https://device.harmonyos.com/cn/develop/ide#download)

## 4.1Windows环境

> 点击exe安装

1.更改安装路径

<img src="https://s2.loli.net/2023/06/10/tPZucL4NGIU2aJB.png" alt="image-20230610161030801" style="zoom:67%;" />

2.检测环境，如果没有检测到符合要求的Python和VSCode，他会自动安装

<img src="https://s2.loli.net/2023/06/10/i8QgzsvjtxbUP2A.png" alt="image-20230610161157797" style="zoom:67%;" />

## 4.2Ubuntu环境

1.将下载好的`devicetool-linux-tool-3.1.0.600.sh`安装文件拉到Ubuntu中

![image-20230610161650440](https://s2.loli.net/2023/06/10/BeCE1rWId6A7VKX.png)

2.在该目录下打开命令提示窗口，输入`ls`查看该路径下是否有安装文件

![image-20230610162056567](https://s2.loli.net/2023/06/10/xyS5PuBv9Mm2WZs.png)

3.执行如下命令，赋予安装文件可执行权限

```c
chmod u+x devicetool-linux-tool-{Version}.sh
```

![image-20230610162219099](https://s2.loli.net/2023/06/10/hRx6t7cBF5sSm4H.png)

4.执行如下命令，安装DevEco Device Tool

```c
sudo ./devicetool-linux-tool-{Version}.sh
```

5.通过上下键选择第一个，左右键选择OK

<img src="https://s2.loli.net/2023/06/10/NrVnTiC67xwoAmQ.png" alt="image-20230610162410716"  />

6.安装完成后，当界面输出“DevEco Device Tool successfully installed.”时，表示DevEco Device Tool安装成功。

![image-20230610163816606](https://s2.loli.net/2023/06/10/lAzC8wRMijdrvuQ.png)

7.安装openssh

```c
sudo apt-get install openssh-server
```

![image-20230610164052791](https://s2.loli.net/2023/06/10/2fjWrTnXi53shpd.png)

8.启动SSH服务

```c
sudo systemctl start ssh
```

9.获取当前用户的IP地址，复制这个地址，后面需要使用

```c
ifconfig
```

![image-20230610164328714](https://s2.loli.net/2023/06/10/DHd5GzK69rnMWlL.png)

>如果执行ifconfig命令提示“command-not-found”，请执行**sudo apt-get install net-tools**命令安装网络查询工具，然后重新查询IP地址，如果安装过程有问题，请参考这篇博客[解决方案](https://blog.csdn.net/fgets__/article/details/113626387)

## 4.3Windows远程访问Ubuntu

1.打开VSCode

2.安装Remote SSH插件

<img src="https://s2.loli.net/2023/06/10/Fuwd5tUTzM3A2SO.png" alt="image-20230610164603867" style="zoom: 67%;" />

3.在弹出的SSH连接命令输入框中输入“ssh *username*@*ip_address*”，其中ip_address为要连接的远程计算机的IP地址，username为登录远程计算机的帐号。

![image-20230610164757753](https://s2.loli.net/2023/06/10/xYQ7PFOrWEGa1ej.png)

![image-20230610164840183](https://s2.loli.net/2023/06/10/fYxcMImobPs2C5Q.png)

4.在弹出的输入框中，选择SSH configuration文件，选择默认的第一选项即可。

5.在SSH TARGETS中，找到远程计算机，打开远程计算机。首次连接时，在弹出的输入框中选择**Linux**，然后再选择**Continue**，然后输入登录远程计算机的密码，连接远程计算机 。

>如果打开后出现如下的弹出：
>
>![image-20230610165606955](https://s2.loli.net/2023/06/10/HoCA1l8kiSjn56c.png)
>
>请打开电脑中的设置，在应用中选择可选功能，然后选择添加功能，安装openssh。
>
><img src="https://s2.loli.net/2023/06/10/yOi5a6RkWSp9LzN.png" alt="image-20230610165536769" style="zoom:67%;" />
>
>然后再电脑中找到.ssh文件夹，按下图操作
>
>![image-20230610172804417](https://s2.loli.net/2023/06/10/h2QPRjGHrnovbIE.png)
>
>这里补充一下，权限这里需要设置成【完全控制】，不然后面修改的话会提示权限不够
>
>![image-20230610210429718](https://s2.loli.net/2023/06/10/R5gHydUVkaeS2AI.png)

6.连接成功后，在下面的终端窗口中输入`ls`查看目录，验证一下

![image-20230610173337921](https://s2.loli.net/2023/06/10/UZsXYNqI9hkAc5F.png)

## 4.4远程访问Ubuntu环境的公钥

1.打开Git bash窗口，输入下面两行指令

```c
ssh-keygen -t rsa
ssh-copy-id -i ~/.ssh/id_rsa.pub username@ip
```

> 中间默认按回车就行，把目录放在默认路径下
>
> id为用户名，IP为刚才复制的

![image-20230610174325735](https://s2.loli.net/2023/06/10/tOx3r9WBfNQHgVU.png)

2.在config配置文件中添加SSH Key文件信息，如下图所示，然后保存即可

![image-20230610174514434](https://s2.loli.net/2023/06/10/rohSUD9JwRxMTVp.png)

![image-20230610175050539](https://s2.loli.net/2023/06/10/Bft1JdzHnScsgwG.png)

# 五、源码获取

## 5.1前期准备

> 1.以下步骤可以直接在连接镜像后的VSCode中进行，也可以在Ubuntu中进行
>
> 2.尽量不要使用校园网，使用手机流量，不然拉取源码时容易出现各种错误

1.安装curl

```c
sudo apt install curl
```

![image-20230610181022474](https://s2.loli.net/2023/06/10/3tPqQoMcjRhJ2r1.png)

2.安装repo

```c
curl -s https://gitee.com/oschina/repo/raw/fork_flow/repo-py3> repo
```

使用`cd repo`查看生成的文件

> 如果为空，则直接将链接在浏览器中打开，将文件内容复后，打开Ubuntu，在home下找到repo将内容粘贴进去

3.移动repo文件

```c
sudo mv repo /usr/local/bin/
```

4.添加权限

```c
sudo chmod a+x /usr/local/bin/repo
```

5.测试

```c
pip3 install -i https://repo.huaweicloud.com/repository/pypi/simple requests
```

6.安装git客户端和git-lfs。

```c
sudo apt-get install git git-lfs
```

7.配置用户信息,这里的用户名和邮箱建议是gitte使用的用户名和邮箱

```c
git config --global user.name "yourname"
git config --global user.email "your-email-address"
git config --global credential.helper store
```

## 5.2拉取源码

1.创建OpenHarmony_master文件夹

```c
mkdir -p OpenHarmony_master
```

2.进入OpenHarmony_master文件夹

```c
cd OpenHarmony_master
```

3.拉取源码

```c
repo init -u https://gitee.com/openharmony/manifest.git -b master --no-repo-verify
repo init -u https://gitee.com/openharmony/manifest.git -b refs/tags/OpenHarmony-v3.0-LTS --no-repo-verify
repo sync -c
repo forall -c 'git lfs pull'

```

> 报错提示：No such file or directory
>
> 解决方式：
>
> 1.使用`which python3`找到路径
>
> 2.使用`sudo ln -s /usr/bin/python3 /usr/bin/python`
>
> 3.输入`python --version`,如果出现版本，则成功
>
> 4.重新执行命令，进行安装

出现下面的界面表示成功

![image-20230610185331396](https://s2.loli.net/2023/06/10/COJtEVIyY4sAu89.png)

> 如果出现错误，请参考以下内容
>
> ![image-20230610185402267](https://s2.loli.net/2023/06/10/ijctZEMPFqTgJHp.png)

4.同步代码

```c
repo sync -c
```

> 时间较长，耐心等待

> 如果出现如下错误或者`**error: Cannot ***:ManifestInvalidRevisionError`
>
> ```c
> error: RPC failed; curl 56 GnuTLS recv error (-9): A TLS packet with unexpected length was received.
> fatal: The remote end hung up unexpectedly
> fatal: early EOF
> fatal: index-pack failed
> ```
>
> 解决方式：
>
> 1.网络不好，这个是最主要的原因
>
> 2.更改设置【最后在使用】(其中ens33是你ifconfig中的IP地址前的，根据自己实际情况设置)
>
> ```c
> //httpBuffer加大
> git config --global http.postBuffer 524288000
> //压缩配置
> git config --global core.compression -1
> 
> sudo ifconfig  ens33 mtu 14000
> ```
>
> 如果上述方法不能解决，那么就更说明网络不好.....（我将校园网换成流量就成功了）【使用数据线连接电脑和手机，手机设置通过USB共享网络，网速最好】

5.拉取大文件

```c
repo forall -c 'git lfs pull'
```

## 5.3执行prebuilts

在源码根目录下执行prebuilts脚本，安装编译器及二进制工具。

```c
bash build/prebuilts_download.sh
```

> 中间如果提示pip版本过低，则升级一下
>
> ```c
> python -m pip install --upgrade pip -i https://pypi.douban.com/simple
> ```
>
> 如果升不上去，参考这篇博客，升级Python版本：[ 将Python升级到3.6版本以上（Ubuntu）](https://blog.csdn.net/Lijingru8/article/details/120193590)

# 写在最后

> 我搭建完环境后，在VSCode里面去编译项目时没有成功，找了很久也没能解决这个问题，所以短期内打算先不使用这个一站式开发了
